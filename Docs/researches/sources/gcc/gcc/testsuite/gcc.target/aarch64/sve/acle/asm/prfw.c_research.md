# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/prfw.c

## Purpose
This file is a contiguous-address prefetch codegen test for `svprfw`. It confirms that GCC selects the right `prf*` opcode, scales typed pointer arithmetic correctly, and preserves the requested cache-policy immediate across base, index, and `vnum` addressing forms.

## Important APIs/Data Structures
- Harness macros used here: `TEST_PREFETCH`.
- ACLE intrinsics exercised: `svprfw`, `svprfw_vnum`.
- Types visible in the test surface: `uint8_t`, `uint16_t`, `uint32_t`, `uint64_t`.
- Pattern/cache-policy enums referenced directly: `SV_PLDL1KEEP`, `SV_PLDL1STRM`, `SV_PLDL2KEEP`, `SV_PLDL2STRM`, `SV_PLDL3KEEP`, `SV_PLDL3STRM`, `SV_PSTL1KEEP`, `SV_PSTL1STRM`, `SV_PSTL2KEEP`, `SV_PSTL2STRM`, `SV_PSTL3KEEP`, `SV_PSTL3STRM`.

## Control Flow
The wrappers are pure address-formation plus prefetch. Some cases issue the prefetch directly from `x0`; others first synthesize a scaled address with `add`, or use the SVE `mul vl` addressing mode for `vnum` tests, then emit the `prf*` instruction and return.

## Dependencies
- `test_sve_acle.h` provides the `TEST_*` macro harness, fixed register naming conventions, and ACLE declaration context.
- The test depends on AArch64 SVE prefetch encodings and on GCC preserving ACLE prefetch-policy enums during lowering.

## Integration Points
- The file cross-checks typed ACLE entry points against overloaded/generic forms, for example `svprfw_vnum` versus `svprfw`.
- It ties ACLE prefetch intrinsics to AArch64 addressing modes, constant-range handling, and cache-policy immediate encoding. These files are especially sensitive to how GCC chooses between folded addressing, scalar setup instructions, and vector index extension.
- Pattern enums appearing in this file include `SV_PLDL1KEEP`, `SV_PLDL1STRM`, `SV_PLDL2KEEP`, `SV_PLDL2STRM`, `SV_PLDL3KEEP`, `SV_PLDL3STRM`, `SV_PSTL1KEEP`, `SV_PSTL1STRM`, which means the test also guards enum-to-assembly spelling.

## Risks
- Address-scaling and immediate-range boundaries are the fragile points. Cases like unit offsets, large `vnum` values, and non-`ilp32` assumptions are all encoded directly in the expected assembly.

## Test/Build Signals
- 265 lines in the source file
- 27 macro-generated test cases
- primary harness macros: `TEST_PREFETCH`
- includes: `"test_sve_acle.h"`
- observed key mnemonics: `prfw`, `ret`, `add`, `cntb`, `lsl`, `madd`, `mul`
- pass/fail signal is the `check-function-bodies` DejaGnu match against the regex comments rather than runtime execution
