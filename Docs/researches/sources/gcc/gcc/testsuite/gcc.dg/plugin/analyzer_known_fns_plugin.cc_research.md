# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/analyzer_known_fns_plugin.cc

## Purpose
Provides small known-function examples for the analyzer: one always returns 42, and one models a copy routine with success and failure paths.

## Important APIs/Data Structures
- Analyzer/plugin classes: `known_function_returns_42`, `known_function_attempt_to_copy`, `copy_success`, `copy_failure`, `known_fn_analyzer_events_subscriber`.
- Types/classes: `plugin_name_args`, `plugin_gcc_version`, `known_function_returns_42`, `known_function_attempt_to_copy`, `copy_success`, `copy_failure`, `known_fn_analyzer_events_subscriber`.
- Key callable symbols: `impl_call_pre`, `copy_success`, `copy_failure`, `success`, `on_message`, `plugin_init`, `sorry_no_analyzer`.
- The known-function examples show both direct return-value synthesis and a bifurcated copy model with success/failure call info.

## Control Flow
Analyzer initialization registers two known functions. One simply synthesizes a constant result, while the other dereferences source/destination regions, optionally treats zero-byte copies as a no-op, and otherwise forks success and failure states.

## Dependencies
- Source-level dependencies: `#include "analyzer/common.h"`, `#include "gcc-plugin.h"`, `#include "tree.h"`, `#include "function.h"`, `#include "basic-block.h"`, `#include "gimple.h"`, `#include "gimple-iterator.h"`, `#include "diagnostic-core.h"`.
- Key harness options: `-g`.

## Integration Points
- Integration point: GCC plugin loading plus the analyzer event channel or pass manager, depending on the file.

## Risks
- These plugins depend on GCC internal APIs and analyzer internals, so refactors in region models, event channels, or pass names can invalidate the test quickly.

## Test/Build Signals
- Harness mode: `compile`.
