# Research: sources/bpf-next/drivers/acpi/acpica/acopcode.h

Source group: `group-001019-03bffc4238d0`
Grouped report: `Docs/researches/groups/group-001019-03bffc4238d0_research.md`

## `sources/bpf-next/drivers/acpi/acpica/acopcode.h`
- Purpose: AML opcode metadata tables expressed as preprocessor macros for parse-time and runtime argument signatures.
- Important symbols/config: opcode bounds (`MAX_EXTENDED_OPCODE`, `_UNK`, `_ASC`, `_NAM`, `_PFX`); `ARGP_*` macros for parser arguments and `ARGI_*` macros for interpreter/runtime operand requirements.
- Dependencies: the argument-packing helpers come from `acmacros.h`; actual opcode table population happens elsewhere (`psopcode.c` per comments).
- Integration role: acts as declarative schema for AML instruction decoding, letting parser and interpreter share consistent argument descriptions.
- Risks: this data is effectively executable spec; any mismatch between `ARGP_*` and `ARGI_*` signatures or real opcode semantics breaks parsing or execution broadly.
- Study notes: compare parse vs runtime forms for the same opcode to see where name resolution, target handling, and type coercion happen.
