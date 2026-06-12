# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/analyzer_kernel_plugin.cc

## Purpose
Implements analyzer known functions for Linux-kernel-style boundary-copy helpers so taint, copy bounds, and infoleak reasoning survive across `copy_from_user` and `copy_to_user`.

## Important APIs/Data Structures
- Analyzer/plugin classes: `copy_across_boundary_fn`, `copy_success`, `copy_failure`, `known_function_copy_from_user`, `known_function_copy_to_user`, `known_function___check_object_size`, `kernel_analyzer_events_subscriber`.
- Types/classes: `plugin_name_args`, `plugin_gcc_version`, `copy_across_boundary_fn`, `copy_success`, `copy_failure`, `known_function_copy_from_user`, `known_function_copy_to_user`, `known_function___check_object_size`.
- Key callable symbols: `impl_call_pre`, `success`, `copy_success`, `copy_failure`, `on_message`, `plugin_init`, `sorry_no_analyzer`.
- `copy_across_boundary_fn` bifurcates success/failure edges and updates analyzer taint, copy bounds, and infoleak state.

## Control Flow
Analyzer initialization registers known functions. Each modeled copy call dereferences source and destination regions, optionally tightens the byte count, bifurcates success versus failure, and updates taint/infoleak state on the success edge only.

## Dependencies
- Source-level dependencies: `#include "analyzer/common.h"`, `#include "gcc-plugin.h"`, `#include "tree.h"`, `#include "function.h"`, `#include "basic-block.h"`, `#include "gimple.h"`, `#include "gimple-iterator.h"`, `#include "diagnostic-core.h"`.
- Key harness options: `-g`.

## Integration Points
- Integration point: GCC plugin loading plus the analyzer event channel or pass manager, depending on the file.

## Risks
- These plugins depend on GCC internal APIs and analyzer internals, so refactors in region models, event channels, or pass names can invalidate the test quickly.

## Test/Build Signals
- Harness mode: `compile`.
