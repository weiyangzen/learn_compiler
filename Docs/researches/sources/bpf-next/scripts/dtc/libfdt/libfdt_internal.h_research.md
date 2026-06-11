# Research: sources/bpf-next/scripts/dtc/libfdt/libfdt_internal.h

Source group: `group-004185-cff8d419c085`
Grouped report: `Docs/researches/groups/group-004185-cff8d419c085_research.md`

## `sources/bpf-next/scripts/dtc/libfdt/libfdt_internal.h`
- Purpose: internal-only helpers, alignment macros, pointer math, reserve-map accessors, and validation-assumption controls shared across libfdt implementation files.
- Important symbols/configuration: `FDT_ALIGN`, `FDT_TAGALIGN`; `FDT_RO_PROBE` macro for early blob validation; `FDT_SW_MAGIC` marks sequential-write intermediate blobs; `ASSUME_*` enum and `can_assume()` gate safety/performance tradeoffs via `FDT_ASSUME_MASK`.
- Dependencies: includes `fdt.h` and expects public header macros like `fdt_off_dt_struct()`.
- Integration role: centralizes implementation details not intended for ABI exposure, especially “trust level” configuration that strips checks in constrained builds.
- Risks and study notes: assumption flags materially change safety guarantees; `ASSUME_PERFECT` explicitly tolerates malformed blobs and partial rollback failures, so behavior under adversarial input is intentionally weakened.
