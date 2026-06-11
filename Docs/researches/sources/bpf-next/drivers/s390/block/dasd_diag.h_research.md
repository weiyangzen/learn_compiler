# Research: sources/bpf-next/drivers/s390/block/dasd_diag.h

Source group: `group-003151-74af66305604`
Grouped report: `Docs/researches/groups/group-003151-74af66305604_research.md`

## `sources/bpf-next/drivers/s390/block/dasd_diag.h`

Purpose: ABI-facing definitions for the DIAG DASD discipline: command codes, flags, device classes, and packed parameter block layouts for DIAG init/read-write operations.

Important symbols/configuration:
- Operation codes: `MDSK_WRITE_REQ`, `MDSK_READ_REQ`, `INIT_BIO`, `RW_BIO`, `TERM_BIO`.
- Device classes: `DEV_CLASS_FBA`, `DEV_CLASS_ECKD`.
- Interrupt/format flags: `DASD_DIAG_CODE_31BIT`, `DASD_DIAG_CODE_64BIT`, `DASD_DIAG_RWFLAG_ASYNC`, `DASD_DIAG_RWFLAG_NOCACHE`, `DASD_DIAG_FLAGA_FORMAT_64BIT`, `DASD_DIAG_FLAGA_DEFAULT`.
- Packed/aligned structs:
  - `struct dasd_diag_characteristics`
  - `struct dasd_diag_bio`
  - `struct dasd_diag_init_io`
  - `struct dasd_diag_rw_io`
- Type aliases: `blocknum_t`/`sblocknum_t` are 64-bit, reflecting large block-number ranges.

Dependencies:
- Relies on kernel integer typedefs and layout-sensitive ABI expectations from the DIAG interface.
- Consumed directly by `dasd_diag.c`.

Integration role:
- Defines the exact memory layout passed to firmware/hypervisor DIAG calls and used by interrupt completion paths.
- Alignment attributes (`aligned(4)` / `aligned(8)`) are part of correctness, not style.

Risks:
- Any layout change here is ABI-breaking for `diag 0x250`.
- `void *buffer` inside `struct dasd_diag_bio` and `struct dasd_diag_bio *bio_list` in `struct dasd_diag_rw_io` make pointer width and packing assumptions explicit; this is why the 64-bit format flag is always enabled.
- Sparse comments mean readers need to cross-check field meaning from usage in `dasd_diag.c`.

Study notes:
- This header is best read together with the code that fills each field in `dasd_diag.c`; the semantics are mostly encoded by usage rather than comments.
- The split between `init_io` and `rw_io` structures mirrors the DIAG command set exactly.
