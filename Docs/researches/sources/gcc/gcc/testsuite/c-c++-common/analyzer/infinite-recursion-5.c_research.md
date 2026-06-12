# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/infinite-recursion-5.c

## Purpose
Adapted from gcc.dg/Winfinite-recursion.c. In practice this file acts as a focused GCC analyzer regression that locks in the expected diagnostic behavior for this reduced example.

## Important APIs/data structures
- Defined functions: `nowarn_pfi_v`, `warn_fi_v`, `suppress_warn_fi_v`, `nowarn_fi_v`, `warn_if_i`, `nowarn_if_i`, `nowarn_switch`, `warn_switch`, ...
- Named structs/types in play: `struct __jmp_buf_tag`, `struct __sigjmp_buf_tag`
- Externally modeled APIs/calls: `pfi_v`, `fnoreturn`, `abort`, `exit`, `__builtin_longjmp`, `siglongjmp`

## Control flow
- `nowarn_pfi_v` (lines 17-20): primarily exercises call modeling for `pfi_v`.
- `warn_fi_v` (lines 23-26): recurses directly; expects diagnostics including `-Wanalyzer-infinite-recursion`.
- `suppress_warn_fi_v` (lines 33-36): recurses directly.
- `nowarn_fi_v` (lines 41-46): recurses directly; has conditional branches that split analyzer state.
- `warn_if_i` (lines 51-59): recurses directly; has conditional branches that split analyzer state.
- `nowarn_if_i` (lines 62-70): recurses directly; has conditional branches that split analyzer state.
- `nowarn_switch` (lines 74-84): recurses directly.
- `warn_switch` (lines 89-99): recurses directly.
- `nowarn_call_noret` (lines 105-108): primarily exercises call modeling for `fnoreturn`.
- `warn_call_noret_r` (lines 110-114): recurses directly; expects diagnostics including `-Wanalyzer-infinite-recursion`.
- `warn_noret_call_abort_r` (lines 119-129): recurses directly; has conditional branches that split analyzer state.
- `nowarn_noret_call_abort_r` (lines 131-137): recurses directly; has conditional branches that split analyzer state.
- Additional defined functions not expanded here: 7. The remaining routines continue the same analyzer scenario or generated support pattern.

## Dependencies
- There are no unusual build-time dependencies beyond normal GCC testsuite compilation for this C source

## Integration points
- Runs as a DejaGnu/GCC testsuite case under `c-c++-common/analyzer`, so success is defined by matching the inline `dg-*` expectations rather than by runtime behavior
- Preserves provenance from an upstream real-world code fragment, which makes it an integration guard for analyzer behavior on imported patterns

## Risks
- diagnostic text and path construction are part of the contract, so changes in warning wording, event numbering, or feasibility pruning can break the test even when the underlying analysis is still close.
- target and runtime availability gates matter here, so portability issues can hide or expose failures depending on the host configuration.
- small changes in feasibility reasoning can easily flip these tests between true positives and suppressed warnings.

## Test/build signals
- Harness directives: `{ dg-require-effective-target nonlocal_goto }`
- Expected warnings: `-Wanalyzer-infinite-recursion`
