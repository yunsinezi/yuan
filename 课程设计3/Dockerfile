FROM python:3.10-slim AS builder

WORKDIR /app

# Install system dependencies for building
RUN apt-get update && apt-get install -y \
    gcc \
    && rm -rf /var/lib/apt/lists/*

# Copy and install Python dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir --user -r requirements.txt

# ============================================================
# Production stage
# ============================================================
FROM python:3.10-slim

WORKDIR /app

# Copy installed packages from builder
COPY --from=builder /root/.local /root/.local

# Copy application code
COPY . .

# Create non-root user
RUN useradd --create-home appuser && \
    mkdir -p outputs uploads && \
    chown -R appuser:appuser /app

# Switch to non-root user
USER appuser

# Set PATH to include user-local packages, HOME for runtime cache writes
ENV PATH=/root/.local/bin:$PATH
ENV HOME=/home/appuser
ENV MPLBACKEND=Agg

# Run the application (shell form to expand $PORT env var)
CMD gunicorn app:app --bind 0.0.0.0:$PORT --workers 2 --timeout 120 --log-level info
