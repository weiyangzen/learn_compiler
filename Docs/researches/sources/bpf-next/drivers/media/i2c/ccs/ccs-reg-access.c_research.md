# Research: sources/bpf-next/drivers/media/i2c/ccs/ccs-reg-access.c

Source group: `group-002132-967440d3089d`
Grouped report: `Docs/researches/groups/group-002132-967440d3089d_research.md`

## `sources/bpf-next/drivers/media/i2c/ccs/ccs-reg-access.c`
- Centralized register I/O layer. It wraps CCI/regmap reads and writes, unit conversion for encoded numeric registers, firmware-backed read-only register overlay, quirk interception, and bulk manufacturer-register writes.
- Important symbols: `ccs_reg_conv()` interprets `CCS_FL_FLOAT_IREAL` / `CCS_FL_IREAL`; `ccs_static_data_read_ro_reg()` checks parsed firmware blobs before live hardware reads; `ccs_write_data_regs()` replays arbitrary-length register payloads in 32-byte chunks with retries.
- Dependencies: relies on `ccs-regs.h` private flag bits, `ccs-data.h` register arrays, the quirk interface, and Linux regmap/CCI helpers.
- Integration role: almost every higher-level operation in `ccs-core.c` uses the `ccs_read()` / `ccs_write()` macros from `ccs-reg-access.h`, so this file is where live hardware access policy is actually enforced.
- Risks/study notes: `__ccs_read_addr(..., bool only8, ...)` never uses `only8`, so the “8-only” path is not actually implemented there; read-only static-data lookup is a linear scan over firmware ranges; register writes are not grouped/latched here, so sequencing assumptions live in callers.
