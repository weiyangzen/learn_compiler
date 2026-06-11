# Research: sources/bpf-next/arch/s390/include/asm/cpu_mf-insn.h

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/include/asm/cpu_mf-insn.h`
Purpose/role: assembler-only helper that emits `STCCTM` with a customizable counter-set field. It exists to abstract opcode encoding for CPU-measurement instructions.

Integration/study note: this is included by `cpu_mf.h` via an `.include` directive so C inline asm can refer to the macro by name.
