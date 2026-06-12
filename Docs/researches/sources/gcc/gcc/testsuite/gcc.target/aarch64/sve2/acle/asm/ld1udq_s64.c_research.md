# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/ld1udq_s64.c

## Purpose
This file checks the SVE2.1 `ld1udq` load for signed 64-bit integer data. It verifies that `svld1udq_s64` and `svld1udq_vnum_s64`, plus their generic aliases, lower to `ld1d {zN.q}, p0/z, [...]` for `svint64_t`.

## Important APIs/Data Structures
- `TEST_LOAD` is the harness macro used to define each scenario and its assembly expectation.
- The main interfaces are `svint64_t`, `int64_t`, `svld1udq_s64`, `svld1udq`, `svld1udq_vnum_s64`, and `svld1udq_vnum`.
- Addressing is scalar-base driven and uses `svcntd()`-scaled vector-number displacements rather than tuple predicates or multi-register tuples.

## Control Flow
- The file assembles only when `aarch64_asm_sve2p1_ok` is available and otherwise compile-checks only.
- It enables `+sve2p1` and skips `STREAMING_COMPATIBLE`.
- Covered cases include base loads, register-index loads with `[x0, x1, lsl 3]`, `svcntd()`-scaled offsets where one logical step becomes two `mul vl` units (`+1,+3,+4` and `-1,-4,-5`), and `vnum` forms with immediate and variable `x1` vector numbers.

## Dependencies
- Includes `test_sve_acle.h`.
- Depends on GCC's SVE2.1 `ld1udq` lowering and DejaGNU body matching.

## Integration Points
- Confirms lowering from typed and generic `ld1udq` entry points to backend `ld1d {zN.q}, p0/z, [...]`.
- Exercises address canonicalization through direct `mul vl`, `incb`/`decb`, and `madd` for variable `vnum`, while validating the `ld1udq`-specific relationship between logical vector-number steps and actual address increments.

## Risks
- Some cases allow alternate constant-materialization strategies, so the test is stronger on semantic correctness than on exact instruction identity.
- Failures can reflect `ld1udq` builtin lowering problems, 64-bit scaling mistakes, `vnum` interpretation bugs, or address-selection regressions.

## Test/Build Signals
- Final validation uses `check-function-bodies "**" "" "-DCHECK_ASM"`.
- Passing means all named functions matched acceptable `ld1d {zN.q}` load patterns.
