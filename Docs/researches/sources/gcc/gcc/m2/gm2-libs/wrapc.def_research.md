# Research: sources/gcc/gcc/m2/gm2-libs/wrapc.def

## Purpose
Declares miscellaneous C wrappers that are either awkward to express directly in Modula-2 or correspond to C macros/builtins rather than regular functions.

## Important APIs/Data Structures
The exported procedures cover time formatting (`strtime`), file metadata (`filesize`, `fileinode`, `filemtime`), random/user lookup helpers, floating-point predicates (`signbit*`, `isfinite*`, `isnan*`), and constant-return wrappers for `SEEK_*` and `O_*` values. No records are defined; most data exchange is through `ADDRESS`, integers, and `BITSET`.

## Control Flow
This file contains only declarations. Each procedure is expected to be a thin wrapper around libc, filesystem metadata calls, user database lookups, or compiler builtins/macros.

## Dependencies
Depends on `SYSTEM.ADDRESS` and on implementation code that converts C macros or host-specific structures into callable functions and simple out parameters.

## Integration Points
Fills the gaps left by `libc.def` by wrapping functionality that is hard to bind portably from Modula-2 source alone. The math predicate wrappers also complement modules like `Gcbuiltin.c`, which provide fallback callable math operations.

## Risks
Several exported values are host-specific constants masquerading as functions, so callers must not assume cross-platform numeric stability. User/account lookups and file metadata layouts also vary by OS. The wrapper strategy is necessary but increases the chance of stale assumptions when libc or compiler builtins change.

## Test/Build Signals
Build signals are successful compilation of the backing wrapper implementation and correct resolution of the exported symbols. Runtime checks should verify file metadata extraction, username lookup, predicate correctness on NaN/infinity inputs, and constant-return helpers matching the host C headers.
