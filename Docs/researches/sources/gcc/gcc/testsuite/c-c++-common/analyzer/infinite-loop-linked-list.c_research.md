# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/infinite-loop-linked-list.c

## Purpose
Various correct and incorrect ways to walk a linked list, accumulating a value. In practice this file acts as a focused GCC analyzer regression that locks in the expected diagnostic behavior for this reduced example.

## Important APIs/data structures
- Defined functions: `correct_while_loop`, `while_loop_missing_next`, `while_loop_missing_next_with_work`, `while_loop_missing_add`, `correct_for_loop`, `for_loop_missing_condition`, `for_loop_missing_next`, `for_loop_missing_add`, ...
- Named structs/types in play: `struct node`
- Externally modeled APIs/calls: `maybe_useful_work`

## Control flow
- `correct_while_loop` (lines 16-25): contains loop-driven path exploration.
- `while_loop_missing_next` (lines 27-42): contains loop-driven path exploration; expects diagnostics including `10: infinite loop`.
- `while_loop_missing_next_with_work` (lines 44-55): contains loop-driven path exploration; uses `dg-bogus` checks to forbid false positives such as `infinite loop`.
- `while_loop_missing_add` (lines 59-65): contains loop-driven path exploration; expects diagnostics including `infinite loop`.
- `correct_for_loop` (lines 69-75): contains loop-driven path exploration.
- `for_loop_missing_condition` (lines 77-83): contains loop-driven path exploration; expects diagnostics including `infinite loop`.
- `for_loop_missing_next` (lines 85-91): contains loop-driven path exploration; expects diagnostics including `infinite loop`.
- `for_loop_missing_add` (lines 97-103): contains loop-driven path exploration; uses `dg-bogus` checks to forbid false positives such as `infinite loop`.
- `for_loop_noop_next` (lines 107-119): contains loop-driven path exploration; expects diagnostics including `31: infinite loop`.
- `for_loop_wrong_next` (lines 124-131): contains loop-driven path exploration; expects diagnostics including `infinite loop`.

## Dependencies
- Optimization level is part of the test contract and can affect inlining/path reconstruction

## Integration points
- Runs as a DejaGnu/GCC testsuite case under `c-c++-common/analyzer`, so success is defined by matching the inline `dg-*` expectations rather than by runtime behavior

## Risks
- diagnostic text and path construction are part of the contract, so changes in warning wording, event numbering, or feasibility pruning can break the test even when the underlying analysis is still close.
- the file is guarding against false positives, so over-eager state merging or nullness/resource heuristics are the main regression risk.
- there are known weak spots recorded with `xfail`, so future fixes may require expectation updates rather than source changes.
- small changes in feasibility reasoning can easily flip these tests between true positives and suppressed warnings.

## Test/build signals
- Harness directives: `{ dg-additional-options "-O0" }`
- Expected warnings: `10: infinite loop`, `infinite loop`, `31: infinite loop`
- Forbidden diagnostics: `infinite loop`
- Path/event notes: `10: \\(2\\) when 'n' is non-NULL: always following 'true' branch\.\.\.`, `\\(3\\) \.\.\.to here`, `\\(4\\) looping back\.\.\.`, `\\(5\\) \.\.\.to here`, `31: \\(2\\) when 'iter' is non-NULL: always following 'true' branch\.\.\.`
