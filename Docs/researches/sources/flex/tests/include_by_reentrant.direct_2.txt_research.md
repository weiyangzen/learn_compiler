# Research: sources/flex/tests/include_by_reentrant.direct_2.txt

## Purpose
This is the middle recursion step for the reentrant include test. It ensures that a child scanner can itself spawn another child scanner and then resume correctly.

## Important APIs / Data Structures
There are no callable APIs. The structure is a two-sentinel-line file with one include directive to `_3`.

## Control Flow
The scanner created for this file echoes the opening line, creates a deeper scanner for `_3`, then finishes by echoing the closing line before returning to the caller.

## Dependencies
It depends on `include_by_reentrant.direct.l` and `include_by_reentrant.direct_3.txt`.

## Integration Points
This file is the proof that scanner recursion is not limited to one level.

## Risks
The scenario is still strictly linear and does not explore failure unwinding.

## Test / Build Signals
Expected success is nested output from `_3` followed by correct continuation of this file and then return to the root scanner.
