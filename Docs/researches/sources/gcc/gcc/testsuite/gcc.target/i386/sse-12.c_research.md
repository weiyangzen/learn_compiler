# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sse-12.c

## Purpose
This compile-only header-compatibility test verifies that the x86 intrinsic header stack is usable in strict C89 with `-pedantic-errors` under a very broad feature set.

## Important APIs/Data Structures
There is no executable logic beyond `int dummy;`. The important artifact is inclusion of `<x86intrin.h>` under a large collection of `-m...` options spanning legacy SSE through newer extensions such as GFNI, SM3, SHA512, SM4, AVX10.2, and AMX variants.

## Control Flow
Compilation simply parses the header set and the trivial global declaration. The value of the test is that no forbidden non-C89 constructs or incompatible declarations leak through the intrinsic headers.

## Dependencies
It depends on the x86 intrinsic header hierarchy and GCC's preprocessor/parser behavior under strict C89 plus the enumerated feature options.

## Integration Points
This is a compatibility umbrella test ensuring header declarations remain standards-clean when only parsing, not instantiating, intrinsics.

## Risks
The option list evolves with new architectures, so the test can become a maintenance hotspot. It says nothing about code generation, only that the headers compile.

## Test/Build Signals
Success is compile-only completion with `-std=c89 -pedantic-errors` and the full option set.
