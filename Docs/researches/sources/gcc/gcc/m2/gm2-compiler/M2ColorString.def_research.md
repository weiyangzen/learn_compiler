# Research: sources/gcc/gcc/m2/gm2-compiler/M2ColorString.def

## Purpose
This module centralizes construction of GCC-style colored diagnostic strings for gm2.

## Important APIs/Data Structures
The API exposes one state toggle, `SetEnableColor`, and a family of pure-looking string transformers: `quoteOpen`, `quoteClose`, `endColor`, `quoteColor`, `errorColor`, `warningColor`, `noteColor`, `locusColor`, `insertColor`, `deleteColor`, `filenameColor`, `typeColor`, `range1Color`, and `range2Color`. All operate on `DynamicStrings.String`.

## Control Flow
Callers first decide whether color is globally enabled, then pass strings through the relevant formatter functions while constructing a diagnostic message. `quoteOpen`, `quoteClose`, and `endColor` suggest callers can build partially colored messages step by step rather than only through whole-message wrappers.

## Dependencies
The only explicit dependency is `DynamicStrings.String`.

## Integration Points
This module feeds diagnostic-building code, especially `M2Error` and emission paths that want consistent color categories matching GCC conventions, including fix-it insert/delete styling.

## Risks
Color enablement is global state, so concurrent or nested formatting assumptions could be fragile. There is also a maintenance risk that diagnostic producers bypass this module and drift from the chosen color scheme.

## Test/Build Signals
Validation signals include deterministic color wrapping when enabled, pass-through behavior when disabled, and consistent output category styling across errors, notes, warnings, filenames, and types. Interface-level build failures are straightforward because the surface is compact.
