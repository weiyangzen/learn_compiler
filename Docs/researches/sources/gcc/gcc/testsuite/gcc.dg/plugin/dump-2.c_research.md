# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/dump-2.c

## Purpose
- Provides named call sites that drive the dumpfile test plugin through each of its supported formatting helpers.
- It uses `-fopt-info-loop-note-internals`, so nested `AUTO_DUMP_SCOPE` headings and messages must become visible.

## Important APIs/Data Structures
- Interesting call names are `test_string_literal`, `test_tree`, `test_gimple`, `test_cgraph_node`, `test_wide_int`, `test_poly_int`, and `test_scopes`.
- Each call site has a nearby `dg-message` that locks down the corresponding dump output.

## Control Flow
- During the dump-enabled pass, `dump_plugin.cc` looks at the callee name and emits the matching dump message format.
- DejaGnu compares those messages directly against the inline expectations, including optional nested-scope headings in the `-internals` variant.

## Dependencies
- Depends on `dump_plugin.cc` and GCC `-fopt-info-*` support.
- The test is compile-only; no runtime execution occurs.

## Integration Points
- Direct consumer of `dump_plugin.cc`.
- The pair demonstrates the difference between ordinary opt-info output and the extra internal scope dump enabled by `-internals`.

## Risks
- Exact dump wording is part of the contract, so small format tweaks can break the harness.
- Only a curated set of dump helpers is covered.

## Test/Build Signals
- Compiled with either `-fopt-info-loop-note` or `-fopt-info-loop-note-internals`.
- Success is visible entirely through `dg-message` matches on dump output lines.
