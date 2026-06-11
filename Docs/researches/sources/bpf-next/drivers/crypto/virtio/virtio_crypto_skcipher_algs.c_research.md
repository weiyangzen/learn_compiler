# Research: sources/bpf-next/drivers/crypto/virtio/virtio_crypto_skcipher_algs.c

Source group: `group-001252-41a727f607c9`
Grouped report: `Docs/researches/groups/group-001252-41a727f607c9_research.md`

## `sources/bpf-next/drivers/crypto/virtio/virtio_crypto_skcipher_algs.c`
Implements CBC-AES offload via virtio-crypto using separate encryption and decryption sessions, with `virtio_crypto_skcipher_setkey()` establishing both sessions and request submission performed by `__virtio_crypto_skcipher_do_req()`. The file is tightly coupled to the virtio cipher uAPI: it serializes request headers, allocates/copies IVs to DMA-safe memory, passes source/destination SGs directly to the virtqueue, and preserves CBC chaining semantics by updating `req->iv` from the last ciphertext block on decrypt/encrypt completion. Study notes: only `cbc(aes)` is exposed in this subset, plaintext length must be block-aligned, and one subtle risk is that destination SG enumeration uses `sg_nents(req->dst)` rather than a length-bounded helper, so the host may see more SG segments than strictly needed.
