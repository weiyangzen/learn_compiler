# Research: sources/bpf-next/arch/arc/Kbuild

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/Kbuild`
Top-level ARC subdir aggregation: always builds `kernel/`, `mm/`, `net/`, and marks `boot/` as a clean-only subdir. This is pure build plumbing. Study note: all ARC source selection fans out from here plus `arch/arc/Makefile`.
