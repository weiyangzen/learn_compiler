# Research: sources/binutils-gdb/sim/riscv/model_list.def

Source group: `group-000641-0dd236f04554`
Grouped report: `Docs/researches/groups/group-000641-0dd236f04554_research.md`

## `sources/binutils-gdb/sim/riscv/model_list.def`
- Purpose: single source of truth for supported RISC-V extension-set suffixes.
- Important symbols/config: macro invocations for `G`, `I`, `IM`, `IMA`, `IA`, `GC`, `IC`, `IMC`, `IMAC`, `IAC`, `E`, `EM`, `EMA`, `EA`, `EC`, `EMC`, `EMAC`, `EAC`.
- Dependencies/integration: reused by both `machs.c` and `machs.h` to generate models and enum values.
- Risks/study notes: this is a pure code-generation list; model behavior still depends on other code interpreting model names/extensions.
