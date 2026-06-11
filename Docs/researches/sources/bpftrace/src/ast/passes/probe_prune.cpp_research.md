# Research: sources/bpftrace/src/ast/passes/probe_prune.cpp

Source group: `group-004690-680ff4a1a9ba`
Grouped report: `Docs/researches/groups/group-004690-680ff4a1a9ba_research.md`

## `sources/bpftrace/src/ast/passes/probe_prune.cpp`
- Purpose: handles probes whose attach-point expansion produced no valid attach points.
- Important symbols/configuration: `CreateProbePrunePass()`, `ConfigMissingProbes` behavior (`error` vs `warn` vs prune).
- Dependencies/integration: uses `BPFtrace` config and `Program::clear_empty_probes()`.
- Risks/study notes: in non-error modes the pass mutates the program by removing empty probes, which can change script behavior; warning text calls that out explicitly.
