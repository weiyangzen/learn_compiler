# Research: sources/gcc/libatomic/fnand_n.c
## Purpose
- Specializes the shared fetch-operation template for atomic NAND, which stores the bitwise negation of `old & operand`.

## Important APIs/Data Structures
- Defines `NAME nand` and `OP(X,Y) ~((X) & (Y))` before including `fop_n.c`.
- Inherits generated `fetch_nand` and `nand_fetch` entry points from the template.

## Control Flow
- Uses the generic template's normal path ordering: builtin if present, then exact-size CAS loop, then subword CAS, then protected fallback.
- The NAND semantics are encoded entirely in the `OP` macro.

## Dependencies
- Depends on `fop_n.c`, `libatomic_i.h`, and configure-time builtin capability macros.

## Integration Points
- Supplies the NAND portion of libatomic's sized fetch-op ABI, which is explicitly exercised by the testsuite.

## Risks
- NAND is less commonly used than add/and/or/xor, so it is more exposed to template regressions that only specialized tests would catch.
- Subword paths must ensure the negation is applied only within the target mask.

## Test/Build Signals
- Covered by `test_fetch_nand`, `test_nand_fetch`, and `test_nand` in `atomic-op-[1-5].c`.
