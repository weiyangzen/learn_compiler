# Research: sources/bpf-next/tools/perf/util/thread.h

Source group: `group-004563-d0a530b76582`
Grouped report: `Docs/researches/groups/group-004563-d0a530b76582_research.md`

## `sources/bpf-next/tools/perf/util/thread.h`
Defines the `thread` object layout and a large accessor API. Key fields are maps, pid/tid lineage, comm/namespaces histories guarded by rwsems, thread stack pointer, nsinfo, source-code state, ELF machine metadata, and optional LBR stitching state; inline helpers make this header performance-sensitive and widely included. Integration role is foundational across perf util code; study note: many invariants are encoded only by accessor usage and comments, especially around reference counting and lock annotations.
