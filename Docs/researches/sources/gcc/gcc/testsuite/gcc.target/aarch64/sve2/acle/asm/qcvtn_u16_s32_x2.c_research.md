# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/qcvtn_u16_s32_x2.c

## Purpose
This translation unit is an AArch64 testsuite assembly check focused on `svqcvtn_u16_s32_x2`, verifying that GCC lowers the ACLE intrinsic family to `sqcvtun, ret, mov` assembly patterns, for `svint32x2_t, svuint16_t` data shapes, under SVE2.1-only target gating.

## Important APIs/Data Structures
- Intrinsics exercised: `svqcvtn_u16_s32_x2, svqcvtn_u16`.
- Types and tuple/predicate shapes: `svint32x2_t, svuint16_t`.
- Harness macros: `TEST_X2_NARROW`.
- Expected instruction mnemonics: `sqcvtun, ret, mov`.
- Named assembly-check cases: `qcvtn_z0_z0, qcvtn_z0_z6, qcvtn_z0_z29, qcvtn_z5_z0, qcvtn_z22_z16`.

## Control Flow
- The file defines 5 macro-driven test case(s) after the directive/header preamble.
- Lane-oriented cases vary immediate or register-selected lane indices, including offset expressions and high-register source lanes where applicable.
- The X2 forms validate paired-vector packing/narrowing semantics and the register-pair constraints that come with tuple operands.

## Dependencies
- Includes `test_sve_acle.h`, which supplies the `TEST_*` harness macros and ACLE declarations used by every case.
- Uses target pragmas `"+sve2p1"; "+sme2"` to force the required architectural feature set inside the translation unit.
- The optional `STREAMING_COMPATIBLE` branch adds SME2 coverage, so the test also acts as a guard against streaming-mode codegen regressions.

## Integration Points
- The file integrates with GCC's AArch64 ACLE testsuite rather than runtime code; its outputs are compiler diagnostics and matched assembler text.
- It cross-checks typed ACLE entry points (`svqcvtn_u16_s32_x2, svqcvtn_u16`) against overloaded aliases (``) whenever both forms appear.
- The regex blocks bind the front-end intrinsic calls to backend instruction selection for `sqcvtun, ret, mov`.

## Risks
- The expected sequences are sensitive to register allocation and copy-insertion decisions, so benign backend changes can require regex updates.
- Lane tests are brittle around immediate-range handling and lane-register constraints; off-by-one folding bugs would surface here quickly.
- Feature gating is part of the contract: running without SVE2.1 support should stop at compile coverage instead of reaching unsupported assembly matching.
- Tuple operand handling is a risk area because pair alignment and high-register moves can change independently of the core instruction mnemonic.

## Test/Build Signals
- Build signal: the file forces `"+sve2p1"; "+sme2"` before any test case definitions.
- Coverage signal: 5 named case(s) are present (`qcvtn_z0_z0` ... `qcvtn_z22_z16`).
- Assembly signal: regex comments expect `sqcvtun, ret, mov` in the final output.
