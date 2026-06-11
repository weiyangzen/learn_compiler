# Research: sources/bpf-next/drivers/crypto/caam/caamalg_qi2.c

Source group: `group-001226-5845ef9fe6b3`
Grouped report: `Docs/researches/groups/group-001226-5845ef9fe6b3_research.md`

## `sources/bpf-next/drivers/crypto/caam/caamalg_qi2.c`
Purpose: DPAA2/DPSECI-backed CAAM crypto driver implementing Linux crypto API `skcipher`, `aead`, and `ahash` transforms over the QI2 enqueue/dequeue path, plus device bring-up/teardown and per-CPU response processing.

- Important symbols:
  - `struct caam_ctx` is the per-session symmetric/AEAD context: preallocated flow contexts (`flc[]`), key buffer, DMA addresses, auth/encryption `alginfo`, auth tag size, and XTS fallback state.
  - `struct caam_hash_ctx` / `struct caam_hash_state` mirror that for async hash state machines.
  - `driver_algs[]`, `driver_aeads[]`, `driver_hash[]` are the registration tables; they are heavily capability-gated at probe time via `priv->sec_attr`.
  - `qi_cache` is a global `kmem_cache` used for hot-path extended descriptors (`aead_edesc`, `skcipher_edesc`, `ahash_edesc`), bounded by `CAAM_QI_MEMCACHE_SIZE`.
  - `dpaa2_caam_enqueue()` is the core submission ABI: it wraps a frame-list (`fd_flt`), maps it, sets FLC, and enqueues to a per-CPU DPAA2 Tx FQ.

- Descriptor/configuration flow:
  - `*_set_sh_desc()` routines build shared descriptors with helpers from `caamalg_desc.h` / `caamhash_desc.h`; they decide inline-vs-pointer key loading based on descriptor budget (`desc_inline_query`, `CAAM_DESC_BYTES_MAX`, algorithm-specific descriptor lengths).
  - AEAD key setup handles special layouts for RFC3686, RFC4106, RFC4543, GCM, and ChaCha20-Poly1305; XTS enables software fallback for unsupported eras/key shapes.
  - Hash setup uses four FLCs per transform (`UPDATE`, `UPDATE_FIRST`, `FINALIZE`, `DIGEST`) and a function-pointer state machine in `caam_hash_state`.

- Dependencies/integration:
  - Depends on DPAA2 MC/IO objects (`dpseci_*`, `dpaa2_io_*`, `dpaa2_fd`, `dpaa2_fl_entry`) and CAAM descriptor constructors.
  - Probe path wires MC portal allocation, DPSECI attribute discovery, congestion notifications, per-CPU NAPI/DPIO response queues, then registers crypto algorithms into `/proc/crypto`.
  - Completion path is NAPI-driven: dequeue -> `dpaa2_caam_process_fd()` -> request callback -> unmap/free -> crypto API completion.

- Risks:
  - Mapping/unmapping is spread across many success/failure branches; correctness depends on matching DMA direction and partial cleanup.
  - `CAAM_QI_MEMCACHE_SIZE` is a hard limit for SG tables plus inline IV storage; large SG fanout fails at runtime.
  - Hash request state is controlled by mutable function pointers (`update/final/finup`), so wrong transition handling would corrupt incremental hashing.
  - XTS behavior varies by SEC era and IV/key shape; fallback is mandatory in some cases and changes execution path substantially.
  - Global `qi_cache`/`hash_list`/static algorithm arrays imply shared module-wide state rather than per-device isolation.

- Study notes:
  - Read this as three layers: crypto transform setup, request/SG marshalling, then DPAA2 queue plumbing.
  - The probe/remove path is as important as the crypto paths; this file is also a DPSECI transport driver, not only an algorithm wrapper.
