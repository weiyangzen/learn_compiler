# Research: sources/bpf-next/arch/s390/include/asm/nmi.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/nmi.h`
Machine-check/NMI definitions: MCIC bit masks, decoded `union mci`, MCESA sizing/origin rules, `struct mcesa`, and machine-check allocation/handling APIs. Integration is with lowcore machine-check save areas and `pt_regs` dispatch. Risk is again ABI rigidity plus the need to preserve valid-register bits correctly when interpreting or saving machine-check context.
