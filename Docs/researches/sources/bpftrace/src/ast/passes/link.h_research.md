# Research: sources/bpftrace/src/ast/passes/link.h

Source group: `group-004689-a486bbd62612`
Grouped report: `Docs/researches/groups/group-004689-a486bbd62612_research.md`

## `sources/bpftrace/src/ast/passes/link.h`
- Purpose: declares external-object/link states and link-pass error type.
- Important symbols: `BpfExternObjects` carries filesystem paths; `LinkError` formats `"linking <origin>: <strerror(err)>"`; `CreateExternObjectPass()` and `CreateLinkPass()` expose the backend link stages.
- Dependencies/integration: ties the generic pass manager to filesystem paths and `Result<>`-based error propagation.
- Risks/study notes: `LinkError` preserves only a path-like origin plus integer error code, so any richer libbpf context must be handled elsewhere if needed.
