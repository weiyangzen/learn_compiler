# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/qat_crypto.h

Source group: `group-001244-29fa1612e573`
Grouped report: `Docs/researches/groups/group-001244-29fa1612e573_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/qat_crypto.h`
- Purpose: shared crypto-instance and request definitions for QAT symmetric crypto offload.
- Important symbols: `struct qat_crypto_instance` carries four rings plus backlog/refcount; `struct qat_crypto_request` packages firmware request state, request/context unions for AEAD vs skcipher, buffer metadata, callback, IV storage, and per-request algorithm state.
- Dependencies: Linux crypto request types, firmware layout `struct icp_qat_fw_la_bulk_req`, algorithm context types declared elsewhere, and `qat_bl.h`/`qat_algs_send.h`.
- Integration role: request objects are the bridge between Linux crypto API requests and QAT firmware responses.
- Risks: `adf_hw_dev_has_crypto()` requires symmetric, asymmetric, and authentication capability bits all to be present; that is a strict gate and excludes partial-capability devices.
- Study notes: the IV is stored both as byte array and as two big-endian 64-bit halves, matching firmware-oriented packing needs.
