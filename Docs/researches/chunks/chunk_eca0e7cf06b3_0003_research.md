# Chunk Research: chunk_eca0e7cf06b3_0003

Source: `sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/mips/msa.rs`  
Line range: 16162-18448

## Scope

This chunk is the final part of the `#[cfg(test)] mod tests` module for the MIPS MSA Rust intrinsic wrapper file. It does not define new public APIs; it exercises public `__msa_*` wrappers already defined earlier in the file. The range begins in the middle of `test_msa_mul_q_w` at the expected-result/assertion tail, then contains full test functions from `test_msa_mulr_q_h` through `test_msa_xori_b`, and ends by closing the test module at line 18448.

The tests are all `unsafe fn` cases annotated with `#[simd_test(enable = "msa")]`. Each one builds fixed SIMD vectors, transmutes them into the wrapper ABI vector types, invokes one MSA wrapper, transmutes the result back into portable test vector types, and compares against a literal expected value with `assert_eq!`. The only tests in this chunk with persistent side effects are the store tests, which write into local stack arrays through `*mut u8` pointers and compare the mutated arrays.

## APIs And Test Entry Points

The executable entry points visible in this chunk are test functions generated/registered by `stdarch_test::simd_test`:

- Partial in-range tail: `test_msa_mul_q_w`, validating `__msa_mul_q_w`.
- Fixed-point multiply tests: `test_msa_mulr_q_h`, `test_msa_mulr_q_w`, `test_msa_mulv_b`, `test_msa_mulv_h`, `test_msa_mulv_w`, `test_msa_mulv_d`.
- leading-count/popcount tests: `test_msa_nloc_{b,h,w,d}`, `test_msa_nlzc_{b,h,w,d}`, and `test_msa_pcnt_{b,h,w,d}`.
- Bitwise tests: `test_msa_nor_v`, `test_msa_nori_b`, `test_msa_or_v`, `test_msa_ori_b`, `test_msa_xor_v`, and `test_msa_xori_b`.
- Pack/interleave-style tests in this range: `test_msa_pckev_{b,h,w,d}` and `test_msa_pckod_{b,h,w,d}`.
- Saturation tests: `test_msa_sat_s_{b,h,w,d}`, `test_msa_sat_u_{b,h,w,d}`, `test_msa_subs_s_{b,h,w,d}`, `test_msa_subs_u_{b,h,w,d}`, `test_msa_subsus_u_{b,h,w,d}`, and `test_msa_subsuu_s_{b,h,w,d}`.
- Shuffle/slide/splat tests: `test_msa_shf_{b,h,w}`, `test_msa_sld_{b,h,w,d}`, `test_msa_sldi_{b,h,w,d}`, `test_msa_splat_{b,h,w,d}`, `test_msa_splati_{b,h,w,d}`, and `test_msa_vshf_{b,h,w,d}`.
- Shift tests: `test_msa_sll_{b,h,w,d}`, `test_msa_slli_{b,h,w,d}`, `test_msa_sra_{b,h,w,d}`, `test_msa_srai_{b,h,w,d}`, `test_msa_srar_{b,h,w,d}`, `test_msa_srari_{b,h,w,d}`, `test_msa_srl_{b,h,w,d}`, `test_msa_srli_{b,h,w,d}`, `test_msa_srlr_{b,h,w,d}`, and `test_msa_srlri_{b,h,w,d}`.
- Store tests: `test_msa_st_b`, `test_msa_st_h`, `test_msa_st_w`, and `test_msa_st_d`.
- Subtract tests: `test_msa_subv_{b,h,w,d}` and `test_msa_subvi_{b,h,w,d}`.

The wrappers exercised by these tests are the public `__msa_*` functions with the same suffixes. Immediate-taking wrappers in this range include `__msa_nori_b`, `__msa_ori_b`, `__msa_sat_s_*`, `__msa_sat_u_*`, `__msa_shf_*`, `__msa_sldi_*`, `__msa_slli_*`, `__msa_splati_*`, `__msa_srai_*`, `__msa_srari_*`, `__msa_srli_*`, `__msa_srlri_*`, `__msa_st_*`, `__msa_subvi_*`, and `__msa_xori_b`.

