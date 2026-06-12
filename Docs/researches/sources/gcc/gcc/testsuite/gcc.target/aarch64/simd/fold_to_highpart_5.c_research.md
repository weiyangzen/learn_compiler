# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/simd/fold_to_highpart_5.c

## Purpose
- AArch64 target-specific test coverage for `fold_to_highpart_5.c`; the source comment describes it as test that we can still fold when the base type of the vector who's highpart we are referring to is incompatible with that of the hi builtin. Use float64x2_t as it is never INTYPE.. It centers on backend expectations encoded in DejaGnu scan directives.

## Important APIs/Data Structures
- Important data types: `float64x2_t`
- Macro-level contract: `#define TEST_UN_HIGHPARTS(FN, RETTYPE, INTYPE, SUFF) \`; `#define TEST_BIN_W_HIGHPARTS(FN, RETTYPE, INTYPE, SUFF) \`; `#define TEST_BIN_N_HIGHPARTS(FN, RETTYPE, INTYPE, SUFF) \`; `#define TEST_TERN_N_HIGHPARTS(FN, RETTYPE, INTYPE, SUFF) \`; `#define TEST_BIN_HIGHPARTS(FN, RETTYPE, INTYPE, H_INTYPE, SUFF) \`; `#define TEST_TERN_HIGHPARTS(FN, RETTYPE, INTYPE, H_INTYPE, SUFF) \`
- The source acts mainly as a harness shell around included helpers: `fold_to_highpart_1.c`

## Control Flow
- The visible source file contains almost no executable logic of its own; operational flow is delegated to included helper fragments or the test harness.

## Dependencies
- Direct includes: `fold_to_highpart_1.c`
- Harness-supplied build flags: `{ dg-options "-O -march=armv9-a+bf16" }`
- Referenced call targets or helper APIs: `SUFF`, `_f64`

## Integration Points
- Integrated with the GCC DejaGnu testsuite through in-file `dg-*` directives that decide whether the file is compiled, run, skipped, or inspected post-build.

## Risks
- Assembly-pattern checks are brittle: harmless instruction scheduling, register-allocation changes, or mnemonic aliasing can fail the test without a real semantic regression.

## Test/Build Signals
- DejaGnu directives: `{ dg-do compile }`; `{ dg-options "-O -march=armv9-a+bf16" }`; `{ dg-final { scan-assembler-times {sxtl2\t} 3} }`; `{ dg-final { scan-assembler-times {uxtl2\t} 3} }`; `{ dg-final { scan-assembler-times {smull2\t} 5} }`; `{ dg-final { scan-assembler-times {umull2\t} 5} }`; `{ dg-final { scan-assembler-times {pmull2\t} 1} }`; `{ dg-final { scan-assembler-times {saddl2\t} 3} }`; `{ dg-final { scan-assembler-times {uaddl2\t} 3} }`; `{ dg-final { scan-assembler-times {ssubl2\t} 3} }`; additional directives omitted
- Post-build validation relies on: `{ dg-final { scan-assembler-times {sxtl2\t} 3} }`; `{ dg-final { scan-assembler-times {uxtl2\t} 3} }`; `{ dg-final { scan-assembler-times {smull2\t} 5} }`; `{ dg-final { scan-assembler-times {umull2\t} 5} }`; `{ dg-final { scan-assembler-times {pmull2\t} 1} }`; `{ dg-final { scan-assembler-times {saddl2\t} 3} }`; `{ dg-final { scan-assembler-times {uaddl2\t} 3} }`; `{ dg-final { scan-assembler-times {ssubl2\t} 3} }`; additional scan rules omitted
- The source contains 6 explicit `return` statements, reinforcing that most checks happen through emitted code shape rather than persistent runtime state.
