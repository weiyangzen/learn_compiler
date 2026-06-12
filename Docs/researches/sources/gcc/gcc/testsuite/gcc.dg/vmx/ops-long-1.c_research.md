# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/ops-long-1.c

## Purpose
- Positive overload test for VMX/VSX builtins that are expected to accept bases typed as `long *`, `unsigned long *`, `long long *`, or `unsigned long long *` in released `<altivec.h>` interfaces.
- The file documents the supported part of the long-pointer surface rather than computing useful values.

## Important APIs and Data Structures
- Global extern pointers model scalar bases and vector destinations for 32-bit and 64-bit vector loads plus prefetch/touch operations.
- Important APIs include `vec_ld`, `vec_lde`, `vec_ldl`, `vec_lvewx`, `vec_lvx`, `vec_lvxl`, `vec_lvsl`, `vec_lvsr`, `vec_dst`, `vec_dstst`, `vec_dststt`, and `vec_dstt`.

## Control Flow
- Functions `f13`, `f22`, and `f25` perform load and address-generation builtins with long-typed bases, while `f33` through `f36` issue prefetch-style control operations over long or unsigned-long pointers.
- The control flow is entirely straight-line; each function just enumerates legal builtin forms that should compile.

## Dependencies
- Includes `<altivec.h>` for VMX or VSX vector types and builtin interfaces.
- Uses `<stdlib.h>` for `abort()` or other runtime support.

## Integration Points
- This source integrates with builtin overload resolution in `<altivec.h>` and with VSX enablement for the long-long load cases.
- It is paired with `ops-long-2.c`, which enumerates the neighboring store forms that should remain rejected.

## Risks
- Because there is no runtime execution or result checking, the file only proves which signatures the headers and compiler accept.
- Some builtins are deprecated enough that the file suppresses warnings explicitly, reflecting its role as a compatibility contract.

## Test and Build Signals
- This source is structured as a compile-side regression: there is no in-file runtime oracle, so acceptance or expected diagnostics are the main signal.
- Directives require VMX hardware support, compile with `-mvsx`, and disable deprecated warnings so signature acceptance is the signal.
- GCC testsuite directives mark this translation unit as a compile-only regression.
- The test requires a VMX hardware target according to the effective-target directive.
