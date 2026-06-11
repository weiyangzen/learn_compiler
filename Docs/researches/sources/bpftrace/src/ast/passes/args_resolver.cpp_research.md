# Research: sources/bpftrace/src/ast/passes/args_resolver.cpp

Source group: `group-004688-c83b6963ff97`
Grouped report: `Docs/researches/groups/group-004688-c83b6963ff97_research.md`

## `sources/bpftrace/src/ast/passes/args_resolver.cpp`
- Purpose: resolves the `args` builtin and `__builtin_retval` support into concrete struct definitions for supported probe types.
- Important symbols/config: `ArgsResolver::resolve_args(const AttachPoint&)` dispatches by probe type: BTF for `fentry/fexit` and `rawtracepoint`, tracepoint format parsing for `tracepoint`, DWARF for `uprobe`; uprobe rejects stack-passed arguments by comparing field count against `arch::Host::arguments().size()`.
- Dependencies: `BPFtrace` BTF and DWARF interfaces, `TracepointFormatParser`, `probe_types`, architecture register conventions, diagnostics/result machinery.
- Integration role: populates `bpftrace_.structs` with the resolved args record under `probe.args_typename()`, enabling later type checking/codegen for `args.*`.
- Risks: assumes probes are already fully expanded to a single attach point; ambiguous/missing `args_typename()` becomes an error; uprobe support depends on debuginfo and excludes stack-passed args entirely.
- Study notes: this pass does not rewrite AST uses of `args`; it only ensures the backing struct type exists in the struct registry.
