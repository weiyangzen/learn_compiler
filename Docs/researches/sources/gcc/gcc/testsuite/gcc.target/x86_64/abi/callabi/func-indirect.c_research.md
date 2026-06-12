# Research: sources/gcc/gcc/testsuite/gcc.target/x86_64/abi/callabi/func-indirect.c

## Purpose
- Run-time cross-ABI test for indirect calls through function pointers, verifying that callback typing and call lowering preserve argument values.

## Important APIs/Data Structures
- Key interfaces are the ABI attributes (`CALLABI_CROSS`, explicit `sysv_abi`, or implicit `mabi=ms`) and, for variadic cases, the corresponding builtin `va_list` helpers.
- Notable entry points in this file: `callback`, `main`, `if`.

## Control Flow
- One translation unit exposes or consumes a function pointer, another defines or calls the callback, and `main` confirms that indirect dispatch preserves all argument values across the ABI boundary.

## Dependencies
- Direct includes: `callabi.h`.
- Build/run behavior is governed by embedded DejaGnu directives: /* { dg-do run } */; /* { dg-options "-std=gnu99 -ffast-math" } */.

## Integration Points
- This file integrates with DejaGnu as either a compile-only or run-time regression. In multi-file cases the `dg-additional-sources` directives define the link-time composition explicitly.

## Risks
- These tests rely on both caller and callee honoring opposite ABI expectations exactly. Optimizer changes, builtin lowering differences, or mismatched attributes across translation units can produce subtle failures.

## Test/Build Signals
- Embedded DejaGnu directives define the build signal: /* { dg-do run } */; /* { dg-options "-std=gnu99 -ffast-math" } */.
