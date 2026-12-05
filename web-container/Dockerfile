FROM python:3.13-slim
MAINTAINER Your Name "youremail@domain.tld"

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

WORKDIR /app

# Create a non-root user for security
RUN addgroup --system appgroup && adduser --system --ingroup appgroup appuser

COPY --chown=appuser:appgroup hello.py /app
COPY --chown=appuser:appgroup requirements.txt /app

RUN pip install --no-cache-dir -r /app/requirements.txt

EXPOSE 5000

CMD ["python","/app/hello.py"]