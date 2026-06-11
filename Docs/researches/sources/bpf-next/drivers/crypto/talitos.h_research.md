# Research: sources/bpf-next/drivers/crypto/talitos.h

Source group: `group-001251-197cd6edef8b`
Grouped report: `Docs/researches/groups/group-001251-197cd6edef8b_research.md`

## `sources/bpf-next/drivers/crypto/talitos.h`
- Purpose: hardware contract header for talitos. It defines descriptor formats, register offsets, bitfields, per-channel/per-device software state, and feature gating.
- Important symbols:
  - Core structs: `struct talitos_ptr`, `struct talitos_desc`, `struct talitos_edesc`, `struct talitos_request`, `struct talitos_channel`, `struct talitos_private`.
  - Feature split: `has_ftr_sec1()`, `TALITOS_FTR_*`.
  - Descriptor decoding/macros: `DESC_TYPE()`, `PRIMARY_EU()`, `SECONDARY_EU()`, `DESC_HDR_*`, `DESC_PTR_*`.
  - Register map: `TALITOS_*` offsets for MCR/IMR/ISR/channel regs/EU regs.
- Dependencies: assumes Linux endian helpers, DMA address handling, platform/device abstractions, tasklets, hwrng, and config symbols `CONFIG_CRYPTO_DEV_TALITOS1/2`.
- Integration role: shared ABI between driver logic and hardware. `talitos.c` builds descriptors directly from these layouts/macros; mistakes here would corrupt wire format.
- Risks/study notes:
  - `struct talitos_ptr` overlays SEC1 and SEC2 formats via a union; all callers must branch consistently on `has_ftr_sec1()`.
  - `TALITOS_DESC_SIZE` intentionally excludes `next_desc`; SEC1 chained-hash logic depends on that nuance.
  - Good first-pass anchors are `struct talitos_desc` and the `DESC_HDR_*` macros, because most of `talitos.c` is descriptor assembly around them.
