# Research: sources/bpf-next/tools/perf/util/annotate-arch/annotate-arc.c

Source group: `group-004544-bdbcccd70aed`
Grouped report: `Docs/researches/groups/group-004544-bdbcccd70aed_research.md`

## `sources/bpf-next/tools/perf/util/annotate-arch/annotate-arc.c`
Purpose: ARC architecture descriptor for annotation/disassembly.

Important symbols/configuration: `arch__new_arc()` allocates `struct arch`, sets name/id, and selects `';'` as objdump comment char.

Dependencies/integration: plugs into the generic disassembly/annotation architecture registry.

Risks: minimal; only alloc/init.

Study notes: simplest architecture file in the set.
