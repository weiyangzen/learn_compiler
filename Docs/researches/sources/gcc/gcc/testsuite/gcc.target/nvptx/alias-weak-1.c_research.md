# Research: sources/gcc/gcc/testsuite/gcc.target/nvptx/alias-weak-1.c

## Purpose
This NVPTX testsuite file targets symbol alias support. The active entry points are `__f`.

## Important APIs/Data Structures
Defined functions: `__f`. Attributes explicitly exercised include `weak`, `alias ("__f"`.

## Control Flow
`__f` follows a short straight-line path so the target-specific lowering stays easy to match with testsuite directives.

## Dependencies
Option-sensitive behavior is driven by `{ dg-add-options nvptx_alias_ptx }`.

## Integration Points
The file plugs directly into the NVPTX backend path for symbol alias support. Success is judged through diagnostic matching rather than through a complex user-facing API.

## Risks
Negative tests are sensitive to exact diagnostic wording and parser range checks.

## Test/Build Signals
Mode: { dg-do compile }. Options: { dg-add-options nvptx_alias_ptx }. Expected diagnostics: `{ dg-error {weak alias definitions not supported} {} { target *-*-* } .-1 }`.
