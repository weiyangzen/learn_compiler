# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/diagnostic_plugin_test_inlining.cc

## Purpose
- Implements a simple warning-emission pass whose only purpose is to let the testsuite observe GCC inline-context narration.
- It emits warnings at helper calls after inlining decisions have been recorded.

## Important APIs/Data Structures
- Important pieces are `pass_test_inlining`, `check_for_named_call`, and `warning_at` over string-literal payloads.
- The plugin also clamps `global_dc->get_source_printing_options().max_width` to keep output stable.

## Control Flow
- `plugin_init` registers a GIMPLE pass after `*warn_function_noreturn`.
- `execute` walks GIMPLE and `test_inlining` emits a warning whenever it finds a valid `__emit_warning` call.

## Dependencies
- Depends on GIMPLE iteration, tree helpers for `ADDR_EXPR` and `STRING_CST`, and the diagnostics API.
- Assumes `gimple_location(call)` retains inline ancestry rich enough for GCC to narrate.

## Integration Points
- Direct producer for `diagnostic-test-inlining-1.c` through `diagnostic-test-inlining-4.c`.
- The plugin itself does not reason about inlining; it only chooses a location that GCC will annotate.

## Risks
- Changes in optimization or debug-location policy can break the harnesses without changing this file.
- Malformed helper calls become plugin-side errors rather than inlining tests.

## Test/Build Signals
- Contains `/* { dg-options "-O" } */` and standard version checking.
- Success is visible as warning text accompanied by the inline chain expected by the harnesses.
