# Research: sources/bpf-next/arch/nios2/include/uapi/asm/signal.h

Source group: `group-000799-3d49ea12aab2`
Grouped report: `Docs/researches/groups/group-000799-3d49ea12aab2_research.md`

## `sources/bpf-next/arch/nios2/include/uapi/asm/signal.h`
Purpose: Nios II-specific userspace signal ABI tweak. It defines `SA_RESTORER` then includes generic signal definitions, enabling the fixed sigreturn trampoline path. Integration role: consumed by libc/kernel signal setup.
