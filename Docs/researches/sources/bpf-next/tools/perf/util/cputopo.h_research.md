# Research: sources/bpf-next/tools/perf/util/cputopo.h

Source group: `group-004548-aaa4cb547993`
Grouped report: `Docs/researches/groups/group-004548-aaa4cb547993_research.md`

## `sources/bpf-next/tools/perf/util/cputopo.h`
- Purpose: topology data structure definitions and exported constructors/helpers.
- Important symbols/config: `struct cpu_topology`, `struct numa_topology[_node]`, `struct hybrid_topology[_node]`, plus APIs described above.
- Dependencies: Linux integer types.
- Integration role: shared interface for consumers needing summarized topology rather than raw sysfs files.
- Risks: the stored CPU list strings are ABI-derived text, not parsed normalized sets.
- Study notes: comments document the sysfs source paths and expected string formats, which is valuable for downstream interpretation.
