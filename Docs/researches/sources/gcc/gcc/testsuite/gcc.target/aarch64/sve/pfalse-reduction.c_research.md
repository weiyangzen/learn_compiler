# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/pfalse-reduction.c

## Purpose
- This file is a GCC `compile-only code-generation test` under `gcc.target/aarch64/sve`, spanning 23 source line(s). It primarily targets inactive-predicate (`svpfalse_b`) lowering and dead-lane semantics; reduction recognition and SVE horizontal lowering.
- Its main contract is compile-time or assembly-time: if the compiler stops producing the expected pattern, the testsuite should fail even before any program is run.

## Important APIs/Data Structures
- Headers: `../pfalse-unary_0.h`.

## Control Flow
- The file is small and direct, with no large helper framework inside the source itself.
- Syntactic control-flow markers in the source: 1 explicit return(s).
- Key helper/intrinsic calls appearing in expressions include ALL_INTEGER_SCALAR, ALL_ARITH_SCALAR, ALL_FLOAT_SCALAR, t.

## Dependencies
- Pulls in local test fragments or support files: `../pfalse-unary_0.h`.

## Integration Points
- Integrates with DejaGnu through `dg-*` directives that decide whether the file is compiled, assembled, or executed and what postconditions are checked.
- Hooks directly into backend verification by matching final assembler or dump output, making it a regression guard for specific lowering patterns.

## Risks
- Exact assembler/body matching is brittle: harmless scheduling, register allocation, or mnemonic selection changes can break the test without a user-visible regression.

## Test/Build Signals
- DejaGnu mode: `compile`.
- Primary options: `-O2 -fdump-tree-optimized -funwind-tables`.
- Target gates: `elf`.
- Post-build checks present: `/* { dg-final { scan-assembler-times {\t.cfi_startproc\n\tmov\t[wx]0, 0\n\tret\n} 20 } } */`; `/* { dg-final { scan-tree-dump-times "return  Nan" 6 "optimized" } } */`; `/* { dg-final { scan-assembler-times {\t.cfi_startproc\n\tmov\t[wx]0, -1\n\tret\n} 12 } } */`; `/* { dg-final { scan-assembler-times {\t.cfi_startproc\n\tmov\t[wxz]0(?:\.[sd])?, #?-?[1-9]+[0-9]*\n\tret\n} 2...` ...
