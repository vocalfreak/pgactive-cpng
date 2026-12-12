FROM postgres:17

# pgactive release tag to build
ARG PGACTIVE_REF=v2.1.10

# Build and install pgactive from source
RUN apt-get update \
 && apt-get install -y --no-install-recommends \
      build-essential git ca-certificates postgresql-server-dev-17 \
      libkrb5-dev libxslt1-dev libpam0g-dev libreadline-dev libzstd-dev liblz4-dev \
      libzstd-dev liblz4-dev zlib1g-dev libssl-dev libselinux1-dev \
 && git clone --depth 1 --branch "${PGACTIVE_REF}" https://github.com/aws/pgactive.git /tmp/pgactive \
 && cd /tmp/pgactive \
 && ./configure \
 && make -j2 \
 && make install \
 && cd / \
 && rm -rf /tmp/pgactive /var/lib/apt/lists/*