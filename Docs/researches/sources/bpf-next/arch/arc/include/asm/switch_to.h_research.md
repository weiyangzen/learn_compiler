# Research: sources/bpf-next/arch/arc/include/asm/switch_to.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/asm/switch_to.h`
Defines `switch_to(prev, next, last)` wrapper around `dsp_save_restore`, `fpu_save_restore`, and `__switch_to`, followed by `mb()`. Integration role is task context switching. Risk: ordering of auxiliary state save/restore relative to `__switch_to` is fixed here and must match assembly context-switch code.
