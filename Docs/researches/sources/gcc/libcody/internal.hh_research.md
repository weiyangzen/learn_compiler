# Research: sources/gcc/libcody/internal.hh

## Purpose
`sources/gcc/libcody/internal.hh` is libcody’s internal support header for fatal handling and assertion infrastructure. It defines the `Location` type, conditionally wires compiler/source-location builtins, and exposes `HCF`, `AssertFailed`, `Unreachable`, and the `Assert` macro family.

## Important APIs/Data Structures
- `Cody::Location` stores `file` and `line` and can be constructed from compiler builtins, `std::source_location`, or explicit arguments depending on feature availability.
- Feature-detection macros `CODY_LOC_BUILTIN` and `CODY_LOC_SOURCE` determine how source locations are captured.
- `Cody::HCF`, `AssertFailed`, and `Unreachable` are the core failure APIs shared across libcody implementation files.
- `Assert(EXPR, ...)` is the major macro interface; it is variadic to tolerate expressions containing commas and uses `__builtin_expect` for the fast path.
- Helper macros `HAVE_VA_OPT`, `HAVE_VA_OPT_`, and `HAVE_ARG_3` detect `__VA_OPT__` support to select the correct macro expansion strategy.

## Control Flow
- The header first normalizes feature-probe builtins by defining `__has_builtin` and `__has_include` fallbacks when the compiler lacks them.
- It then chooses one of three location strategies: compiler builtins, `<source_location>`, or manual `__FILE__/__LINE__` fallback macros.
- When checking is enabled, `Assert` evaluates the expression and calls `AssertFailed()` on the rare failure path; `Unreachable()` becomes an explicit fatal API.
- When checking is disabled, `Assert` preserves type checking via `sizeof(bool(...))` in unevaluated context, and `Unreachable()` collapses to `__builtin_unreachable()`.
- The preprocessor also injects fallback wrapper macros for `HCF`, `AssertFailed`, and `Unreachable` when builtins/source_location are unavailable.

## Dependencies
- Includes public header `cody.hh`, making this header an internal extension layered on top of the main API.
- Optionally depends on `<source_location>` and `std::source_location` support in the standard library.
- Uses compiler builtins such as `__builtin_FILE`, `__builtin_LINE`, `__builtin_expect`, and `__builtin_unreachable`.
- Compile-time behavior depends heavily on `NMS_CHECKING`, which is configured by the build system.

## Integration Points
- Shared by libcody implementation files that need assertions or hard-fail behavior, including `fatal.cc`, networking helpers, resolver logic, and server processing.
- Bridges compiler capabilities into a uniform internal API so the rest of libcody can request source locations without caring about platform/compiler details.
- Connects directly to configure-time policy by making `NMS_CHECKING` a compile-time switch for runtime validation.

## Risks
- The header mixes compiler feature probing, variadic macro tricks, and conditional APIs; portability regressions are easy if any of those assumptions shift.
- `__builtin_unreachable()` in non-checking builds can make undefined behavior harder to diagnose if code reaches supposedly impossible paths.
- The fallback `Assert` form relies on GNU `, ##__VA_ARGS__` if `__VA_OPT__` is unavailable, which may not be equally portable to all preprocessors.
- Because the assertion macros preserve type checking but not runtime evaluation in release mode, code must not rely on side effects inside `Assert(...)`.

## Test/Build Signals
- Successful compilation across different compiler/library combinations is the main signal, especially where `<source_location>` and builtin support vary.
- Checking builds should exercise `AssertFailed` and `Unreachable` paths with source locations; release builds should compile those call sites away cleanly.
- Warnings or preprocessing failures around variadic macros, builtins, or `std::source_location` are immediate indicators of portability problems.
- Any file including this header indirectly validates that `NMS_CHECKING` and the public `cody.hh` contract are consistent.
