# Research: sources/gcc/gcc/testsuite/gcc.target/x86_64/abi/callabi/vaarg-5a.c

## Purpose
- Run-time cross-ABI variadic test that checks whether `va_list` setup, copying, and traversal remain correct across SysV and Microsoft ABI boundaries.

## Important APIs/Data Structures
- Key interfaces are the ABI attributes (`CALLABI_CROSS`, explicit `sysv_abi`, or implicit `mabi=ms`) and, for variadic cases, the corresponding builtin `va_list` helpers.
- Notable entry points in this file: `main`.

## Control Flow
- The variadic tests build or receive a `va_list`, traverse it using the ABI-appropriate builtins, and then compare the reconstructed values or resulting string against a known-good expectation before returning from `main`.

## Dependencies
- DejaGnu links this file with additional sources: `vaarg-5b.c`.
- Build/run behavior is governed by embedded DejaGnu directives: /* { dg-do run } */; /* { dg-options "-O2 -mabi=ms -std=gnu99 -fno-builtin" } */; /* { dg-additional-sources "vaarg-5b.c" } */.

## Integration Points
- This file integrates with DejaGnu as either a compile-only or run-time regression. In multi-file cases the `dg-additional-sources` directives define the link-time composition explicitly.

## Risks
- These tests rely on both caller and callee honoring opposite ABI expectations exactly. Optimizer changes, builtin lowering differences, or mismatched attributes across translation units can produce subtle failures.
- Variadic crossings are especially fragile because `va_list` layout is ABI-specific and easily broken by incorrect builtin selection or by passing lists across translation units compiled with different defaults.

## Test/Build Signals
- Embedded DejaGnu directives define the build signal: /* { dg-do run } */; /* { dg-options "-O2 -mabi=ms -std=gnu99 -fno-builtin" } */; /* { dg-additional-sources "vaarg-5b.c" } */.
