# Research: sources/gcc/gcc/testsuite/c-c++-common/torture/vector-subscript-2.c

## Purpose
- Check to make sure that we extract and insert the vector at the same location for vector subscripting (with constant indexes) and that vectors layout are the same as arrays.

## Important APIs/data structures
- `Functions`: myfunc2, modify, main.
- `Types/data`: `typedef`s: MYV4; tagged types: TV4.
- `Low-level hooks`: macros vector, builtins __builtin_abort, __builtin_memcpy, attributes vector_size(sizeof(int)*4), noinline.

## Control flow
- `main` drives the test and directly calls modify.
- `Internal flow`: `modify` -> myfunc2.

## Dependencies
- `Direct dependencies`: compiler options `dg-options "-fno-common" { target hppa*-*-hpux* }`.

## Integration points
- `DejaGnu integration`: the file relies on compile/run success, warnings, or target selection rather than a large explicit output oracle.
- Torture cases integrate with GCC's code generation pipeline by keeping the test logic small but ABI-sensitive, so they stress lowering rather than a large harness.

## Risks
- Runtime checks can be brittle when backend scheduling, library formatting, or target ABI details change; many of these tests intentionally lock onto small, exact behaviors.

## Test/build signals
- `Mode`: `dg-do run` with 70 source line(s) in this file.
- `Options`: dg-options "-fno-common" { target hppa*-*-hpux* }.
- `Harness signals`: success is mostly determined by compiling or running cleanly with the configured options.
