# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/mopa_za32_mf8.c

## Purpose
Checks matrix outer-product accumulate intrinsics for ZA tile destinations across predicate and element-type variants.

## Important APIs/Data Structures
Test harness macros: `TEST_UNIFORM_ZA`. ACLE APIs exercised: `svmopa_za32_mf8_m_fpm`, `svmopa_za32_m_fpm`. Key data types: `svmfloat8_t`. Assembly shapes under inspection: `msr`, `fmopa`.

## Control Flow
The file is declarative: 3 macro-instantiated wrappers are emitted from `TEST_UNIFORM_ZA` and each wrapper is paired with a regex comment that `check-function-bodies` matches against generated assembly. Each wrapper chooses a ZA tile number, two predicates, and two source vectors so the backend must select the correct matrix outer-product opcode and tile encoding. The file-level pragma `+sme-f8f32` requests the feature subset needed for this instruction family.

## Dependencies
Depends on `test_sme2_acle.h` for test macros, typed aliases, and the assembly-check harness used by every wrapper. Also depends on the compiler accepting the file-local target feature pragma `+sme-f8f32`. The explicit runner dependency in the file body is the standard `check-function-bodies` DejaGnu post-pass embedded in the header comment.

## Integration Points
This source plugs into the GCC AArch64 testsuite as an instruction-selection oracle: `svmopa_za32_mf8_m_fpm`, `svmopa_za32_m_fpm` must lower to `msr`, `fmopa` while still matching the generic overload spellings embedded beside the typed calls. It therefore checks both intrinsic front-end naming and backend tile/register encoding paths.

## Risks
The main failure mode is drift between ACLE intrinsic expansion and the regex patterns in the comments, which can hide backend regressions or produce brittle false failures when register allocation strategy changes. MF8 variants additionally depend on correct `fpmr` programming before the matrix opcode issues.

## Test/Build Signals
The file contains 3 wrapper tests; representative names include `mopa_za32_mf8_0_p0_p1_z0_z1`, `mopa_za32_mf8_0_p1_p0_z1_z0`, `mopa_za32_mf8_1_p0_p1_z0_z1`. Expected instructions seen in the regex bodies are `msr`, `fmopa`. Build-time feature enablement comes from `+sme-f8f32`. Successful execution signal is a clean `check-function-bodies` match after compilation or assembly.
