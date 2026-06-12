# Research: sources/gcc/gcc/config/mn10300/mn10300-modes.def

## Purpose

`mn10300-modes.def` declares the extra condition-code machine modes used by the MN10300 backend. These modes let the backend distinguish which subsets of flags are valid after different comparisons, which in turn controls branch pattern selection and correctness checks.

## Important APIs and Data Structures

The file defines three target-specific CC modes:

- `CC_MODE (CCZN);`
- `CC_MODE (CCZNC);`
- `CC_MODE (CC_FLOAT);`

These are not runtime functions; they are inputs to GCC's mode-generation machinery. The generated enumerators and helpers appear later as values such as `E_CCZNmode`, `E_CCZNCmode`, and `E_CC_FLOATmode`, which `mn10300.cc` uses in:

- `cc_flags_for_mode`
- `mn10300_select_cc_mode`
- `mn10300_match_ccmode`
- branch operand printing and compare splitting

## Control Flow

The control flow is build-time first, runtime second:

1. GCC's mode generator reads this `.def` file and produces mode definitions and enums.
2. At compiler runtime, compare/branch lowering in `mn10300.cc` chooses one of these modes according to the flags a comparison actually defines.
3. Later pattern matching and operand printing rely on the selected mode to know whether branches may consult Z, N, C, V, or floating-condition state.

## Dependencies

- Build-time dependency on GCC's mode-generation scripts and headers.
- Runtime dependency on `mn10300.cc`, which interprets the generated mode enums and attaches semantics to them.
- Indirect dependency on `mn10300.md`, whose patterns must agree with the available CC modes.

## Integration Points

- Feeds the generated machine-mode infrastructure used throughout the MN10300 backend.
- Supports CC-sensitive branch output in `mn10300_print_operand`.
- Supports reload/postreload helpers like `mn10300_match_ccmode`, which validate that split patterns preserve the expected flags.

## Risks

- This file is tiny but high leverage: changing or removing a CC mode requires synchronized updates to compare selection, branch patterns, and operand printers.
- The meaning of each mode is conventional rather than self-describing; if `mn10300.cc` and generated modes drift apart, wrong-code is possible rather than a clean build failure.

## Test/Build Signals

- Build generation is the first signal: if mode-generation or enum names drift, the backend will fail to compile.
- Branch and compare tests are the best runtime signals, especially cases that distinguish signed, unsigned, and floating comparisons.
- Postreload branch splitting tests are relevant because `mn10300_match_ccmode` checks compatibility between actual and expected CC modes.
