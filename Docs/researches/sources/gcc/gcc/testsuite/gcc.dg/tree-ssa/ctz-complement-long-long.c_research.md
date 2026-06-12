# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/ctz-complement-long-long.c

## Purpose
This file is a GCC `tree-ssa` testsuite case that exercises count-trailing-zero recognition and canonicalization. Its small C kernel is structured so the optimizer has a narrow, easy-to-audit transformation opportunity in `foo`, `main`. The expected result is expressed through both runtime behavior and DejaGnu dump/assembler scans.

## Important APIs/Data Structures
- Functions under test: `foo`, `main`.
- Macros shaping the test surface: `PREC`.
- GCC builtins referenced directly: `__builtin_abort`, `__builtin_ctz`.
- Directive-driven data point: optimization flags and scan patterns are part of the effective API because they define which internal pass behavior is under test.

## Control Flow
- `foo`: iterates with explicit loops; returns a computed value.
- `main`: branches on conditional tests; calls `foo`, `__builtin_abort`; uses GCC builtins directly; returns a computed value.
- After the source is optimized, the DejaGnu harness inspects the requested dump or assembler stream to confirm whether the targeted SSA transform did or did not happen.

## Dependencies
- Harness mode: `run`.
- Compiler options under test: `-O2 -fno-tree-ch -fdump-tree-optimized`.
- Named GCC tree dump dependencies: `optimized`.
- Effective-target requirements: `ctzll`.
- The scenario depends on GCC recognizing builtin semantics precisely enough for folding, propagation, or expansion decisions.

## Integration Points
- The file integrates with the `gcc.dg/tree-ssa` DejaGnu suite as a `run` test case.
- It is coupled to internal pass visibility through the following dump stage(s): `optimized`.
- The test only participates when the target satisfies: `ctzll`.

## Risks
- Dump-pattern coupling is the main maintenance risk: harmless wording, pass-order, or canonical-form changes can break the test while generated code quality remains acceptable.
- The kernels are intentionally tiny, so earlier simplifications can sometimes hide which specific optimization pass actually caused a regression or fix.
- Math identities and builtin semantics can be target- and flag-sensitive, so small changes in folding rules may legitimately shift expectations.
- Attribute-driven assumptions are part of the scenario, so IPA, EH, and alias-analysis changes can affect outcomes indirectly.
- Runtime-mode failures can reflect either a semantic miscompile or a mismatch between execution behavior and the secondary scan expectations.

## Test/Build Signals
- Primary harness mode: `run`.
- Optimization/build flags of note: `-O2 -fno-tree-ch -fdump-tree-optimized`.
- Final assertions:
- `tree dump count check "__builtin_ctz|\\.CTZ" 1 "optimized"`
