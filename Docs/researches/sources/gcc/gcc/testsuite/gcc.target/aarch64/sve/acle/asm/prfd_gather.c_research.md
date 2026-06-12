# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/prfd_gather.c

## Purpose
This file checks gather-prefetch lowering for `svprfd_gather_u32base`. It covers vector-base and scalar-base-plus-vector addressing, immediate boundary cases, and widened index helpers so the backend's address-shape selection is pinned down by regex-matched assembly.

## Important APIs/Data Structures
- Harness macros used here: `TEST_PREFETCH_GATHER_ZS`, `TEST_PREFETCH_GATHER_SZ`.
- ACLE intrinsics exercised: `svprfd_gather_u32base`, `svprfd_gather`, `svprfd_gather_u64base`, `svprfd_gather_u32base_index`, `svprfd_gather_index`, `svprfd_gather_u64base_index`, `svprfd_gather_s32index`, `svprfd_gather_u32index`, `svprfd_gather_s64index`, `svextw_s64_x`, `svextw_x`, `svprfd_gather_u64index`. Additional overloads appear in the file.
- Types visible in the test surface: `svuint32_t`, `svuint64_t`, `svint32_t`, `svint64_t`.
- Pattern/cache-policy enums referenced directly: `SV_PLDL1KEEP`, `SV_PLDL1STRM`, `SV_PLDL2KEEP`, `SV_PLDL2STRM`, `SV_PLDL3KEEP`, `SV_PLDL3STRM`, `SV_PSTL1KEEP`, `SV_PSTL1STRM`, `SV_PSTL2KEEP`, `SV_PSTL2STRM`, `SV_PSTL3KEEP`, `SV_PSTL3STRM`.

## Control Flow
The wrappers remain branch-free but have richer address setup. Depending on the case, they may precompute a scaled scalar index with `lsl`, materialize boundary constants with `mov`, widen 32-bit vectors with `svextw_*`, and then issue the gather prefetch from vector bases or vector offsets/indexes before returning.

## Dependencies
- `test_sve_acle.h` provides the `TEST_*` macro harness, fixed register naming conventions, and ACLE declaration context.
- The test depends on AArch64 SVE prefetch encodings and on GCC preserving ACLE prefetch-policy enums during lowering.

## Integration Points
- The file cross-checks typed ACLE entry points against overloaded/generic forms, for example `svprfd_gather_u32base`, `svprfd_gather` versus `svextw_x`.
- It ties ACLE prefetch intrinsics to AArch64 addressing modes, constant-range handling, and cache-policy immediate encoding. These files are especially sensitive to how GCC chooses between folded addressing, scalar setup instructions, and vector index extension.
- Pattern enums appearing in this file include `SV_PLDL1KEEP`, `SV_PLDL1STRM`, `SV_PLDL2KEEP`, `SV_PLDL2STRM`, `SV_PLDL3KEEP`, `SV_PLDL3STRM`, `SV_PSTL1KEEP`, `SV_PSTL1STRM`, which means the test also guards enum-to-assembly spelling.

## Risks
- These tests are exposed to backend changes in vector addressing selection, extension mode (`sxtw`/`uxtw`), and when constants or scaled indices are materialized rather than folded.
- The explicit streaming-mode skip means the file only covers the non-streaming ABI path; streaming-compatible lowering can still diverge elsewhere.

## Test/Build Signals
- 227 lines in the source file
- 24 macro-generated test cases
- primary harness macros: `TEST_PREFETCH_GATHER_ZS`, `TEST_PREFETCH_GATHER_SZ`
- includes: `"test_sve_acle.h"`
- observed key mnemonics: `prfd`, `ret`, `lsl`, `prfb`, `mov`
- pass/fail signal is the `check-function-bodies` DejaGnu match against the regex comments rather than runtime execution