## Control Flow

Each test follows a simple linear structure:

1. Construct one or more input vectors with concrete lane values using `i8x16::new`, `i16x8::new`, `i32x4::new`, `i64x2::new`, `u8x16::new`, `u16x8::new`, `u32x4::new`, or `u64x2::new`.
2. Construct an expected vector or expected array named `r`.
3. Convert portable SIMD test vectors to the MSA wrapper argument types with `mem::transmute`.
4. Call exactly one `__msa_*` wrapper, passing either vectors, immediates, GPR-like scalar counts, or raw memory pointers depending on the intrinsic.
5. Convert the wrapper result back with `mem::transmute` and compare with `assert_eq!`, or for stores, compare the mutated local array with the expected array.

There are no loops, branches, helper calls, or shared fixture state in this range. The `#[simd_test(enable = "msa")]` attribute is the main external control-flow hook: the stdarch test framework runs each function only in an MSA-enabled test context.

The data coverage is grouped by ISA behavior:

- Lines 16162-16289 validate fixed-point multiply variants and ordinary lane-wise multiplication. The range starts with the expected value for `__msa_mul_q_w`, then tests rounded fractional multiply and vector multiply across halfword, word, byte, and doubleword lane widths.
- Lines 16292-16448 validate leading one/zero counts, bitwise NOR/NORI, and unsigned immediate NOR behavior.
- Lines 16451-16648 validate OR/ORI and even/odd packing results for byte, halfword, word, and doubleword lanes.
- Lines 16651-16810 validate population count and signed/unsigned immediate saturation. The tests deliberately use signed minima/maxima and unsigned maxima to check clamp boundaries.
- Lines 16813-17003 validate immediate shuffle, GPR slide, and immediate slide behavior. The slide tests use sequential input vectors so lane movement is directly visible; `sld_h` and `sldi_h` both contain a commented-out `let c = 5 as i32`, while the actual call uses immediate/count `2`.
- Lines 17006-17237 validate left shifts and element splats. `splat_d` passes index `3` to a two-lane operation, relying on the wrapper/instruction semantics that GPR indices are interpreted modulo the lane count.
- Lines 17240-17776 validate arithmetic/logical right shifts and rounded variants. These tests use negative input lanes, signed extrema, and high shift counts to expose sign extension, logical zero-fill, modulo shift counts, and rounding behavior.
- Lines 17779-17835 validate stores by writing a vector into a stack array through `arr.as_mut_ptr() as *mut u8` at offset `0`.
- Lines 17839-18285 validate saturating and wrapping subtraction variants, including signed-signed, unsigned-unsigned, unsigned-minus-signed saturated-to-unsigned, unsigned-minus-unsigned saturated-to-signed, ordinary vector subtract, and immediate subtract.
- Lines 18288-18447 validate vector shuffle and XOR/XORI behavior.
- Line 18448 closes the test module opened earlier in the file.

## State And Data Flow

State is intentionally local to each test:

- Input state lives in immutable local vectors such as `a`, `b`, and sometimes `c`.
- Expected state lives in local `r` vectors or arrays.
- Conversion state is transient and flows through `mem::transmute` at every wrapper boundary. The portable test vector types are used for readable construction and comparison, while the wrapper APIs take the architecture-specific vector aliases.
- Immediate state is represented by literal `i32` constants such as `1`, `2`, `3`, `4`, `5`, `7`, `17`, `37`, `120`, `156`, and `216`. The immediate wrappers themselves require compile-time constants in their earlier definitions; these tests satisfy that by passing literals.
- Store tests allocate mutable arrays on the stack, pass their base address as `*mut u8`, and check that the wrapper writes the expected lane bytes/halfwords/words/doublewords at offset `0`.

