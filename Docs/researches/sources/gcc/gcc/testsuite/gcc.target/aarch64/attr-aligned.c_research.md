# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/attr-aligned.c

## Purpose
This file validates function alignment attributes on AArch64, including the empty-argument form, explicit power-of-two requests, and the special case where alignment `0` is ignored with a warning. It also checks the compile-time reflection APIs that report alignment metadata.

## Important APIs/Data Structures
Important APIs are `_Static_assert`, `__attribute__((aligned))`, `__alignof__`, and `__builtin_has_attribute`. The functions `f`, `f_`, `f0`, `f1`, `f2`, `f4`, `f8`, `f16`, and `f32` are test subjects rather than algorithmic code. Locally visible functions: `ALIGN`; `ASSERT`. Key macros: `ASSERT`; `ALIGN`; `alignof`; `HAS_ALIGN`; `MINALIGN`; `MAXALIGN`. Notable builtin/intrinsic calls: `__builtin_has_attribute`.

## Control Flow
There is no runtime control flow. The `_Static_assert`s enforce expected alignment semantics during compilation, and the `dg-warning` on `ALIGN(0)` checks that the frontend diagnoses the invalid request while still compiling the file.

## Dependencies
The file is self-contained and depends only on compiler builtins and attribute handling. It intentionally disables pedantic noise from interfering with the alignment-specific checks.

## Integration Points
Integration is with GCC's attribute parser, target minimum function alignment rules, and built-in attribute introspection machinery.

## Risks
Attribute semantics and warning text are both part of the contract here, so even benign frontend refactoring can break the test. Target-specific minimum alignment assumptions are also baked into the assertions.

## Test/Build Signals
Execution mode: `{ dg-do compile }`. Target/options gates: `{ dg-options "-Wno-pedantic -ftrack-macro-expansion=0" } */`. Expected diagnostics: `ALIGN (0) void f0 (void) { } /* { dg-warning "requested alignment .0. is not a positive power of 2" } */`.
