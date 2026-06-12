# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/sat/vec_sat_s_add_imm_type_check-1-i8.c

## Purpose
This compile-only case guards immediate saturating-add pattern recognition boundaries. It instantiates out-of-range or otherwise awkward immediate forms and verifies the optimizer does not incorrectly rewrite them into the target saturating-add idiom.

## Important APIs/data structures
The file exposes its test contract mostly through inline `dg-*` directives and local loops rather than a broad API surface.

## Control flow
There is no runtime path. Macro expansion creates candidate loops and the test relies on optimized dump inspection rather than function execution. Visible structure counts: 1 loop construct(s), 0 conditional construct(s), 0 `goto` use(s).

## Dependencies
Includes: vec_sat_arith.h. The saturating-arithmetic cases depend on shared helper headers in the same `sat/` directory for macro expansion, data fixtures, and runtime validation.

## Integration points
The file depends on `vec_sat_arith.h` macro families and the tree optimizer dump requested through `-fdump-tree-optimized`. The testsuite scans those dumps to confirm the absence of `.SAT_ADD` markers for invalid immediates.

## Risks
The regression risk is false-positive pattern matching: accepting a nonrepresentable immediate or wrong type would hide code-generation bugs behind an apparently convenient vector form.

## Test/build signals
3 inline dg directive(s) drive harness mode, target gating, and pattern checks. Visible size signals: 10 source lines, 1 loop construct(s), 0 conditional construct(s), 0 attribute marker(s).
