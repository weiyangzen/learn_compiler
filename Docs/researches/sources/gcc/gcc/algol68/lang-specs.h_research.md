# Research: sources/gcc/gcc/algol68/lang-specs.h

## Purpose
This header contributes the Algol 68 entries to GCC's `default_compilers` driver table. It maps `.a68` source files to the internal `@algol68` language spec and defines the command template used to invoke the Algol 68 front end plus assembler stage.

## Important APIs/data structures
- Two table initializer entries:
  - `{".a68", "@algol68", 0, 1, 0}`
  - `{"@algol68", "a681 %i %(cc1_options) %{I*} %{L*} %D %{!fsyntax-only:%(invoke_as)}", 0, 1, 0}`
- These are not functions but data fragments consumed by GCC driver initialization.

## Control flow
- There is no imperative control flow in the file itself.
- At GCC driver startup, these entries become part of the language-selection table: `.a68` files select `@algol68`, which in turn expands to invocation of `a681` with cc1 options, include/library flags, dependency handling, and assembler invocation unless `-fsyntax-only` is active.

## Dependencies
- Depends on GCC's expectation that `lang-specs.h` contributes fragments to the `default_compilers` array in `gcc.cc`.
- Uses standard GCC spec-string syntax such as `%i`, `%(cc1_options)`, `%{I*}`, `%{L*}`, `%D`, and `%(invoke_as)`.

## Integration points
- This is the driver-level entry point that connects file extension recognition to the Algol 68 frontend executable.
- Works together with `a68spec.cc`: `lang-specs.h` chooses the frontend command, while `a68spec.cc` adjusts later driver/link behavior.

## Risks
- The spec string is compact and opaque; small syntax mistakes would break driver invocation in ways that are hard to diagnose from parser code alone.
- The command hardcodes `a681` as the frontend program name, so renaming or packaging changes must update this file.
- Since the file is a fragment rather than a standalone translation unit, context mistakes in surrounding GCC tables can surface here indirectly.

## Test/build signals
- The main build signal is successful integration into GCC's driver tables.
- Practical validation is simple but essential: compiling a `.a68` file should dispatch to the Algol 68 frontend, honor `-fsyntax-only`, and continue to assembly when expected.
- No local tests or diagnostics are present in the file itself.
