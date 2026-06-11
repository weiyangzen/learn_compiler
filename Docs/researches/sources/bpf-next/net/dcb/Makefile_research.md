# Research: sources/bpf-next/net/dcb/Makefile

Source group: `group-004054-db5c3c9e6e1c`
Grouped report: `Docs/researches/groups/group-004054-db5c3c9e6e1c_research.md`

## `sources/bpf-next/net/dcb/Makefile`
- Purpose: builds the DCB subsystem objects.
- Important symbols/configuration: `obj-y += dcbnl.o dcbevent.o`.
- Integration role: `dcbnl.o` provides rtnetlink/UAPI handling; `dcbevent.o` provides notifier fanout.
- Risks/study notes: nothing conditional is visible in this file; Kconfig is the effective on/off switch.
