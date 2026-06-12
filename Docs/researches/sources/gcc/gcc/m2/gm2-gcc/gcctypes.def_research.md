# Research: sources/gcc/gcc/m2/gm2-gcc/gcctypes.def

## Purpose
`gcctypes.def` supplies placeholder Modula-2 definitions for key GCC types when bootstrap tooling cannot emit them automatically. It lets Modula-2 modules talk about GCC locations and trees without importing C headers directly.

## Important APIs/Data Structures
- Exported types: `location_t` and `tree`.
- Representations: `location_t = CARDINAL64`, `tree = ADDRESS`.
- The comment notes these are fallback declarations for `--gcc-config-system` bootstrap scenarios.

## Control Flow
No runtime behavior exists. This is a compile-time type bridge.

## Dependencies
- Depends on `SYSTEM.ADDRESS` and `CARDINAL64`.
- Consumers include lexer interfaces, builtins bridges, symbol conversion, and other GM2 modules that need GCC type names.

## Integration Points
- Forms the type contract between Modula-2 definition modules and GCC-oriented C/C++ code.
- Keeps the Modula-2 side independent from exact GCC header syntax while still matching ABI-sized placeholders.

## Risks
- These are representation placeholders, not rich types, so misuse is easy.
- If GCC changes the effective size or semantics of `location_t` or `tree`, this bridge must stay in sync.

## Test/Build Signals
- Build-time compatibility with bridge modules is the key signal.
- Runtime or semantic errors would likely appear as bad location tracking or invalid backend handles if the placeholder mapping drifted.
