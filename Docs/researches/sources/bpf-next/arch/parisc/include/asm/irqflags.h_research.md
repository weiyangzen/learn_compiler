# Research: sources/bpf-next/arch/parisc/include/asm/irqflags.h

Source group: `group-000801-fa8eacded044`
Grouped report: `Docs/researches/groups/group-000801-fa8eacded044_research.md`

## `sources/bpf-next/arch/parisc/include/asm/irqflags.h`
Low-level interrupt enable/disable/save/restore using `ssm`, `rsm`, and `mtsm`, plus a config-guarded spinlock misuse trap. This underpins all local IRQ critical sections; risk is that saved flags are full PSW state, not a standalone IRQ mask token.
