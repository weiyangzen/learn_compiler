# Research: sources/bpf-next/net/iucv/Makefile

Source group: `group-004084-d75c0d6e1f7d`
Grouped report: `Docs/researches/groups/group-004084-d75c0d6e1f7d_research.md`

## `sources/bpf-next/net/iucv/Makefile`
Build rules for the IUCV networking subtree.

Important symbols and configuration:
- `obj-$(CONFIG_IUCV) += iucv.o`
- `obj-$(CONFIG_AFIUCV) += af_iucv.o`

Dependencies and integration role:
- Build output is directly keyed off the Kconfig symbols from the same directory.
- Separates the low-level IUCV base infrastructure (`iucv.o`) from the AF_IUCV socket layer (`af_iucv.o`).

Risks and study notes:
- None in logic; this file is useful for tracing which runtime pieces exist under different S390 configs.
