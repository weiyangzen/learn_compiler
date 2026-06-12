# Research: sources/gcc/gcc/common/config/h8300/h8300-common.cc

## Purpose
This file provides H8/300 common target defaults for optimization and exception handling.

## Important APIs/Data Structures
The substantive object is `h8300_option_optimization_table`, which disables block reordering globally and enables redundant extension elimination at `-O2+`. The file also forces SJLJ exception unwinding.

## Control Flow
There is no executable option hook. The optimization table captures the policy that block reordering is not beneficial on these targets, and the unwind macro selects the shared SJLJ helper.

## Dependencies
It depends on the common hook layer, H8/300 target defaults, and the shared `sjlj_except_unwind_info` helper.

## Integration Points
The defaults are consumed by the generic GCC option pipeline via `targetm_common`.

## Risks
The block-reordering policy is target-heuristic dependent; if the hardware assumptions change, the table may become stale. Exception-mode choice is likewise ABI-sensitive.

## Test/Build Signals
Signals are option-default tests showing disabled block reordering and correct exception-unwind policy for H8/300.
