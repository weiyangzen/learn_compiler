# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/tuple-12.c

## Purpose
Verifies tuple load/store lowering for RVV tuple typedefs such as vint32mf2x2_t, vuint32mf2x2_t, vint32mf2x3_t, vuint32mf2x3_t. The file focuses on scalarized tuple element load/store expansion and the address arithmetic needed for that tuple shape and LMUL.

## Important APIs/Data Structures
- Tuple/vector typedefs: vint32mf2x2_t, vuint32mf2x2_t, vint32mf2x3_t, vuint32mf2x3_t, vint32mf2x4_t, vuint32mf2x4_t, vint32mf2x5_t, vuint32mf2x5_t, vint32mf2x6_t, vuint32mf2x6_t, and 4 more.

## Control Flow
The file is a flat collection of helper functions (14 total) with no branches or loops. Each helper performs one tuple load through a pointer cast, one tuple store through a pointer cast, and then relies on optimization plus DejaGnu assembly scans to confirm the chosen load/store scheme for the tuple type family.

## Dependencies
- Headers: riscv_vector.h
- DejaGnu mode: compile }
- Primary compile options: -O3 -march=rv32gcv -mabi=ilp32d

## Integration Points
- Touches GCC handling of RVV tuple typedefs, tuple register groups, and tuple memory layout decisions.
- Integrates with the GCC testsuite DejaGnu harness through `check-function-bodies` or `scan-assembler*` directives, so success depends on stable code generation rather than runtime output.
- Observes the RVV configuration path (`vsetvli`/`vsetivli` or `vsetvl` builtins), which is where extension restrictions and AVL choices surface.

## Risks
- Tuple layout or LMUL grouping regressions could silently change whether the backend uses scalarized loads/stores or whole-register transfers.

## Test/Build Signals
Compile mode: compile }. Target/options: -O3 -march=rv32gcv -mabi=ilp32d. Assembler/body signals: scan-assembler-times {vsetvli\s+[a-x0-9]+,\s*zero,\s*e32,\s*mf2,\s*t[au],\s*m[au]; scan-assembler {srai; scan-assembler-not {slli; scan-assembler-times {vle32\.v\tv[0-9]+,0\([a-x0-9]+\); scan-assembler-times {vse32\.v\tv[0-9]+,0\([a-x0-9]+\).
