# Research: sources/gcc/gcc/m2/gm2-gcc/m2configure.def

## Purpose
`m2configure.def` declares a narrow Modula-2 interface for configuration-dependent values exported from the GCC bridge layer.

## Important APIs/Data Structures
- Constant: `UseUnderscoreForC = FALSE`.
- Functions: `FullPathCPP()` and `TargetIEEEQuadDefault()`.
- Uses `SYSTEM.ADDRESS` for the returned path pointer.

## Control Flow
The interface itself is declarative. It implies two lookup operations:
1. Query the full path to the front-end CPP program when preprocessing is enabled.
2. Query whether the target defaults `LONGREAL` to IBM 128, `__float128`, or has no exposed macro.

## Dependencies
- Depends on a `FOR "C"` implementation in `m2configure.cc`.
- Semantically tied to build configuration macros and option state.

## Integration Points
- Serves modules that need toolchain path decisions or floating-point-target policy.
- The constant `UseUnderscoreForC` gives Modula-2 code a fixed naming-policy fact from the bridge layer.

## Risks
- `ADDRESS` return type means the caller must know string lifetime and nullability rules.
- Configuration values can be target-specific, so assumptions made by consumers need cross-target coverage.

## Test/Build Signals
- Build-time compatibility with `m2configure.cc` and `m2configure.h` is required.
- Runtime tests should focus on path resolution and target floating-point defaults.
