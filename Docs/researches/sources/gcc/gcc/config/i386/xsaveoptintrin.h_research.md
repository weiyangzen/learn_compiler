# Research: sources/gcc/gcc/config/i386/xsaveoptintrin.h

## Purpose
This header exposes the optimized XSAVE (`XSAVEOPT`) intrinsic wrappers in GCC's x86 general-register intrinsic layer.

## Important APIs/Data Structures
- Exported functions are `_xsaveopt(void *, long long)` and `_xsaveopt64(void *, long long)` on x86-64.
- Inclusion is restricted to `<x86gprintrin.h>`.
- Feature control is handled with `target("xsaveopt")`.

## Control Flow
The pattern matches the rest of the intrinsic family: validate inclusion path, temporarily enable the instruction-set feature if needed, define thin wrappers around the builtins, add the 64-bit variant conditionally, and restore prior options.

## Dependencies
It depends on `__builtin_ia32_xsaveopt` and `__builtin_ia32_xsaveopt64`, as well as `__x86_64__` for the wider entry point.

## Integration Points
The header is pulled in by `x86gprintrin.h` and becomes part of the public XSAVE-family intrinsic surface. Backend builtin definitions and public wrapper signatures must stay identical.

## Risks
This file is simple, but the same public-header risks apply: wrong feature strings, missing builtin support, or incorrect 64-bit gating break source compatibility immediately.

## Test/Build Signals
The main signals are successful inclusion through the umbrella header and correct compilation of `_xsaveopt` calls in both generic and feature-enabled translation units. No local tests are embedded.
