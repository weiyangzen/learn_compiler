# Research: sources/bpftrace/src/ast/passes/ap_probe_expansion.h

Source group: `group-004688-c83b6963ff97`
Grouped report: `Docs/researches/groups/group-004688-c83b6963ff97_research.md`

## `sources/bpftrace/src/ast/passes/ap_probe_expansion.h`
- Purpose: declares attach-point expansion modes and the pass output state that records expansion decisions and expanded function lists.
- Important symbols/config: `ExpansionType` enum documents three expansion models plus `NONE`; `ExpansionResult` maps `AttachPoint*` to expansion type and to `std::set<std::string>` of expanded functions.
- Dependencies: AST node types and pass framework.
- Integration role: this is the typed state emitted by `CreateProbeAndApExpansionPass()` and consumed indirectly by later compilation stages that need to know how a probe was expanded.
- Risks: keyed by raw `AttachPoint*`; correctness depends on node identity stability after transformations.
- Study notes: expanded function storage is only a set of strings, not richer metadata; for multi/session expansions, this is the only visible retained expansion payload here.
