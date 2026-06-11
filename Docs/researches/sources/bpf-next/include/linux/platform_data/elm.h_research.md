# Research: sources/bpf-next/include/linux/platform_data/elm.h

Source group: `group-003800-aa2db1d5cd44`
Grouped report: `Docs/researches/groups/group-003800-aa2db1d5cd44_research.md`

## `sources/bpf-next/include/linux/platform_data/elm.h`
- Platform interface for TI’s BCH Error Location Module used with NAND BCH ECC.
- Important symbols: `enum bch_ecc`, `ERROR_VECTOR_MAX`, `struct elm_errorvec`, and the conditional APIs `elm_decode_bch_error_page()` / `elm_config()`.
- Dependencies: implicit kernel types and `IS_ENABLED(CONFIG_MTD_NAND_OMAP_BCH)` for stub selection.
- Integration role: NAND code can configure the ELM and decode ECC syndromes when the hardware-backed BCH path is enabled.
- Risks/study notes: the public API silently degrades to inline no-op / `-ENOSYS` stubs when the config is off, so callers must handle both compile-time and runtime absence. `error_loc[16]` couples maximum correction strength to the supported BCH modes.
