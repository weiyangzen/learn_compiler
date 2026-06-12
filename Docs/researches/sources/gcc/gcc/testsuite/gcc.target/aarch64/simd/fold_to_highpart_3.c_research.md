# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/simd/fold_to_highpart_3.c

## Purpose
- AArch64 target-specific test coverage for `fold_to_highpart_3.c`; the source comment describes it as pR117850. It centers on backend expectations encoded in DejaGnu scan directives.

## Important APIs/Data Structures
- Macro-level contract: `#define TEST_UN_HIGHPARTS(FN, RETTYPE, INTYPE, SUFF)`; `#define TEST_BIN_W_HIGHPARTS(FN, RETTYPE, INTYPE, SUFF)`; `#define TEST_BIN_N_HIGHPARTS(FN, RETTYPE, INTYPE, SUFF)`; `#define TEST_TERN_N_HIGHPARTS(FN, RETTYPE, INTYPE, SUFF)`; `#define TEST_BIN_HIGHPART_A1(FN, RETTYPE, INTYPE, SUFF) \`; `#define TEST_BIN_HIGHPART_A2(FN, RETTYPE, INTYPE, SUFF) \`; additional macros omitted
- The source acts mainly as a harness shell around included helpers: `fold_to_highpart_1.c`

## Control Flow
- The visible source file contains almost no executable logic of its own; operational flow is delegated to included helper fragments or the test harness.

## Dependencies
- Direct includes: `fold_to_highpart_1.c`
- Harness-supplied build flags: `{ dg-options "-O" }`
- Referenced call targets or helper APIs: `SUFF`, `TEST_BIN_HIGHPART_A1`, `TEST_BIN_HIGHPART_A2`, `TEST_TERN_HIGHPART_A1`, `TEST_TERN_HIGHPART_A2`

## Integration Points
- Integrated with the GCC DejaGnu testsuite through in-file `dg-*` directives that decide whether the file is compiled, run, skipped, or inspected post-build.

## Risks
- Assembly-pattern checks are brittle: harmless instruction scheduling, register-allocation changes, or mnemonic aliasing can fail the test without a real semantic regression.

## Test/Build Signals
- DejaGnu directives: `{ dg-do compile }`; `{ dg-options "-O" }`; `{ dg-final { scan-assembler-not {dup\t} } }`; `{ dg-final { scan-assembler-times {smull2\t} 6} }`; `{ dg-final { scan-assembler-times {umull2\t} 6} }`; `{ dg-final { scan-assembler-times {pmull2\t} 2} }`; `{ dg-final { scan-assembler-times {saddl2\t} 6} }`; `{ dg-final { scan-assembler-times {uaddl2\t} 6} }`; `{ dg-final { scan-assembler-times {ssubl2\t} 6} }`; `{ dg-final { scan-assembler-times {usubl2\t} 6} }`; additional directives omitted
- Post-build validation relies on: `{ dg-final { scan-assembler-not {dup\t} } }`; `{ dg-final { scan-assembler-times {smull2\t} 6} }`; `{ dg-final { scan-assembler-times {umull2\t} 6} }`; `{ dg-final { scan-assembler-times {pmull2\t} 2} }`; `{ dg-final { scan-assembler-times {saddl2\t} 6} }`; `{ dg-final { scan-assembler-times {uaddl2\t} 6} }`; `{ dg-final { scan-assembler-times {ssubl2\t} 6} }`; `{ dg-final { scan-assembler-times {usubl2\t} 6} }`; additional scan rules omitted
- The source contains 4 explicit `return` statements, reinforcing that most checks happen through emitted code shape rather than persistent runtime state.
