# Chunk Research: chunk_2dab9a7f529e_0001

Source: `sources/valgrind/none/tests/ppc32/testVMX.c`
Line range: 1-9103

## Scope

This chunk covers the start of Valgrind's PPC32 VMX/AltiVec functional test source through the beginning of `part5()`. It includes the file banner and compile hints, inlined `memoryVector.h`/`memoryVector.c`, AltiVec type wrappers and prototypes, `main()`, all of `part1()` through `part4()`, and `part5()` from its declaration through an incomplete `vec_any_le` unsigned-char case. The file continues beyond this chunk to finish `part5()`.

## APIs And Test Surface

The file is a standalone C test program gated by `#ifdef ALTIVEC`. With `GCC_COMPILER`, it includes `<altivec.h>` and uses GCC vector literal syntax; with `MAC_COMPILER` or `XLC_COMPILER`, it uses the alternate parenthesized vector initializer syntax.

The local allocation API is:

- `void *calloc_vec(size_t nmemb, size_t size)`: allocates a zeroed block, over-allocates by 16 bytes, returns a 16-byte-aligned pointer, and records the real pointer in a static table.
- `void free_vec(void *ptr)`: looks up an aligned pointer in the static table, frees the real allocation, compacts the table, and frees the table when the last allocation is released.

The VMX data-view APIs are local union typedefs:

- `TvecChar`, `TvecUChar`, `TvecBChar`: 16-lane char vectors and boolean char masks.
- `TvecShort`, `TvecUShort`, `TvecBShort`: 8-lane short vectors and boolean short masks.
- `TvecInt`, `TvecUInt`, `TvecBInt`: 4-lane int vectors and boolean int masks.
- `TvecFloat`: optional under `TEST_FLOATS`, exposing `vector float`, `float[4]`, and signed-int bit views.
- Scalar boolean aliases `TboolChar`, `TboolShort`, and `TboolInt` model all-ones/all-zeroes mask elements.

The chunk exercises or announces coverage for these VMX builtins: `vec_abs`, `vec_abss`, `vec_add`, `vec_addc`, `vec_adds`, `vec_and`, `vec_andc`, `vec_avg`, `vec_ceil`, `vec_cmpb`, `vec_cmpeq`, `vec_cmpge`, `vec_cmpgt`, `vec_cmple`, `vec_cmplt`, `vec_ctf`, `vec_cts`, `vec_ctu`, `vec_dss`, `vec_dssall`, `vec_dst`, `vec_dstst`, `vec_dststt`, `vec_dstt`, `vec_expte`, `vec_floor`, `vec_ld`, `vec_lde`, disabled `vec_ldl`, `vec_loge`, `vec_lvsl`, `vec_lvsr`, `vec_madd`, `vec_madds`, `vec_max`, `vec_mergeh`, `vec_mergel`, `vec_mfvscr`, `vec_min`, `vec_mladd`, `vec_mradds`, `vec_msum`, `vec_msums`, `vec_mtvscr`, `vec_mule`, `vec_mulo`, `vec_nmsub`, `vec_nor`, `vec_or`, `vec_pack`, `vec_packpx`, `vec_packs`, `vec_packsu`, `vec_perm`, `vec_re`, `vec_rl`, `vec_round`, `vec_rsqrte`, `vec_sel`, `vec_sl`, `vec_sld`, `vec_sll`, `vec_slo`, `vec_splat`, `vec_splat_s8`, `vec_splat_s16`, `vec_splat_s32`, `vec_splat_u8`, `vec_splat_u16`, `vec_splat_u32`, `vec_sr`, `vec_sra`, `vec_srl`, `vec_sro`, `vec_st`, `vec_ste`, disabled `vec_stl`, `vec_sub`, `vec_subc`, `vec_subs`, `vec_sum4s`, `vec_sum2s`, `vec_sums`, `vec_trunc`, `vec_unpackh`, `vec_unpackl`, `vec_xor`, `vec_all_eq`, `vec_all_ge`, `vec_all_gt`, `vec_all_in`, `vec_all_le`, `vec_all_lt`, `vec_all_nan`, `vec_all_ne`, `vec_all_nge`, `vec_all_ngt`, `vec_all_nle`, `vec_all_nlt`, `vec_all_numeric`, `vec_any_eq`, `vec_any_ge`, `vec_any_gt`, and the start of `vec_any_le`.

Several instructions are explicitly "not checked" rather than semantically verified: data stream touch/stop instructions, `vec_mfvscr`, `vec_mtvscr`, `vec_packpx`, and `vec_perm`. `vec_ldl` and `vec_stl` test blocks are present inside `#if 0`.

## Control Flow

`main()` creates representative vector constants for signed/unsigned char, short, int, and optional float inputs. It directly verifies early arithmetic, logical, comparison, and conversion builtins by computing scalar expected results lane-by-lane, printing either `===> OK` or `===> Error` for each type case. It then calls `part1()`, `part2()`, `part3()`, `part4()`, and `part5()` in order before returning `0`; return values from those functions are ignored.

