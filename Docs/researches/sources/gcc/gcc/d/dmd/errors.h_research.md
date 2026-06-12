# Research: sources/gcc/gcc/d/dmd/errors.h

## Purpose
This header declares the front end's top-level diagnostic functions and compiler-attribute macros for formatting and noreturn behavior.

## Important APIs/data structures
- `enum class ErrorKind`: `warning`, `deprecation`, `error`, `tip`, `message`.
- `D_ATTRIBUTE_FORMAT(m, n)`: GCC/Clang printf-format annotation.
- Diagnostic entry points:
  - `warning`, `warningSupplemental`
  - `deprecation`, `deprecationSupplemental`
  - `error`, `errorSupplemental`
  - `message`
  - `tip`
- Fatal control flow:
  - `fatal()`
  - `halt()`
- `D_ATTRIBUTE_NORETURN` macro for compiler-specific noreturn annotation.

## Control flow
The header is declarative. Callers route diagnostics through these variadic functions, and fatal paths terminate control flow through `fatal` or `halt`.

## Dependencies
- `root/dsystem.h`
- Forward declaration of `Loc`
- Compiler-specific attribute support via preprocessor checks.

## Integration points
- Used broadly by semantic and support code to emit formatted diagnostics with location data.
- Format annotations help the C++ compiler validate diagnostic call sites.

## Risks
- Variadic diagnostic APIs are easy to misuse if format strings and arguments diverge; the attribute macros mitigate that only on supported compilers.
- `fatal`/`halt` are global escape hatches, so overuse makes recovery or continued semantic analysis impossible.

## Test/build signals
- The build signal is compiler acceptance of annotated variadic declarations.
- Runtime signals come from correct formatting, location reporting, and intended termination on fatal errors.
