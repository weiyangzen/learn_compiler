# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/must_tail_call_plugin.cc

## Purpose
This plugin marks every `CALL_EXPR` outside `main` as requiring tail-call optimization. It is a targeted test tool used to force GCC down must-tail validation paths without requiring source annotations in each testcase.

## Important APIs/Data Structures
Key APIs are `register_callback`, `PLUGIN_PRE_GENERICIZE`, `walk_tree`, `DECL_SAVED_TREE`, and the `CALL_EXPR_MUST_TAIL_CALL` flag. `cb_walk_tree_fn` is the tree walker callback that identifies call expressions. `callback` receives each function declaration before genericization and skips `main` by comparing `DECL_NAME`.

## Control Flow
`plugin_init` performs version checking with `plugin_default_version_check` and registers `callback` on `PLUGIN_PRE_GENERICIZE`. For each function, `callback` skips `main` and otherwise walks `DECL_SAVED_TREE`. `cb_walk_tree_fn` marks every encountered `CALL_EXPR` as must-tail, leaving the frontend/middle-end to diagnose any invalid sites later.

## Dependencies
The file depends heavily on GCC tree and pass internals via headers like `tree.h`, `tree-pass.h`, `plugin-version.h`, and related middle-end headers. It uses standard plugin entrypoint conventions and requires a matching GCC version.

## Integration Points
This plugin is the active engine behind `must-tail-call-1.c` and `must-tail-call-2.c`. By operating at `PLUGIN_PRE_GENERICIZE`, it affects source-level call expressions before lowerings can obscure their origin.

## Risks
The implementation is intentionally blunt: it marks every call in non-`main` functions, which would be unsuitable outside a test environment. It also does not use `walk_subtrees` or filter special call forms, so any change in tree shape or call representation could alter coverage. The plugin relies on internal macros like `CALL_EXPR_MUST_TAIL_CALL` that can evolve with GCC internals.

## Test/Build Signals
Successful plugin initialization and loading should cause the positive and negative tail-call tests to exhibit the expected behavior. There are no explicit plugin-side prints; the downstream diagnostics are the observable signal.

