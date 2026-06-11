# Research: sources/bpftrace/src/functions.cpp

Source group: `group-004693-7f4c58ec77f1`
Grouped report: `Docs/researches/groups/group-004693-7f4c58ec77f1_research.md`

## `sources/bpftrace/src/functions.cpp`
- Purpose: function registry implementation for builtin, script, and external callable functions.
- Important symbols: `FunctionRegistry::add()` rejects duplicate non-builtin definitions per fully qualified name; `can_implicit_cast()` defines relaxed compatibility rules; `get()` resolves by `(namespace,name)` and emits AST diagnostics on failure.
- Dependencies: `SizedType::FitsInto()`, string/pointer predicates on `SizedType`, AST diagnostics via `ast::Node`.
- Integration role: central callable-symbol table used during semantic analysis to resolve script calls and imported/external functions.
- Risks: no true overload set beyond builtin-vs-nonbuiltin shadowing; `get()` assumes at most two candidates and only validates the preferred one, so richer overloads are intentionally unsupported.
- Study notes: strings can implicitly cast to `char*`-like pointers and to other string types; non-builtin definitions shadow builtins of the same fq-name.
