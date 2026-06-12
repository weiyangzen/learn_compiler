# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/vsetvl_zve32-1.c

## Purpose
Regression test for RVV code generation under `zve32f_zvl128b` in an otherwise ordinary C program, checking that vectorized structure copies still choose legal `vsetivli` configurations.

## Important APIs/Data Structures
- Data structures: `struct S0`, `struct S1`, packed `struct Z`, and `union U` used to drive ordinary scalar copies into RVV-enabled code generation paths.

## Control Flow
This is a complete C program rather than a thin intrinsic wrapper. It executes ordinary struct/union assignments through a control-flow diamond and then uses DejaGnu assembly scans to confirm legal RVV setup instructions were chosen under the restricted extension set.

## Dependencies
- Headers: None in source; the file relies on type declarations, raw vector assignments, or implicit code generation.
- DejaGnu mode: compile }
- Primary compile options: -march=rv32imafc_zve32f_zvl128b -mabi=ilp32 -O2

## Integration Points
- Integrates with the GCC testsuite DejaGnu harness through `check-function-bodies` or `scan-assembler*` directives, so success depends on stable code generation rather than runtime output.
- Observes the RVV configuration path (`vsetvli`/`vsetivli` or `vsetvl` builtins), which is where extension restrictions and AVL choices surface.

## Risks
- Restricted-extension mode selection is fragile; choosing an illegal or suboptimal LMUL/SEW pair can introduce silent miscompiles or assembler failures only on narrower targets.

## Test/Build Signals
Compile mode: compile }. Target/options: -march=rv32imafc_zve32f_zvl128b -mabi=ilp32 -O2. Assembler/body signals: scan-assembler {vsetivli\s+zero,\s*2,\s*e32,\s*m1,\s*t[au],\s*m[au]; scan-assembler {vsetivli\s+zero,\s*4,\s*e32,\s*m1,\s*t[au],\s*m[au].
