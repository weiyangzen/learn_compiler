# Research: sources/binutils-gdb/sim/ppc/idecode_fields.h

Source group: `group-000639-98fbb20f9c38`
Grouped report: `Docs/researches/groups/group-000639-98fbb20f9c38_research.md`

## `sources/binutils-gdb/sim/ppc/idecode_fields.h`
- Purpose: generated-semantic convenience macros for instruction fields, architectural mode checks, reservations, register aliases, and label synthesis.
- Important symbols: `NIA`, `CIA`, `RESERVE*`, `IEA`, `EXTS`, split-field helpers like `SPR_5_9_`, `TO_0_`, `BO_0_`, plus `GOTO`/`LABEL` based on `MY_PREFIX`.
- Dependencies: assumes `processor`, decoded field variables, register macros, and utility macros from the simulator core.
- Integration role: lets generated code use names close to the ISA pseudocode while still resolving to C expressions.
- Risks/study notes: many macros are context-sensitive and not self-contained; `real_addr` directly calls VM translation helpers, so memory-side semantics are tightly coupled to the VM layer.
