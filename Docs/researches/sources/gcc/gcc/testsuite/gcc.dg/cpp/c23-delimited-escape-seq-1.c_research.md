# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/c23-delimited-escape-seq-1.c

## Purpose
This test exercises GCC support for delimited escape sequences such as `\u{...}`, `\x{...}`, and `\o{...}` while compiling in `-std=c23 -pedantic`. Its goal is twofold: confirm the compiler still interprets the escapes consistently across literal forms and constant expressions, and confirm pedantic mode emits warnings saying the feature is not valid in the selected standard mode.

## Important APIs/Data Structures
The file uses DejaGnu directives, `#include <wchar.h>`, target gating via `dg-require-effective-target wchar`, and typedefs for `char16_t` and `char32_t` using `__CHAR16_TYPE__` and `__CHAR32_TYPE__`. Data is organized as constant pointers `a` through `l` for UTF-32, UTF-16, `wchar_t`, and ordinary narrow strings. Runtime failure uses `__builtin_abort()`, while compile-time equivalence is checked in a large `#if` expression with `#error Bad`.

## Control Flow
Control flow has three layers. First, global initializers create strings containing delimited escapes and expect warnings on each initializer. Second, a compile-time `#if` compares delimited escapes against traditional escape spellings and aborts translation with `#error` if semantic values differ. Third, `main()` performs runtime element-by-element checks on each string and calls `__builtin_abort()` on mismatch. The runtime path is not about I/O or algorithmic behavior; it is a semantic consistency oracle for literal decoding.

## Dependencies
Direct dependencies are `wchar.h`, GCC builtin typedef macros, `__builtin_abort`, DejaGnu, and a target with `wchar` support. The test does not include helper source files.

## Integration Points
This file integrates the preprocessor, character and string literal parser, constant-expression evaluator, and code generation for initialized arrays. It also ties GCC diagnostics to pedantic mode while proving the implementation still assigns concrete code-point values to the extension syntax.

## Risks
The test is dense and depends heavily on exact diagnostic wording. It also assumes consistent literal widths and escape normalization across targets with a valid `wchar` implementation. Any change in how GCC categorizes the feature by language version would affect many annotations at once.

## Test/Build Signals
Passing behavior requires successful compilation and linking, all annotated `dg-warning` matches, the `#if` condition staying false, and `main()` returning normally without `__builtin_abort()`. The active mode is `-std=c23 -pedantic -Wno-c++-compat`.
