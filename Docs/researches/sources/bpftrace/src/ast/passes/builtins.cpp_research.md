# Research: sources/bpftrace/src/ast/passes/builtins.cpp

Source group: `group-004688-c83b6963ff97`
Grouped report: `Docs/researches/groups/group-004688-c83b6963ff97_research.md`

## `sources/bpftrace/src/ast/passes/builtins.cpp`
- Purpose: validates builtin usage by probe context and folds a subset of compile-time builtins/calls into literal AST nodes.
- Important symbols/config: `Builtins::check()` folds `__builtin_arch`, `__builtin_safe_mode`, `__builtin_probe`, `__builtin_probetype`, `__builtin_elf_is_exe`, `__builtin_elf_ino`; `visit(Call&)` folds `__builtin_signal_num`, `__builtin_kfunc_exist`, `__builtin_kfunc_allowed`, `__builtin_is_literal`; `visit(Builtin&)` validates contextual builtins such as `ctx`, `__builtin_func`, `__builtin_retval`, `argN`, `__builtin_usermode`, and `args`.
- Dependencies: AST visitor/mutation, probe-type to BPF prog-type mapping, architecture calling convention helpers, kernel feature flags, signal-name mapping, path helpers.
- Integration role: this pass is both semantic validation and constant folding. It keeps many builtin checks close to probe semantics before later typing/codegen.
- Risks: probe-sensitive checks rely on `top_level_node_` being a `Probe`; some compile-time builtins intentionally remain deferred because probe expansion timing matters; `for` loops explicitly ban `argN`/`retval` because callback context lacks BPF ctx plumbing.
- Study notes: separate “folded now” builtins from “validated only” builtins. The pass mutates AST expressions in place when folding succeeds.
