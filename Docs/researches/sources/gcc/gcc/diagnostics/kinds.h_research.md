# Research: sources/gcc/gcc/diagnostics/kinds.h

## Purpose
`kinds.h` declares the strongly typed `diagnostics::kind` enum and the helper accessors that map kinds to user-facing text, debug strings, and colors.

## Important APIs/Data Structures
- `enum class diagnostics::kind` is generated from `kinds.def` and then extended with sentinel values `last_diagnostic_kind`, `pop`, and `any`.
- `get_text_for_kind` returns the localized severity prefix used in messages.
- `get_debug_string_for_kind` returns a debug-oriented string name.
- `get_color_for_kind` returns the color category used by colorized sinks.

## Control Flow
The header itself has no runtime logic. Inclusion of `kinds.def` under a macro definition builds the enum members, after which consumers use the declared helper functions for formatting and classification.

## Dependencies
It depends directly on `diagnostics/kinds.def` and on the corresponding implementation file elsewhere in GCC that provides the lookup functions.

## Integration Points
`diagnostics::kind` is one of the core discriminators used across the whole diagnostics pipeline: sink styling, option overrides, pragma push/pop state, metadata display decisions, and path-output severity labels all depend on it. The additional `pop` and `any` values are integration points for `option-classifier` rather than sink output.

## Risks
- The enum mixes user-facing severities with internal sentinels, so code must distinguish real diagnostic kinds from classification-only states.
- Callers that assume every enum value has a printable severity can mis-handle `pop`, `any`, or `unspecified`.

## Test/Build Signals
The header is validated indirectly by all sink and classifier tests. Any mismatch between enum values and the backing lookup implementations would show up as compile or link errors, or as incorrect severity text/color in output tests.
