# Research: sources/bpf-next/arch/arm64/tools/gen-sysreg.awk

Source group: `group-000744-689464a260f7`
Grouped report: `Docs/researches/groups/group-000744-689464a260f7_research.md`

## `sources/bpf-next/arch/arm64/tools/gen-sysreg.awk`
- Purpose: parses a structured sysreg description language into macroized register IDs, field masks/shifts/widths, and RES0/RES1/UNKN masks.
- Key symbols: block stack (`block_push/pop`), `parse_bitdef()`, `define_field()`, `define_resx_unkn()`, handlers for `Sysreg`, `SysregFields`, `Prefix`, `Enum`.
- Dependencies/integration: generates `sysreg-defs.h` for kernel ARM64 register definitions.
- Risks: format is strict and stateful; field ordering must descend from bit 63 with no gaps unless explicitly terminated by `Fields/Mapping`.
- Study notes: the parser enforces layout consistency, so it doubles as schema validation for the source tables.
