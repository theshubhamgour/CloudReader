# CloudReader backend (FastAPI + FFmpeg + Piper offline voice)
FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1 \
    CLOUDREADER_DATA_DIR=/data \
    CLOUDREADER_PIPER_VOICES_DIR=/opt/piper-voices

RUN apt-get update \
    && apt-get install -y --no-install-recommends ffmpeg curl \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt piper-tts

# Free offline voices (Piper). Add more from https://huggingface.co/rhasspy/piper-voices
ARG PIPER_BASE=https://huggingface.co/rhasspy/piper-voices/resolve/main
RUN mkdir -p /opt/piper-voices && cd /opt/piper-voices \
    && for v in en/en_US/lessac/medium/en_US-lessac-medium en/en_US/ryan/medium/en_US-ryan-medium; do \
         curl -fsSL -o "$(basename $v).onnx" "$PIPER_BASE/$v.onnx" \
         && curl -fsSL -o "$(basename $v).onnx.json" "$PIPER_BASE/$v.onnx.json"; \
       done

COPY app ./app

RUN useradd --create-home --uid 1000 cloudreader \
    && mkdir -p /data && chown cloudreader:cloudreader /data
USER cloudreader

EXPOSE 8000
HEALTHCHECK --interval=30s --timeout=5s --start-period=20s \
  CMD curl -fs http://127.0.0.1:8000/api/health || exit 1
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
