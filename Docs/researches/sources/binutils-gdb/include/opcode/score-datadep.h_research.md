# Research: sources/binutils-gdb/include/opcode/score-datadep.h

Source group: `group-000489-8fac3c289394`
Grouped report: `Docs/researches/groups/group-000489-8fac3c289394_research.md`

## `sources/binutils-gdb/include/opcode/score-datadep.h`
- Purpose: tiny SCORE hazard/dependency table for assembler-side pipeline checks. It maps mnemonic classes to bubble counts and warning/error behavior.
- Important symbols: `enum insn_type_for_dependency`, `struct insn_to_dependency`, `struct data_dependency`, and the two static tables. In the visible data only `mtcr` is classified specially, and only writes to `"cr0"` introduce a dependency against all following instructions.
- Dependencies/integration/risks: this header is data-only and likely consumed directly by SCORE assembler scheduling/validation logic. Coverage is intentionally narrow here; the main risk is under-modeling hazards, since only one instruction/register pair is represented in the visible table.
