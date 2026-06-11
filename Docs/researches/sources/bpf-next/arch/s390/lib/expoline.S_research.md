# Research: sources/bpf-next/arch/s390/lib/expoline.S

Source group: `group-000873-bb6fb12a00f1`
Grouped report: `Docs/researches/groups/group-000873-bb6fb12a00f1_research.md`

## `sources/bpf-next/arch/s390/lib/expoline.S`
- Purpose: emits external branch-thunk symbols for expoline/speculation mitigation support.
- Important symbols: `GEN_ALL_BR_THUNK_EXTERN` iterates registers `%r1`..`%r15` and expands `GEN_BR_THUNK_EXTERN`.
- Dependencies: `asm/nospec-insn.h` macros and linker-visible thunk naming conventions.
- Integration role: supplies thunk entry points when `CONFIG_EXPOLINE_EXTERN` is enabled.
- Risks: entirely macro-driven; correctness depends on included nospec macro definitions and assembler expansion.
- Study notes: this file is a declaration/emission shim, not the thunk algorithm itself.
