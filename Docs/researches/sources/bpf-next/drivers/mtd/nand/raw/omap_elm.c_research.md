# Research: sources/bpf-next/drivers/mtd/nand/raw/omap_elm.c

Source group: `group-002343-d97f6f6def63`
Grouped report: `Docs/researches/groups/group-002343-d97f6f6def63_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/omap_elm.c`
- Purpose: TI OMAP ELM helper/driver that offloads BCH error-location work; it exports `elm_config()` and `elm_decode_bch_error_page()` for NAND/GPMC-side users rather than owning NAND I/O itself.
- Important symbols: `struct elm_info` holds MMIO base, completion, BCH mode, step count, syndrome size, and suspend context; register macros define per-vector syndrome/status/error-location windows; `elm_load_syndrome()`, `elm_start_processing()`, and `elm_error_correction()` implement the decode pipeline.
- Dependencies/integration: depends on `platform_data/elm.h` types like `enum bch_ecc`, `ERROR_VECTOR_MAX`, and `struct elm_errorvec`; bound as a platform driver via `"ti,am3352-elm"` / `"ti,am64-elm"` and runtime-PM enabled during probe.
- Risks/study notes: decode path waits with `wait_for_completion()` and has no timeout; validation allows some `ecc_steps > ERROR_VECTOR_MAX` cases even though many arrays/register loops are clearly sized around `ERROR_VECTOR_MAX`; suspend/restore logic is subtle and `elm_context_restore()` rewrites fragment 6 with only `ELM_SYNDROME_VALID`, which is worth double-checking against hardware semantics.
