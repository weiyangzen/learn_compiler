# Research: sources/bpf-next/arch/arc/include/asm/dsp.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/asm/dsp.h`
Defines `struct dsp_callee_regs`, the per-task saved DSP/AGU register set. Integration role is storage layout used by `dsp-impl.h` save/restore logic and by thread structures. Risk: field names must stay aligned with AUX register macro names for offset-based macros to work.
