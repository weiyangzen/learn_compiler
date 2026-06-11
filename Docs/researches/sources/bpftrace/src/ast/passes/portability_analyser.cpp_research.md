# Research: sources/bpftrace/src/ast/passes/portability_analyser.cpp

Source group: `group-004690-680ff4a1a9ba`
Grouped report: `Docs/researches/groups/group-004690-680ff4a1a9ba_research.md`

## `sources/bpftrace/src/ast/passes/portability_analyser.cpp`
- Purpose: rejects script constructs that current AOT mode cannot relocate or supply portably.
- Important symbols: `PortabilityAnalyser` visitor over `PositionalParameter`, `Builtin`, `Call`, `Cast`; `CreatePortabilityPass()`.
- Dependencies/integration: relies on diagnostics and an environment-variable side channel `__BPFTRACE_NOTIFY_AOT_PORTABILITY_DISABLED` for test infrastructure.
- Risks/study notes: blocked features are concrete and narrow here: positional params, `curtask`, `kaddr`/`__builtin_uaddr`/`cgroupid`, and struct casts; comments tie each restriction to missing runtime relocation support.
