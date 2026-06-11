# Research: sources/bpf-next/arch/powerpc/sysdev/ehv_pic.c

Source group: `group-000852-435eea665e64`
Grouped report: `Docs/researches/groups/group-000852-435eea665e64_research.md`

## `sources/bpf-next/arch/powerpc/sysdev/ehv_pic.c`
Implements the ePAPR Embedded Hypervisor PIC with irqdomain mapping, IRQ type translation, CPU affinity updates, and a special direct-EOI path via per-CPU MPIC registers. Important symbols are `ehv_pic_get_irq()`, `ehv_pic_init()`, and the two irq chips; the design relies on hypervisor `ev_int_*` calls and global singleton state.
