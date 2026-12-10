# SPDX-License-Identifier: AGPL-3.0-only
# SPDX-FileCopyrightText: 2025-2026 Univention GmbH

FROM gitregistry.knut.univention.de/univention/dev/projects/ucs-base-image/ucs-distroless-python:5.3.0-build.20261210@sha256:4d8784734dbf464fd266c58d9b4998c578f7eebeccdb16dbb74aaeebe08b8006 AS build

# UID 1000 cannot write to /app. The final stage runs as 1000 again.
# hadolint ignore=DL3002
USER 0

WORKDIR /app

COPY --from=ghcr.io/astral-sh/uv:0.13.13@sha256:b22461f453ec935bce4a4c3f81f6a0b108868936a28d19ba268187a561bb27af /uv /usr/local/bin/uv

# The final stage has only the system CPython, not a Python downloaded by uv.
ENV UV_PYTHON_DOWNLOADS=never \
    UV_NO_CACHE=1

COPY pyproject.toml uv.lock ./

RUN ["uv", "sync", "--locked", "--no-dev"]


FROM gitregistry.knut.univention.de/univention/dev/projects/ucs-base-image/ucs-distroless-python:5.3.0-build.20261210@sha256:4d8784734dbf464fd266c58d9b4998c578f7eebeccdb16dbb74aaeebe08b8006 AS final

ENV PATH=/app/.venv/bin:$PATH

WORKDIR /app

COPY --from=build --chown=1000:1000 /app/.venv /app/.venv
COPY --chown=1000:1000 loader_udm.py .

RUN ["python", "-c", "import loader_udm"]

ENTRYPOINT ["python", "loader_udm.py"]
