# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/fd-2.c

## Purpose
This file exercises file-descriptor state modeling, including acquisition, validity tests, and release or leak paths. The diagnostics are tied to resource-lifetime reasoning rather than general C semantics.

## Important APIs/data structures
- Defined functions: `test_1`, `test_2`, `test_3`, `test_4`, `test_5`
- Externally modeled APIs/calls: `open`, `close`, `creat`

## Control flow
- `test_1` (lines 17-24): acquires resources via `open`; releases resources via `close`; expects diagnostics including `double 'close' of file descriptor 'fd' \\\[CWE-1341\\\]`.
- `test_2` (lines 26-37): acquires resources via `open`; releases resources via `close`; has conditional branches that split analyzer state; expects diagnostics including `double 'close' of file descriptor 'fd' \\\[CWE-1341\\\]`.
- `test_3` (lines 39-50): releases resources via `close`; expects diagnostics including `double 'close' of file descriptor 'fd' \\\[CWE-1341\\\]`.
- `test_4` (lines 52-58): releases resources via `close`.
- `test_5` (lines 60-66): acquires resources via `creat`; releases resources via `close`; expects diagnostics including `double 'close' of file descriptor 'fd' \\\[CWE-1341\\\]`.

## Dependencies
- Forces `-fno-exceptions`, usually to avoid target-specific EH interactions in analyzer paths

## Integration points
- Runs as a DejaGnu/GCC testsuite case under `c-c++-common/analyzer`, so success is defined by matching the inline `dg-*` expectations rather than by runtime behavior
- Hooks directly into GCC analyzer resource/state-machine models for file descriptors or FILE streams

## Risks
- diagnostic text and path construction are part of the contract, so changes in warning wording, event numbering, or feasibility pruning can break the test even when the underlying analysis is still close.

## Test/build signals
- Harness directives: `{ dg-additional-options "-fno-exceptions" }`
- Expected warnings: `double 'close' of file descriptor 'fd' \\\[CWE-1341\\\]`
- Path/event notes: `\\(1\\) opened here`, `\\(2\\) first 'close' here`, `\\(3\\) second 'close' here; first 'close' was at \\(2\\)`, `\\(2\\) assuming 'fd' is a valid file descriptor \\(>= 0\\)`, `\\(3\\) following 'false' branch \\(when 'fd >= 0'\\)...`, `\\(4\\) ...to here`
