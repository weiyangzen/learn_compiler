# Research: sources/bpf-next/drivers/crypto/virtio/virtio_crypto_akcipher_algs.c

Source group: `group-001252-41a727f607c9`
Grouped report: `Docs/researches/groups/group-001252-41a727f607c9_research.md`

## `sources/bpf-next/drivers/crypto/virtio/virtio_crypto_akcipher_algs.c`
Implements RSA offload over virtio-crypto, exposing `rsa` and `pkcs1pad(rsa)` through `akcipher_engine_alg` with per-transform session state in `struct virtio_crypto_akcipher_ctx`. Key flow is `virtio_crypto_rsa_set_key()` creating a host session over the control virtqueue, then `virtio_crypto_rsa_do_req()` / `__virtio_crypto_akcipher_do_req()` copying SG data into contiguous buffers and submitting a data virtqueue request; dependencies include RSA key parsers, MPI sizing, `virtio_crypto_common.h`, and the virtio crypto uAPI. Risks/study points: only encrypt/decrypt are implemented, request submission copies whole buffers rather than DMA-mapping caller SGs, virtqueue submission errors collapse to `-ENOMEM`, and session-close failures are mostly ignored on rekey/exit.
