# Research: sources/bpf-next/drivers/w1/Makefile

Source group: `group-003510-ed7c5da226b3`
Grouped report: `Docs/researches/groups/group-003510-ed7c5da226b3_research.md`

## `sources/bpf-next/drivers/w1/Makefile`
Purpose: build rules for the W1 core and its subdirectories.

Important symbols/configuration: `obj-$(CONFIG_W1) += wire.o`; `wire-objs := w1.o w1_int.o w1_family.o w1_netlink.o w1_io.o`; always descends into `masters/` and `slaves/`.

Dependencies: `CONFIG_W1`.

Integration role: defines the composition of the core W1 module and ensures master/slave subtrees are considered during build.

Risks: none at runtime; build composition shows that `w1_netlink.o` is linked into the core whenever `CONFIG_W1` is enabled, with finer behavior likely gated in source.

Study notes: useful for mapping where bus framework logic lives versus per-master transport drivers.
