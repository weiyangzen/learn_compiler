# Research: sources/bpftrace/src/util/cpus.h

Source group: `group-004698-56a876a28d2b`
Grouped report: `Docs/researches/groups/group-004698-56a876a28d2b_research.md`

## `sources/bpftrace/src/util/cpus.h`
Declares CPU topology helpers. It is a small interface layer for runtime and codegen users needing CPU counts/IDs. Study note: `get_max_cpu_id()` is not the literal max possible CPU ID; it is a verifier-oriented mask bound.
