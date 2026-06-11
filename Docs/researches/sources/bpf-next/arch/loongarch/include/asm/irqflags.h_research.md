# Research: sources/bpf-next/arch/loongarch/include/asm/irqflags.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/irqflags.h`
Implements local interrupt enable/disable/save/restore using CSR `CRMD.IE`. All operations are done with `csrxchg`/`csrrd`, and `arch_irqs_disabled*()` inspect the saved flag bit. Integration is core locking/irq code; study note is the explicit use of `t0` as the mask register in inline asm.
