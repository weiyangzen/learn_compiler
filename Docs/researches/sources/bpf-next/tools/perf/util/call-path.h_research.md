# Research: sources/bpf-next/tools/perf/util/call-path.h

Source group: `group-004547-8057b20b40e5`
Grouped report: `Docs/researches/groups/group-004547-8057b20b40e5_research.md`

## `sources/bpf-next/tools/perf/util/call-path.h`
- Purpose: data model and API for call-path trees.
- Important symbols/config: `struct call_path`, `struct call_path_block`, `struct call_path_root`, block sizing macros, `call_path__findnew()`.
- Dependencies/integration: used by callgraph/db-export style code that needs stable call-path identities.
- Risks: `in_kernel` is inferred from IP threshold in the `.c` implementation, so callers must pass correct kernel-start `ks`.
- Study notes: this is a context-sensitive callgraph building block, not a generic stack container.
