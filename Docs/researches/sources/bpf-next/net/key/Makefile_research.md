# Research: sources/bpf-next/net/key/Makefile

Source group: `group-004084-d75c0d6e1f7d`
Grouped report: `Docs/researches/groups/group-004084-d75c0d6e1f7d_research.md`

## `sources/bpf-next/net/key/Makefile`
Build rule for the net/key subtree’s AF_KEY socket implementation.

Important symbols and configuration:
- `obj-$(CONFIG_NET_KEY) += af_key.o`

Dependencies and integration role:
- Connects the AF_KEY implementation object to the `CONFIG_NET_KEY` Kconfig symbol.

Risks and study notes:
- No logic here; it is only a build inclusion point.
