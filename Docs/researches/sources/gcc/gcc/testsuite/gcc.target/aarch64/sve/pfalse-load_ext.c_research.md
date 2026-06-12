# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/pfalse-load_ext.c

## Purpose
- This file is a GCC `compile-only code-generation test` under `gcc.target/aarch64/sve`, spanning 40 source line(s). It primarily targets inactive-predicate (`svpfalse_b`) lowering and dead-lane semantics; memory access lowering for masked/gather/scatter SVE operations; Arm SVE ACLE intrinsic handling.
- Its main contract is compile-time or assembly-time: if the compiler stops producing the expected pattern, the testsuite should fail even before any program is run.

## Important APIs/Data Structures
- Headers: `arm_sve.h`.
- Macro layer: `T`, `D_INTEGER`, `SD_INTEGER`, `HSD_INTEGER`, `TEST`.
- SVE intrinsics/types used directly: `svpfalse_b`, `svint64_t`, `svuint64_t`, `svint32_t`, `svuint32_t`, `svint16_t`, `svuint16_t`.

## Control Flow
- Behavior is emitted primarily through macro templates such as T, D_INTEGER, SD_INTEGER, HSD_INTEGER, TEST, so most concrete test functions are generated at preprocessing time.
- Syntactic control-flow markers in the source: 1 explicit return(s).
- Key helper/intrinsic calls appearing in expressions include _f, F, svpfalse_b.

## Dependencies
- Depends on the Arm SVE ACLE header and therefore on an AArch64 toolchain that accepts SVE vector and predicate types.

## Integration Points
- Integrates with DejaGnu through `dg-*` directives that decide whether the file is compiled, assembled, or executed and what postconditions are checked.
- Hooks directly into backend verification by matching final assembler or dump output, making it a regression guard for specific lowering patterns.
- Exercises the AArch64 SVE front end and backend together: ACLE intrinsic typing on the C side and instruction selection on the codegen side.

## Risks
- Exact assembler/body matching is brittle: harmless scheduling, register allocation, or mnemonic selection changes can break the test without a user-visible regression.
- Macro-generated coverage compresses many cases into one file, but it can make failures harder to localize to a single type or operation variant.

## Test/Build Signals
- DejaGnu mode: `compile`.
- Primary options: `-O2 -funwind-tables`.
- Target gates: `elf`.
- Post-build checks present: `/* { dg-final { scan-assembler-times {\t.cfi_startproc\n\tmovi?\t[vdz]([0-9]+)\.?(?:[0-9]*[bhsd])?, #?0\n\tret...`; `/* { dg-final { scan-assembler-times {\t.cfi_startproc\n} 72 } } */`.
