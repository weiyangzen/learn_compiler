# Research: sources/bpf-next/drivers/misc/nsm.c

Source group: `group-002308-daba3d22370e`
Grouped report: `Docs/researches/groups/group-002308-daba3d22370e_research.md`

## `sources/bpf-next/drivers/misc/nsm.c`
- Purpose: virtio driver for Amazon Nitro Secure Module, exposing raw CBOR message exchange through `/dev/nsm` and RNG bytes through the hwrng subsystem.
- Important symbols: `struct nsm`, request/response buffers in `struct nsm_msg`, CBOR helpers `cbor_object_is_array()` / `cbor_object_get_array()`, virtqueue callback and send/receive path `nsm_sendrecv_msg_locked()`, raw ioctl path, `nsm_rng_read()`.
- Dependencies: virtio, miscdevice, hwrng, UAPI `linux/nsm.h`, CBOR parsing done manually.
- Integration role: a single virtqueue carries both raw user requests and internal `GetRandom` requests; access is serialized by `nsm->lock`.
- Protocol details: raw ioctl passes opaque user payloads; RNG path emits CBOR text `"GetRandom"` and expects a CBOR map containing a `"random"` byte array.
- Risks: manual CBOR parsing is intentionally narrow and trusts only a small subset of encodings; timeout is large (2 minutes) and queue cleanup on errors is coarse; driver exposes `/dev/nsm` with mode `0666`, so policy must come from the environment rather than device permissions.
- Study notes: `misc_init` in `struct nsm` is unused in this subset; the virtqueue uses separate outbuf and inbuf entries and validates returned cookie pointers to ensure completion ordering.
