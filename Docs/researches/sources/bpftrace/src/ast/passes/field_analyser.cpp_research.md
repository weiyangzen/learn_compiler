# Research: sources/bpftrace/src/ast/passes/field_analyser.cpp

Source group: `group-004689-a486bbd62612`
Grouped report: `Docs/researches/groups/group-004689-a486bbd62612_research.md`

## `sources/bpftrace/src/ast/passes/field_analyser.cpp`
- Purpose: resolves struct/field/type information early enough to drive later typing, BTF/DWARF collection, and clang/BTF fallback requests.
- Important symbols: `FieldAnalyser` tracks a rolling `sized_type_`, probe context (`probe_type_`, `prog_type_`, `attach_func_`, `probe_`), and local `var_types_`; `resolve_fields()` asks DWARF first, then BTF; `resolve_type()` resolves parsed type references for `sizeof`, `offsetof`, and `typeof`.
- Dependencies/integration: depends on `BPFtrace` type stores (`btf_`, `structs`, `btf_set_`), attach-point DWARF lookup, and AST nodes like `Builtin`, `FieldAccess`, `Cast`, `Assign*`. It bridges unresolved AST references to either concrete `SizedType` info or “ask clang/BTF later” via `btf_set_`.
- Risks/study notes: `args` handling is stateful via `has_builtin_args_`, so `args.field` resolution depends on traversal order. In `visit(Probe)`, per-attach-point metadata is overwritten in a loop before visiting the shared body; if attach points differ materially, the last attach point wins for fields like `ctx`/iterator type.
