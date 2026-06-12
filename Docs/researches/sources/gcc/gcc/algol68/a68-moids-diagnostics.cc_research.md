# Research: sources/gcc/gcc/algol68/a68-moids-diagnostics.cc

## Purpose
This file generates user-facing diagnostics and warnings for mode/coercion analysis. It turns internal `MOID_T` and `SOID_T` mismatches into targeted error text rather than generic type-failure messages.

## Important APIs/Data Structures
`a68_mode_error_text` recursively builds descriptive text for coercion failures, especially for series and stowed modes.
`a68_cannot_coerce` formats and emits the actual compiler error using that text plus mode, attribute, and context formatting tokens.
`a68_warn_for_voiding` emits `-Wvoiding` warnings when a non-void value will be silently discarded.
`a68_semantic_pitfall` emits warnings for suspicious but valid constructs by recursively drilling toward the relevant unit.
The file uses pretty-print helpers such as `a68_moid_format_token`, `a68_attr_format_token`, `a68_sort_format_token`, and `a68_construct_format_token`.

## Control Flow
`a68_mode_error_text` is the core recursive routine. It detects special structural cases such as `SERIES_MODE`, stowed-to-flex, stowed-to-row, and stowed-to-proc/struct mismatches, then accumulates text in a static buffer.
`a68_cannot_coerce` chooses between context-only and context-plus-attribute messages depending on whether an attribute like `STOP` is involved.
Warning helpers are conditional filters: they inspect cast flags, source and target modes, or construct shapes before emitting any diagnostic.

## Dependencies
This file depends on the moid/coercion engine in `a68-moids-misc.cc`, pretty-printer support in `a68-pretty-print.h`, and the front end’s standard error/warning emitters.
It also depends on symbolic mode-to-string conversion through `a68_moid_to_string`.

## Integration Points
Whenever coercion insertion or mode balancing fails, callers in the semantic/moid subsystem use this file to report the issue.
Voiding analysis and pitfall warnings also feed user diagnostics from semantic passes upstream of lowering.

## Risks
`a68_mode_error_text` uses a static mutable buffer, so it is not reentrant and assumes diagnostics are produced in a simple synchronous flow.
Because the function truncates long explanations with “etcetera,” very large composite mismatches may still lose detail even though the diagnostics are better than a raw type dump.

## Test/Build Signals
The file’s main signal is diagnostic quality rather than runtime behavior.
Useful regression signals are exact or near-exact message checks for coercion failures, voiding warnings, and semantic-pitfall warnings on representative malformed or suspicious programs.

