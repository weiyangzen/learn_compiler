# Research: sources/gcc/gcc/system.h

## Purpose

`system.h` is GCC's central host-environment normalization header. It pulls in standard and GCC support headers, fills in missing libc or platform declarations, defines portability macros, installs GCC-wide assertion and diagnostic helpers, and poisons APIs or legacy target macros that GCC code should no longer use. The file establishes the baseline compile environment expected by much of the GCC codebase.

## Important APIs/data structures

- Unlocked stdio remapping macros such as `fopen`, `fdopen`, `fprintf`, `fread`, and `fwrite`, redirected to `_unlocked` variants when supported to reduce overhead in the single-threaded compiler.
- Portability and utility macros including `IN_RANGE`, `MIN`, `MAX`, `CEIL`, `ROUND_UP`, `ROUND_DOWN`, `LIKELY`, `UNLIKELY`, `TEST_BIT`, `SIZE_AMOUNT`, `PRsa`, and filesystem/process fallbacks like `S_ISREG`, `STDIN_FILENO`, and `PATH_SEPARATOR`.
- Assertion and failure interfaces: `fancy_abort`, `abort()`, `gcc_assert`, `gcc_checking_assert`, `gcc_unreachable`, `STATIC_ASSERT`, `WARN_UNUSED_RESULT`, and `ALWAYS_INLINE`.
- RAII helper `auto_mpz`, which wraps `mpz_t` initialization and cleanup when GCC is built with GMP available and `GENERATOR_FILE` is not defined.
- Sorting wrappers `qsort_chk`, `gcc_sort_r`, `gcc_qsort`, `gcc_stablesort`, and `gcc_stablesort_r`, plus a variadic `qsort` macro that redirects normal four-argument `qsort` calls into GCC's checked wrapper.
- Small inline string helpers `startswith` and `endswith`.

## Control flow

`system.h` has no runtime algorithm of its own; its control flow is preprocessor-driven. It first selects platform and language-specific includes, then conditionally installs missing declarations and constants based on configure-time probes like `HAVE_DECL_*` and `HAVE_*`. Later sections redefine failure and assertion behavior, then poison forbidden identifiers only when compiling GCC itself (`IN_GCC`) so configure tests are not broken. The file ends by exposing a few inline helpers after the environment has been fully normalized.

## Dependencies

- Direct system dependencies include common C/C++ runtime headers, POSIX headers, optional `dlfcn.h`, optional `malloc.h`, optional ISL headers, and optional Valgrind headers.
- GCC/local dependencies include `safe-ctype.h`, `filenames.h`, `libiberty.h`, and `hwint.h`.
- The file is tightly coupled to configure-generated feature macros such as `HAVE_DECL_*`, `HAVE_*`, `ENABLE_ASSERT_CHECKING`, `CHECKING_P`, `IN_GCC`, `IN_GCC_FRONTEND`, `GENERATOR_FILE`, and `GCC_VERSION`.

## Integration points

- Included near the start of many GCC translation units to standardize what later GCC headers and source files can assume about libc, compiler intrinsics, diagnostics, and forbidden APIs.
- Supports plugin- and polyhedral-related code paths through optional `dlfcn.h` and ISL includes.
- Enforces architectural cleanup by poisoning old target macros and outdated libc entry points, pushing code toward hook-based interfaces and GCC-managed allocation/diagnostic utilities.
- Provides common behavior for both host tools and compiler proper, while explicitly avoiding some dependencies in generator builds via `GENERATOR_FILE`.

## Risks

- Because it globally redefines libc functions and poisons identifiers, include order is critical; including incompatible system headers afterward can produce hard-to-debug build failures.
- Behavior varies heavily with configure probes and compile defines, so subtle host differences can change available declarations, macro expansions, or diagnostics.
- The unlocked stdio remapping assumes GCC remains effectively single-threaded at those call sites; misuse in threaded tooling would be unsafe.
- `abort` is replaced with `fancy_abort`, so external code or debugging assumptions that expect libc `abort` semantics may not hold.

## Test/build signals

- The file is build-critical: preprocessing or compile failures here usually fan out across many GCC objects immediately.
- Successful builds on diverse hosts signal that the configure probes and fallback declarations remain coherent.
- Assertion configurations (`ENABLE_ASSERT_CHECKING`, `CHECKING_P`) change code generation and warning behavior, so both checking and release builds are relevant signals.
- Generator builds, frontend builds, plugin-enabled builds, and ISL-enabled builds each exercise distinct conditional branches in this header.
