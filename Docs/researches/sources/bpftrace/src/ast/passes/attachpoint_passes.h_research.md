# Research: sources/bpftrace/src/ast/passes/attachpoint_passes.h

Source group: `group-004688-c83b6963ff97`
Grouped report: `Docs/researches/groups/group-004688-c83b6963ff97_research.md`

## `sources/bpftrace/src/ast/passes/attachpoint_passes.h`
- Purpose: declares `FunctionInfo`, `AttachPointParser`, and the parse/check pass factories.
- Important symbols/config: `FunctionInfo` is pass state wrapping references to `symbols::KernelInfo` and `symbols::UserInfo`; `AttachPointParser` exposes only `parse()`, with private per-provider parsing helpers and parser state (`parts_`, `errs_`, `new_attach_points`, `has_iter_ap_`).
- Dependencies: AST/pass framework, `BPFtrace`, kernel/user symbol interfaces.
- Integration role: provides the typed symbol-information dependency consumed by attach-point passes and documents parser decomposition.
- Risks: `FunctionInfo` stores references, so lifetime is external; `AttachPointParser` keeps mutable per-attach-point state and a non-owning `AttachPoint*`.
- Study notes: if tracing pass dependencies, `FunctionInfo` is the state object to look for in the pipeline.
