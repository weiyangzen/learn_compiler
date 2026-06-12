# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/diagnostic_group_plugin.cc

## Purpose
- Implements a middle-end plugin that stress-tests diagnostic grouping, custom text prefixes, custom span starters, and custom sink callbacks.
- It recognizes `__emit_warning` calls and fabricates one grouped warning with several notes plus one unrelated note after the group closes.

## Important APIs/Data Structures
- Important APIs are `auto_diagnostic_group`, `warning_at`, `inform`, `diagnostics::text_starter`, `diagnostics::start_span`, and the custom `diagnostics::text_sink` subclass `custom_test_sink`.
- `check_for_named_call` enforces the trigger signature and `test_groups` decodes the string-literal payload.

## Control Flow
- `plugin_init` installs custom printing callbacks on `global_dc`, swaps in `custom_test_sink`, and registers a GIMPLE pass after `*warn_function_noreturn`.
- The pass walks GIMPLE, finds `__emit_warning`, opens an `auto_diagnostic_group`, emits the grouped messages, then emits one unrelated note after the group scope ends.

## Dependencies
- Depends on GCC GIMPLE iteration APIs and diagnostics text-sink interfaces.
- Assumes the trigger argument lowers to `ADDR_EXPR` around `STRING_CST`.

## Integration Points
- Producer-side companion for grouping tests in the GCC testsuite, even though the matching harness file is not in this subset.
- Also serves as an example of mutating the global diagnostic context rather than just emitting messages.

## Risks
- Because it rewires `global_dc`, it is tightly coupled to GCC diagnostic internals.
- Helper-call renames silently disable the behavior.

## Test/Build Signals
- Contains `/* { dg-options "-O" } */` and performs `plugin_default_version_check`.
- Observable success is custom grouped output bracketed by the sink's `BEGIN GROUP` and `END GROUP` markers.
