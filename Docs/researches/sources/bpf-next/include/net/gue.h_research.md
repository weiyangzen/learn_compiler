# Research: sources/bpf-next/include/net/gue.h

Source group: `group-003833-7c582fba7fa4`
Grouped report: `Docs/researches/groups/group-003833-7c582fba7fa4_research.md`

## `sources/bpf-next/include/net/gue.h`
- Purpose: Generic UDP Encapsulation wire-format and option-validation helpers.
- Important symbols: `struct guehdr`, standard/private flag constants, option-length calculators, and `validate_gue_flags()`.
- Dependencies/integration: endian-specific bitfield layout from `<asm/byteorder.h>`; intended to be consumed by FOU/GUE encapsulation and receive code.
- Risks/study notes: `guehdr_priv_flags_len()` currently returns zero, so private option handling is intentionally minimal; validation treats unknown standard or private bits as fatal.
