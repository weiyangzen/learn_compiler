# Research: sources/bpf-next/drivers/crypto/virtio/Kconfig

Source group: `group-001252-41a727f607c9`
Grouped report: `Docs/researches/groups/group-001252-41a727f607c9_research.md`

## `sources/bpf-next/drivers/crypto/virtio/Kconfig`
Adds `CRYPTO_DEV_VIRTIO` as a tristate depending on `VIRTIO`, and selects the core crypto API pieces required for symmetric, asymmetric, and engine-based offload (`CRYPTO_AEAD`, `CRYPTO_AKCIPHER2`, `CRYPTO_SKCIPHER`, `CRYPTO_ENGINE`, `CRYPTO_RSA`, `MPILIB`). Its role is purely build-time feature gating for the virtio-crypto driver stack. Study note: there is no per-algorithm granularity here; enabling the driver enables the common framework and lets runtime capability bits decide which algorithms register.
