# Research: sources/gcc/gcc/testsuite/gcc.target/arm/mve/intrinsics/vstrhq_scatter_shifted_offset_p_f16.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/arm/mve/intrinsics/vstrhq_scatter_shifted_offset_p_f16.c` is a GCC testsuite source that exercises Arm M-profile Vector Extension (MVE) handling through foo, foo1 under `none` harness modes.

## Important APIs/data structures
Key headers are "arm_mve.h". primary vector or predicate types include float16_t, uint16x8_t, float16x8_t, mve_pred16_t. the file directly exercises intrinsics or helpers such as vpst, vstrhq_scatter_shifted_offset_p_f16, vstrhq_scatter_shifted_offset_p.

## Control flow
Each top-level function in the file (foo, foo1) is intentionally small: it forwards arguments to a single intrinsic or builtin form so the backend emits a predictable instruction sequence for the surrounding regex checks.

## Dependencies
The test depends on DejaGnu effective-target gates arm_v8_1m_mve_fp_ok, compile options "-O2", and headers/helpers "arm_mve.h". Those dependencies ensure the file is only compiled or run when the selected GCC configuration exposes Arm M-profile Vector Extension (MVE) support.

## Integration points
The file integrates with the GCC target testsuite through DejaGnu `dg-*` directives, target option fragments, and final scan checks. It relies on `check-function-bodies` comments to bind C wrappers to exact assembler regexes, which makes the test part of backend pattern verification. Additional `scan-assembler*` directives connect the source to post-compilation assembly inspection, often to reject `__ARM_undef` or count a specific opcode. Representative assembly contracts include `**foo: ** ... ** vmsr p0, (?:ip|fp|r[0-9]+)(?: @.*|) ** ... ** vpst(?: @.*|) ** ... ** vstrht.16 q[0-9]+, \[(?:ip|fp|r[0-9]+), q[0-9]+, uxtw #1\](?: @.*|) ** ...`.

## Risks
The main maintenance risk is brittleness in the expected assembly text: backend scheduling, register allocation, or mnemonic spelling changes can break the regex without changing semantics. Negative scans such as `scan-assembler-not` are especially sensitive to unrelated codegen noise or new fallback sequences.

## Test/build signals
Build/run mode is `none` with effective-target gates arm_v8_1m_mve_fp_ok and option fragments arm_v8_1m_mve_fp, "-O2". Post-build signals are counts of `check-function-bodies=1`, `scan-assembler=1`, `scan-assembler-times=0`, `scan-assembler-not=1`, and diagnostics `dg-error=0`, `dg-warning=0`.
