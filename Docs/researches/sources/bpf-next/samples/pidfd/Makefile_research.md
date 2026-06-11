# Research: sources/bpf-next/samples/pidfd/Makefile

Source group: `group-004180-832f87db0780`
Grouped report: `Docs/researches/groups/group-004180-832f87db0780_research.md`

## `sources/bpf-next/samples/pidfd/Makefile`
- Purpose: builds the `pidfd-metadata` userspace sample.
- Key config: `usertprogs-always-y += pidfd-metadata`; includes `usr/include`.
- Integration: userspace demonstration of `CLONE_PIDFD` and pidfd-backed `/proc` metadata access.
