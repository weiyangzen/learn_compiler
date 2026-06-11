# Research: sources/bpf-next/arch/powerpc/sysdev/cpm2_pic.c

Source group: `group-000852-435eea665e64`
Grouped report: `Docs/researches/groups/group-000852-435eea665e64_research.md`

## `sources/bpf-next/arch/powerpc/sysdev/cpm2_pic.c`
Implements the CPM2 internal interrupt controller with hand-written IRQ-to-register/bit lookup tables, an `irq_chip`, and a linear irqdomain. The core integration points are `cpm2_get_irq()` and `cpm2_pic_init()`; correctness is dominated by the non-obvious mapping tables and sense-type programming rules.
