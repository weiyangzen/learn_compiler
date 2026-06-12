# Research: sources/gcc/gcc/cppbuiltin.h

## Purpose
`cppbuiltin.h` is the narrow public header for the language-independent builtin-macro support implemented in `cppbuiltin.cc`. It exposes only the version parser and the top-level builtin-macro registration routine.

## Important APIs/data structures
- `parse_basever(int *, int *, int *)`: extracts GCC major/minor/patch components from `BASEVER`.
- `define_language_independent_builtin_macros(cpp_reader *)`: populates a `cpp_reader` with GCC-wide predefined macros.
- There are no structs, enums, or classes in this header; it is intentionally a thin declaration surface.

## Control flow
The header has no executable control flow. Its role is to:
1. guard inclusion with `GCC_CPPBUILTIN_H`,
2. provide function declarations,
3. let multiple front ends call into the same shared macro-definition implementation.

## Dependencies
- Implicitly depends on the `cpp_reader` type being available to includers; the header does not include `cpplib.h` itself.
- Pairs directly with [sources/gcc/gcc/cppbuiltin.cc](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cppbuiltin.cc:1).

## Integration points
- Included by front-end or preprocessing setup code that wants shared GCC predefined macros.
- Serves as the contract boundary for the implementation in `cppbuiltin.cc`; changing prototypes here affects all preprocess-capable front ends.

## Risks
- Because `cpp_reader` is referenced without including its defining header, include ordering matters. Users must pull in the cpplib declaration environment before this header.
- The small API surface reduces risk, but it also means any signature change is immediately cross-cutting.

## Test/build signals
- Build signal: success depends mainly on declaration consistency with `cppbuiltin.cc` and correct include ordering in clients.
- Behavioral coverage comes indirectly from tests exercising `define_language_independent_builtin_macros` via front-end preprocessing paths.
