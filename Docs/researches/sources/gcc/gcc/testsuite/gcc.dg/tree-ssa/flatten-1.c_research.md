# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/flatten-1.c

## Purpose
This file is a GCC `tree-ssa` testsuite case that exercises CFG flattening or flatten attribute effects. Its small C kernel is structured so the optimizer has a narrow, easy-to-audit transformation opportunity in `leaf0a`, `leaf0b`, `leaf1`, `leaf2`, `foobar`, `bar`, `gloobar`, `floobar`. The expected result is expressed through DejaGnu directives and dump/assembler scans instead of end-user observable output.

## Important APIs/Data Structures
- Functions under test: `leaf0a`, `leaf0b`, `leaf1`, `leaf2`, `foobar`, `bar`, `gloobar`, `floobar`, `leaf3`.
- Directive-driven data point: optimization flags and scan patterns are part of the effective API because they define which internal pass behavior is under test.

## Control Flow
- `leaf0a`: calls `bar`; returns a computed value.
- `leaf0b`: calls `foobar`; returns a computed value.
- `leaf1`: calls `bar`, `foobar`; returns a computed value.
- `leaf2`: calls `foobar`, `bar`; returns a computed value.
- `foobar`: returns a computed value.
- `bar`: calls `foobar`; returns a computed value.
- `gloobar`: returns a computed value.
- `floobar`: calls `gloobar`; returns a computed value.
- `leaf3`: calls `floobar`; returns a computed value.
- After the source is optimized, the DejaGnu harness inspects the requested dump or assembler stream to confirm whether the targeted SSA transform did or did not happen.

## Dependencies
- Harness mode: `compile`.
- Compiler options under test: `-O2`.

## Integration Points
- The file integrates with the `gcc.dg/tree-ssa` DejaGnu suite as a `compile` test case.
- It relies on the optimizer pipeline without pinning the result to a named tree-dump pass.

## Risks
- Dump-pattern coupling is the main maintenance risk: harmless wording, pass-order, or canonical-form changes can break the test while generated code quality remains acceptable.
- The kernels are intentionally tiny, so earlier simplifications can sometimes hide which specific optimization pass actually caused a regression or fix.
- Attribute-driven assumptions are part of the scenario, so IPA, EH, and alias-analysis changes can affect outcomes indirectly.

## Test/Build Signals
- Primary harness mode: `compile`.
- Optimization/build flags of note: `-O2`.
- Final assertions:
- `assembler absence check "bar\[: \t\n\]"`
