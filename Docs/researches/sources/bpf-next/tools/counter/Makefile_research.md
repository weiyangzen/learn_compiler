# Research: sources/bpf-next/tools/counter/Makefile

Source group: `group-004417-432078b6e5b9`
Grouped report: `Docs/researches/groups/group-004417-432078b6e5b9_research.md`

## `sources/bpf-next/tools/counter/Makefile`
- Purpose: build/install rules for `counter_example` and `counter_watch_events`.
- Important symbols/config: generated symlink `$(OUTPUT)include/linux/counter.h`, `prepare` dependency, `tools/build/Makefile.include` integration, install into `$(bindir)`.
- Dependencies/integration: builds two small UAPI consumers against the in-tree counter header.
- Risks/study notes: simple host-tool makefile; most integration value is showing the kernel tools pattern for exposing a UAPI header outside the tree.