There is no global mutable state, no allocation beyond stack locals, no file/network I/O, and no persisted test artifact. The only cross-test state is implicit: all tests depend on the imported names and public wrappers from the enclosing module imports.

## Dependencies

This chunk depends on imports and definitions outside the requested line range:

- The enclosing test module, opened earlier at line 9235, imports `crate::core_arch::{mips::msa::*, simd::*}` and `crate::mem`, plus `stdarch_test::simd_test`. Those imports provide all `__msa_*` wrappers, portable SIMD test vector constructors, `mem::transmute`, and the test attribute.
- Public wrapper definitions earlier in `msa.rs` provide the `__msa_*` functions. Those wrappers generally have `#[target_feature(enable = "msa")]`, forward to low-level compiler intrinsics such as `msa_*`, and for immediates use `constify_imm*` or `constify_imm_s*` macros to enforce valid constant immediates.
- The store wrappers earlier in the file require raw `*mut u8` memory bases and signed immediate offsets of different widths (`imm_s10` through `imm_s13`) depending on lane size.
- The Rust test environment must support MIPS MSA target features. These tests are not meaningful on a target/configuration where `#[simd_test(enable = "msa")]` cannot arrange MSA execution.
- Standard `assert_eq!` requires the SIMD vector test types and arrays to implement equality and debug formatting.

## Risks And Edge Cases

- The chunk starts mid-function. `test_msa_mul_q_w` is only partially visible here; its input vector setup is in the previous chunk, while this chunk contains its expected vector and assertion.
- The tests rely heavily on `unsafe` `mem::transmute` between portable SIMD test types and architecture vector aliases. This is conventional in stdarch tests, but any ABI/layout drift in those vector types would invalidate many tests at once.
- Immediate wrapper tests only cover one or a few representative constants. They do not exercise out-of-range immediates, every legal boundary, or the compile-fail behavior of non-constant immediates.
- Some GPR-index behavior is tested with modulo-sensitive values, notably `test_msa_splat_d` passing index `3` for a two-lane vector. This confirms one behavior point but also makes the expected result dependent on the exact MSA modulo semantics implemented by the wrapper.
- Several right-shift and rounded-right-shift tests compare results through signed vector types even for logical shift semantics. Negative-looking expected byte/word values may represent unsigned bit patterns after transmute, so changing comparison types could make these tests look wrong while preserving the raw bits.
- Store tests assume stack arrays are sufficiently aligned and that casting typed array pointers to `*mut u8` is acceptable for the wrapper ABI. They only test offset `0`; nonzero offsets and misalignment behavior are not covered.
- The slide tests contain stale-looking comments (`// let c = 5 as i32;`) while the actual call uses `2`. This is harmless to execution but can mislead readers trying to infer the tested count.
- A few expected values use large decimal literals at type boundaries, for example `18446744073709551615`, `18446744073709551609`, `9223372036854775802`, and signed minimum/maximum constants. These are useful boundary checks but sensitive to inferred literal type changes if the surrounding vector constructor type changes.
- This is test code only. It increases confidence in earlier wrappers but does not itself document or enforce the public API contract outside test builds.

## Unresolved Cross-Chunk References

- The start of `test_msa_mul_q_w` is in the previous chunk; this report can only see its expected vector and assertion.
- The test module imports, including `simd_test`, `mem`, and all SIMD/vector names, are outside this line range and must be read earlier in the file for full compilation context.
- Every `__msa_*` wrapper under test is defined earlier in `msa.rs`; this chunk verifies behavior but does not show the wrapper bodies, target-feature attributes, immediate constification macros, or `assert_instr` annotations.
- Low-level `msa_*` compiler intrinsics and vector type aliases such as `v16i8`, `v8i16`, `v4i32`, and `v2i64` are not defined in this chunk.
- The behavior of `stdarch_test::simd_test` and how it enables/skips MSA tests belongs to the external stdarch test framework.
- There may be additional tests for the same wrappers in earlier chunks or compiler-level instruction checks on the wrapper definitions; this chunk only records the runtime value tests visible in lines 16162-18448.
