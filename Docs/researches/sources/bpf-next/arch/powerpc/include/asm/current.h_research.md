# Research: sources/bpf-next/arch/powerpc/include/asm/current.h

Source group: `group-000811-272027942795`
Grouped report: `Docs/researches/groups/group-000811-272027942795_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/current.h`
Purpose: provides fast `current` task access. PPC64 loads it from PACA in `r13`; PPC32 keeps `current` permanently in register `r2`.
Key symbols/config: `get_current()`, PPC64 `offsetof(struct paca_struct, __current)`, PPC32 `register struct task_struct *current asm("r2")`.
Integration/risk/study: This is deeply ABI/compiler-sensitive low-level code. The PPC64 comment notes the compiler may cache `get_current()`.
