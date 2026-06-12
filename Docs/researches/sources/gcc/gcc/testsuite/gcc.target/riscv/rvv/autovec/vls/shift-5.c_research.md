# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/shift-5.c

## Purpose
This is the unsigned counterpart to `shift-4.c`: it checks fixed immediate right shifts by `7` for unsigned vectors and validates RVV `vsrl.vi` lowering behavior.

## Important APIs/Data Structures
- `DEF_OP_VI_7(shift, n, type, >>)` is instantiated 46 times over unsigned 8-, 16-, 32-, and 64-bit widths.
- The immediate value is fixed in the macro family itself, so the test is about instruction selection rather than variable shift semantics.
- Final directives demand `vsrl.vi` 42 times and forbid `csrr`.

## Control Flow
There is no handwritten control flow. The generated cases are presumed to be straight-line per-lane logical shifts, and only their compiled assembly is tested.

## Dependencies
The file depends on `def.h`, RVV-enabled compilation, scheduler suppression, and the same optimization settings used across the VLS shift suite.

## Integration Points
It exercises GCC's path from constant unsigned shift expressions to RVV immediate logical shifts. The exact count documents current backend behavior across the full width matrix rather than a simple one-to-one expectation.

## Risks
Immediate-form availability can change with backend improvements or legalization tweaks, so this scan is fragile. The missing four immediate matches are not explainable from the listed file alone because the helper macro expansion is external.

## Test/Build Signals
The file passes when the assembler contains exactly 42 `vsrl.vi` instructions with immediate `7` and no `csrr`.