`part1()` focuses on stream instructions, approximate float math when enabled, and aligned loads. It allocates aligned scratch memory with `calloc_vec`, verifies `vec_ld` and `vec_lde` across integer element widths and optional floats, leaves `vec_ldl` disabled, frees all scratch vectors, then optionally tests `vec_loge`.

`part2()` covers load-shift vector generation, multiply/add and min/max families, merge operations, multiply-sum operations, VSCR announcements, even/odd multiplies, optional float negative multiply-subtract, and bitwise `vec_nor`/`vec_or`.

`part3()` covers packing, disabled/announced permute and pixel-pack work, reciprocal estimates and round/truncate float paths when enabled, rotate/shift/select/splat families, stores, element stores, disabled cache-line stores, and aligned scratch-memory cleanup.

`part4()` covers subtraction, subtract carry, saturating subtract, horizontal sums, unpacking, and `vec_xor`.

`part5()` begins the predicate test family. The chunk includes complete checks for `vec_all_*` and `vec_any_eq`, `vec_any_ge`, `vec_any_gt`, then starts `vec_any_le`. Each predicate case assigns multiple vector pairs, calls the VMX predicate, computes scalar boolean truth across lanes, and compares the scalar truth to the VMX return.

## State And Data Model

The main global mutable state is the allocator table: `memTab`, `nadd`, and `MAX_N_ADD`. It is initialized lazily by `calloc_vec`, grows in batches of 100 records, and is reset when the final tracked allocation is freed. The vector tests themselves use only local stack vectors, local scalar temporaries, and per-function constant vectors.

The test data is intentionally edge-heavy: signed minima/maxima (`-128`, `127`, `0x80000000`, `0x7FFFFFFF`), unsigned wraparound values (`0xFFFFFFFF`, `65535`, high unsigned char values), and simple repeated vectors are used to exercise overflow, saturation, comparisons, packing, and carry/borrow behavior.

Boolean vector results are inspected through unsigned lane arrays and compared against all-ones masks: `0xFF` for bool char, `0xFFFF` for bool short, and `0xFFFFFFFF` for bool int. Predicate builtins return scalar `int` values that are compared with lane-reduced scalar truth values.

Optional floating-point tests are compiled only if `TEST_FLOATS` is defined, but that macro is commented out in this chunk. When enabled, those paths use `<math.h>` functions (`fabs`, `ceil`, `floor`, `pow`, `log2`) and sometimes compare bit patterns through `TvecFloat.i`.

## Dependencies

External dependencies are the standard C headers `<stdio.h>`, `<stdlib.h>`, `<math.h>`, `<limits.h>`, and `<string.h>`, plus `<altivec.h>` under `GCC_COMPILER`. The file depends on compiler support for AltiVec vector types and builtins, and the compile banner indicates use of flags such as `-maltivec`, `-mabi=altivec`, `-DALTIVEC`, and `-DGCC_COMPILER`.

The source also depends on preprocessor dialect switches:

- `ALTIVEC` gates all vector typedefs and test functions.
- `GCC_COMPILER`, `MAC_COMPILER`, and `XLC_COMPILER` select vector literal syntax and some test exclusions.
- `TEST_FLOATS` enables float vector union definitions and all float-specific test cases.
- `XLC_COMPILER` suppresses some `vec_msum` cases.

## Risks And Edge Cases

`calloc_vec` casts pointers through `size_t` to compute 16-byte alignment. That is typical for this vintage test but is less robust than `uintptr_t`; portability depends on `size_t` being able to represent pointer values. Allocation size is computed as `size * nmemb + 16` without overflow checks.

`free_vec` stores `nadd` as `size_t` but iterates with `int ii`; this is harmless for the small expected allocation counts but is technically inconsistent. It warns rather than failing on unknown pointers, so double-free-like mistakes can pass with only stderr output.

Several scalar expected-value computations rely on C signed overflow behavior while trying to model saturating VMX operations. On modern compilers this can be undefined behavior unless optimization and target choices happen to preserve the expected wraparound. The test is intended for a specific PPC/AltiVec environment.

Some float tests use exact equality or broad relative checks against approximate VMX instructions. Those paths are currently disabled by default, but if enabled they may be sensitive to compiler math behavior, NaN handling, and target rounding semantics.

The chunk includes known "not checked" and disabled test blocks. A coverage reader should not count those as full semantic validation even though they appear in the output stream or source.

There are visible typos in diagnostic strings such as "unsigened"; these do not affect behavior but can affect log consumers that match output text exactly.

## Unresolved Cross-Chunk References

The chunk ends at line 9103 inside `part5()` while initializing the second `vec_any_le` unsigned-char scenario. Lines after this chunk complete that scenario, print the unsigned-char `vec_any_le` result, and continue the remaining predicate tests. Any merged per-file report must reconcile this chunk with the continuation of `part5()` rather than treating `vec_any_le` or `part5()` as complete here.

The file-level preprocessor structure is also unresolved in this chunk because `#ifdef ALTIVEC` opened near line 247 is closed after the requested range. The behavior for non-`ALTIVEC` builds and the final closure of `part5()` must be confirmed in later chunks.
