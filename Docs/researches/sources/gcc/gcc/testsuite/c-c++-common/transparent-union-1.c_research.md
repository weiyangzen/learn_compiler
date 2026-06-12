# Research: sources/gcc/gcc/testsuite/c-c++-common/transparent-union-1.c

## Purpose
- Small compile-only regression for transparent unions in common C/C++ tests. It confirms that an empty transparent union declaration is ignored with the expected warning instead of silently becoming a valid ABI surface.

## Important APIs/data structures
- `Functions`: no local function bodies; the file acts as a data/header fragment or a directive-only wrapper.
- `Low-level hooks`: attributes transparent_union.

## Control flow
- No standalone runtime control flow is defined here; the file primarily contributes declarations, tables, or compile-time directives.

## Dependencies
- `Direct dependencies`: compiler options `dg-options "-Wno-c++-compat" { target c }`.

## Integration points
- `DejaGnu integration`: the file relies on compile/run success, warnings, or target selection rather than a large explicit output oracle.

## Risks
- Compile-only expectations are sensitive to internal pass names, emitted helper symbols, and diagnostic wording; backend or optimizer refactors can invalidate the oracle without changing language semantics.

## Test/build signals
- `Mode`: `dg-do unspecified` with 7 source line(s) in this file.
- `Options`: dg-options "-Wno-c++-compat" { target c }.
- `Harness signals`: success is mostly determined by compiling or running cleanly with the configured options.
