# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/ldist-19.c

## Purpose
This file is a GCC `tree-ssa` testsuite case that exercises loop distribution and memory partitioning. Its small C kernel is structured so the optimizer has a narrow, easy-to-audit transformation opportunity in `foo`, `bar`, `foobar`, `foobar2`, `baz`, `main`. The expected result is expressed through DejaGnu directives and dump/assembler scans instead of end-user observable output.

## Important APIs/Data Structures
- Functions under test: `foo`, `bar`, `foobar`, `foobar2`, `baz`, `main`.
- Declared types or aggregate carriers: `Foo`, `Baz`.
- File-scope state used to anchor optimization effects: `x`, `y`.
- Directive-driven data point: optimization flags and scan patterns are part of the effective API because they define which internal pass behavior is under test.

## Control Flow
- `foo`: iterates with explicit loops; moves or mutates scalar/aggregate data to expose optimizer behavior.
- `bar`: iterates with explicit loops.
- `foobar`: iterates with explicit loops.
- `foobar2`: iterates with explicit loops.
- `baz`: iterates with explicit loops.
- `main`: calls `foo`, `bar`, `foobar`, `foobar2`, `baz`; returns a computed value.
- After the source is optimized, the DejaGnu harness inspects the requested dump or assembler stream to confirm whether the targeted SSA transform did or did not happen.

## Dependencies
- Harness mode: `compile`.
- Compiler options under test: `-O3 -fno-ipa-icf -fdump-tree-ldist-details`.
- Named GCC tree dump dependencies: `ldist-details`.

## Integration Points
- The file integrates with the `gcc.dg/tree-ssa` DejaGnu suite as a `compile` test case.
- It is coupled to internal pass visibility through the following dump stage(s): `ldist-details`.

## Risks
- Dump-pattern coupling is the main maintenance risk: harmless wording, pass-order, or canonical-form changes can break the test while generated code quality remains acceptable.
- The kernels are intentionally tiny, so earlier simplifications can sometimes hide which specific optimization pass actually caused a regression or fix.
- Volatile accesses or inline assembly narrow the legal optimization space and make the test more brittle across back ends.
- Attribute-driven assumptions are part of the scenario, so IPA, EH, and alias-analysis changes can affect outcomes indirectly.

## Test/Build Signals
- Primary harness mode: `compile`.
- Optimization/build flags of note: `-O3 -fno-ipa-icf -fdump-tree-ldist-details`.
- Final assertions:
- `tree dump count check "generated memset zero" 1 "ldist"`
- `tree dump count check "generated memset" 5 "ldist"`
