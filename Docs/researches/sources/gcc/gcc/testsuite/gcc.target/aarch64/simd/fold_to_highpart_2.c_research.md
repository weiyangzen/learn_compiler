# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/simd/fold_to_highpart_2.c

## Purpose
- AArch64 target-specific test coverage for `fold_to_highpart_2.c`; the source comment describes it as we should not use the highpart instruction unless doing so would avoid data movement instructions. That is, unless at least one argument is a reference to the highpart of a non-constant vector.. It centers on backend expectations encoded in DejaGnu scan directives.

## Important APIs/Data Structures
- Macro-level contract: `#define TEST_UN_HIGHPARTS(FN, RETTYPE, INTYPE, SUFF) \`; `#define TEST_BIN_W_HIGHPARTS(FN, RETTYPE, INTYPE, SUFF) \`; `#define TEST_BIN_N_HIGHPARTS(FN, RETTYPE, INTYPE, SUFF) \`; `#define TEST_TERN_N_HIGHPARTS(FN, RETTYPE, INTYPE, SUFF) \`; `#define TEST_BIN_HIGHPARTS(FN, RETTYPE, INTYPE, H_INTYPE, SUFF) \`; `#define TEST_TERN_HIGHPARTS(FN, RETTYPE, INTYPE, H_INTYPE, SUFF) \`
- The source acts mainly as a harness shell around included helpers: `fold_to_highpart_1.c`

## Control Flow
- The visible source file contains almost no executable logic of its own; operational flow is delegated to included helper fragments or the test harness.

## Dependencies
- Direct includes: `fold_to_highpart_1.c`
- Harness-supplied build flags: `{ dg-options "-O -march=armv9-a+bf16" }`
- Referenced call targets or helper APIs: `SUFF`

## Integration Points
- Integrated with the GCC DejaGnu testsuite through in-file `dg-*` directives that decide whether the file is compiled, run, skipped, or inspected post-build.

## Risks
- Assembly-pattern checks are brittle: harmless instruction scheduling, register-allocation changes, or mnemonic aliasing can fail the test without a real semantic regression.

## Test/Build Signals
- DejaGnu directives: `{ dg-do compile }`; `{ dg-options "-O -march=armv9-a+bf16" }`; `{ dg-final { scan-assembler-not {uxtl2\t} } }`; `{ dg-final { scan-assembler-not {sxtl2\t} } }`; `{ dg-final { scan-assembler-not {umull2\t} } }`; `{ dg-final { scan-assembler-not {smull2\t} } }`; `{ dg-final { scan-assembler-not {pmull2\t} } }`; `{ dg-final { scan-assembler-not {uaddl2\t} } }`; `{ dg-final { scan-assembler-not {saddl2\t} } }`; `{ dg-final { scan-assembler-not {usubl2\t} } }`; additional directives omitted
- Post-build validation relies on: `{ dg-final { scan-assembler-not {uxtl2\t} } }`; `{ dg-final { scan-assembler-not {sxtl2\t} } }`; `{ dg-final { scan-assembler-not {umull2\t} } }`; `{ dg-final { scan-assembler-not {smull2\t} } }`; `{ dg-final { scan-assembler-not {pmull2\t} } }`; `{ dg-final { scan-assembler-not {uaddl2\t} } }`; `{ dg-final { scan-assembler-not {saddl2\t} } }`; `{ dg-final { scan-assembler-not {usubl2\t} } }`; additional scan rules omitted
- The source contains 6 explicit `return` statements, reinforcing that most checks happen through emitted code shape rather than persistent runtime state.
