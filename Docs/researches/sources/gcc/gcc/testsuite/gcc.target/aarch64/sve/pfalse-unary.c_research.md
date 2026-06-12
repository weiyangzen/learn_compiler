# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/pfalse-unary.c

## Purpose
- This file is a GCC `compile-only code-generation test` under `gcc.target/aarch64/sve`, spanning 33 source line(s). It primarily targets inactive-predicate (`svpfalse_b`) lowering and dead-lane semantics.
- Its main contract is compile-time or assembly-time: if the compiler stops producing the expected pattern, the testsuite should fail even before any program is run.

## Important APIs/Data Structures
- Headers: `../pfalse-unary_0.h`.

## Control Flow
- The file is small and direct, with no large helper framework inside the source itself.
- Key helper/intrinsic calls appearing in expressions include ALL_FLOAT_AND_SIGNED, B, ALL_INTEGER, HSD_INTEGER, SD_INTEGER, D_INTEGER, ALL_FLOAT, SD_DATA.

## Dependencies
- Pulls in local test fragments or support files: `../pfalse-unary_0.h`.

## Integration Points
- Integrates with DejaGnu through `dg-*` directives that decide whether the file is compiled, assembled, or executed and what postconditions are checked.
- Hooks directly into backend verification by matching final assembler or dump output, making it a regression guard for specific lowering patterns.

## Risks
- Exact assembler/body matching is brittle: harmless scheduling, register allocation, or mnemonic selection changes can break the test without a user-visible regression.

## Test/Build Signals
- DejaGnu mode: `compile`.
- Primary options: `-O2 -funwind-tables`.
- Target gates: `elf`.
- Post-build checks present: `/* { dg-final { scan-assembler-times {\t.cfi_startproc\n\tret\n} 80 } } */`; `/* { dg-final { scan-assembler-times {\t.cfi_startproc\n\tmovi?\t[vdz]([0-9]+)\.?(?:[0-9]*[bhsd])?, #?0\n\tret...`; `/* { dg-final { scan-assembler-times {\t.cfi_startproc\n\tpfalse\tp0\.b\n\tret\n} 4 } } */`; `/* { dg-final { scan-assembler-times {\t.cfi_startproc\n} 244 } } */`.
