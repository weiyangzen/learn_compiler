# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvbitseli.c

## Purpose
This test verifies the LASX immediate-mask bit-select intrinsic `xvbitseli.b`, where a constant byte mask controls how two vectors are merged. It checks constant-mask handling rather than runtime vector masks.

## Important APIs/data structures
- `__lasx_xvbitseli_b`: the only intrinsic under test.
- `__m256i_op0` and `__m256i_op1`: input vectors whose bits are mixed according to the immediate mask.
- `ASSERTEQ_64(__LINE__, expected, actual)` for correctness checks.
- Byte immediates such as `0x3a`, `0xef`, `0x88`, `0xb7`, and `0x60`, which define the per-bit selection pattern replicated across bytes.

## Control flow
`main` contains 11 sequential cases. Each case initializes the two source vectors and the expected blended result, calls `__lasx_xvbitseli_b` with a compile-time immediate, and checks the output. The sequence includes all-zero sources, patterned sources, equal sources, and mixed-value inputs chosen to make the byte-mask effect visible in the final hex result.

## Dependencies
- `../simd_correctness_check.h`
- `<lasxintrin.h>`
- GCC DejaGnu LASX target-test infrastructure

## Integration points
The file contributes immediate-form select coverage to the LoongArch LASX backend tests. It specifically exercises builtin parsing and constant operand encoding for the byte-granularity immediate select instruction, complementing the mask-vector form in `lasx-xvbitsel.c`.

## Risks
- Only the byte-immediate form is covered here; if other encodings existed, they would need separate tests.
- Immediate masks are sampled, not exhaustively enumerated.
- The test can prove semantic output only; it does not enforce a particular assembly mnemonic sequence.

## Test/build signals
- Build signal: compilation succeeds only if the compiler recognizes `__lasx_xvbitseli_b` and LASX is enabled.
- Pass signal: all 11 `ASSERTEQ_64` checks succeed.
- Suite signal: the file is the immediate-mask counterpart to the vector-mask select test and rounds out bit-selection coverage in this subset.
