# Research: sources/bpf-next/drivers/crypto/virtio/Makefile

Source group: `group-001252-41a727f607c9`
Grouped report: `Docs/researches/groups/group-001252-41a727f607c9_research.md`

## `sources/bpf-next/drivers/crypto/virtio/Makefile`
Build wiring for the virtio crypto module, aggregating `virtio_crypto_skcipher_algs.o`, `virtio_crypto_akcipher_algs.o`, `virtio_crypto_mgr.o`, and `virtio_crypto_core.o` into `virtio_crypto.o`. The object split mirrors the runtime architecture: core virtqueue/device handling, global device manager, symmetric algorithms, and asymmetric algorithms. Study note: no AEAD object is present in this subset, so visible support is CBC skcipher and RSA akcipher only.
