# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/xvfcmp-d.c

## Purpose
This compile-only wrapper verifies LASX double-precision floating-point compare lowering for a large family of ordered, unordered, quiet, and signaling predicates.

## Important APIs/Data Structures
- Defines `F double`, `I long long`, and `VL 32`.
- Includes `../lsx/vfcmp-f.c`, which supplies the comparison function bodies. I did not inspect that included file because it is outside the user-provided list.
- Local comment blocks specify exact `check-function-bodies` regexes for each compare helper.

## Control Flow
- The actual comparison wrappers are inherited from the included file after macro substitution.
- `VL 32` selects LASX-width vectors and `F double` selects `.d` compare instructions.
- DejaGnu validates the assembly body for each compare predicate.

## Dependencies
- Shared included source `../lsx/vfcmp-f.c`.
- `-O2 -mlasx -fno-vect-cost-model`.

## Integration Points
- Reuses a generic compare testcase body across scalar type and vector width variants.
- Checks backend predicate mapping to LASX `xvfcmp.*.d` instructions.

## Risks
- The local file is mostly declarative; actual control flow resides in the included source.
- Regex-based body matching is strict and sensitive to backend codegen refactors.

## Test/Build Signals
- `check-function-bodies`.
- Expected mnemonics include `xvfcmp.ceq.d`, `xvfcmp.slt.d`, `xvfcmp.cule.d`, `xvfcmp.cun.d`, and related forms.
- Compile-only.
