# Research: sources/bpf-next/virt/lib/Makefile

Source group: `group-004682-959d840fa78a`
Grouped report: `Docs/researches/groups/group-004682-959d840fa78a_research.md`

## `sources/bpf-next/virt/lib/Makefile`
Simple build glue: `irqbypass.o` is compiled when `CONFIG_IRQ_BYPASS_MANAGER` is enabled. Integration role is tying the library object into `virt/lib`.

Study note: this file confirms `irqbypass.c` is intended as reusable infrastructure, not KVM-specific code.
