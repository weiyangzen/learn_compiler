# Research: sources/bpf-next/drivers/reset/reset-ti-syscon.c

Source group: `group-003140-efd19f78be2b`
Grouped report: `Docs/researches/groups/group-003140-efd19f78be2b_research.md`

## `sources/bpf-next/drivers/reset/reset-ti-syscon.c`
- Purpose: generic TI syscon/regmap reset driver where DT property `ti,reset-bits` fully describes assert/deassert/status register locations and semantics.
- Key symbols: `ti_syscon_reset_control` holds six register/bit fields plus flags (`ASSERT_SET`, `STATUS_NONE`, etc. from DT binding header); probe parses the property in 7-cell groups into a control array.
- Dependencies/integration: parent OF node must be a syscon; control semantics are entirely data-driven and use `regmap_write_bits()` / `regmap_read()`.
- Risks/study notes: malformed DT description is a hard failure; no custom `of_xlate`, so reset IDs are positional indexes into the parsed array; study the binding flags carefully because polarity is encoded there, not in driver logic.
