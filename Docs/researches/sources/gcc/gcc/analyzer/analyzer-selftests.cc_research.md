# Research: sources/gcc/gcc/analyzer/analyzer-selftests.cc

## Purpose
This file provides minimal shared selftest support for analyzer-specific unit tests and centralizes dispatch of the analyzer selftest suite.

## Important APIs/Data Structures
- `build_global_decl(const char *name, tree type)`: creates a `VAR_DECL` marked `TREE_STATIC` to simulate file-scope globals in tests.
- `run_analyzer_selftests()`: invokes per-module analyzer selftest entrypoints.

## Control Flow
- `build_global_decl` constructs a declaration node with `build_decl`, assigns an identifier, and marks it static.
- `run_analyzer_selftests` is compiled only under `CHECKING_P`; inside that, it further guards actual execution with `ENABLE_ANALYZER`.
- The runner invokes test families in a fixed sequence such as constraint manager, program state, region model, state machines, and store tests.

## Dependencies
- GCC tree/stringpool support for building declaration nodes.
- Declarations from `analyzer-selftests.h`.
- Many other analyzer modules indirectly, via the per-file test entrypoints.

## Integration Points
- GCC checking builds can call `ana::selftest::run_analyzer_selftests`.
- Test helpers like `build_global_decl` provide shared scaffolding used by multiple analyzer unit tests.

## Risks
- The test list is manual; newly added analyzer selftests must be wired in explicitly or they will never run.
- The helper constructs simplified globals, so tests relying on more realistic declaration metadata must set it up themselves.

## Test/Build Signals
- Entire file is active only for `CHECKING_P`.
- `ENABLE_ANALYZER` adds a second build gate, preventing analyzer selftests from running in non-analyzer builds.
