# Research: sources/bpf-next/net/kcm/Makefile

Source group: `group-004084-d75c0d6e1f7d`
Grouped report: `Docs/researches/groups/group-004084-d75c0d6e1f7d_research.md`

## `sources/bpf-next/net/kcm/Makefile`
Build rules for KCM.

Important symbols and configuration:
- `obj-$(CONFIG_AF_KCM) += kcm.o`
- `kcm-y := kcmsock.o kcmproc.o`

Dependencies and integration role:
- `kcmsock.o` contains the protocol logic; `kcmproc.o` adds procfs visibility.
- Enabled only when `CONFIG_AF_KCM` is set.

Risks and study notes:
- Useful for locating the split between runtime behavior and observability.
