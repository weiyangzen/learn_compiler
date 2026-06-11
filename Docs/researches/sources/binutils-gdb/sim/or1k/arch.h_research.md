# Research: sources/binutils-gdb/sim/or1k/arch.h

Source group: `group-000630-da1df6b97510`
Grouped report: `Docs/researches/groups/group-000630-da1df6b97510_research.md`

## `sources/binutils-gdb/sim/or1k/arch.h`
- Purpose: machine-generated OR1K architecture constants/types header.
- Important symbols/config: fixes `TARGET_BIG_ENDIAN 1`; aliases machine word/address integral types (`WI`, `UWI`, `AI`, `IAI`); defines `MODEL_TYPE` (`MODEL_OR1200`, `MODEL_OR1200ND`) and `UNIT_TYPE` (`UNIT_NONE`, `UNIT_OR1200_U_EXEC`, `UNIT_OR1200ND_U_EXEC`).
- Dependencies: CGEN-generated type universe and whatever includes consume these enums/macros.
- Integration role: compile-time architecture metadata shared by generated OR1K simulator code.
- Risks: the hardcoded big-endian target assumption is ABI-significant; any mismatch with external tooling or machine descriptions would be structural, not incidental.
- Study notes: this header is mostly declarative, but it tells you the simulator model space and execution-unit taxonomy visible to generated OR1K code.
