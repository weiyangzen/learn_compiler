## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat.c`
This is a PowerPC codegen regression test for XL-compat Altivec behavior, toggling `__XL_COMPAT_ALTIVEC__` and comparing IR against `NOCOMPAT`. The important coverage is `vec_ctf`, `vec_cts`, `vec_ctu`, and `vec_round`, which switch between VSX intrinsics like `llvm.ppc.vsx.xvcvsxdsp`/`xvcvuxdsp` and generic FP conversions, plus XL-style rounding via `readflm`/`setrnd`/`setflm` instead of `llvm.round`. It depends on `<altivec.h>`, `+isa-v207-instructions`, `+power8-vector`, and Power7/8 triples; the main risk is macro-sensitive divergence in result shape and rounding semantics.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc.c`
This file is a broad builtin-to-IR mapping test for generic PPC builtins. It checks fixed register numbers from `__builtin_eh_return_data_regno`, timebase lowering to `llvm.readcyclecounter`, FPSCR/rounding builtins (`__builtin_setrnd`, `__builtin_readflm`, `__builtin_setflm`, `__builtin_ppc_mffs`, `_ARCH_PWR9`-guarded `__builtin_ppc_mffsl`), long-double pack/unpack helpers, and `max*`/`min*` floating builtins. Integration is straight into Clang builtin lowering and PPC intrinsics; study the P9 macro split and `ppc_fp128` use, since ABI/type-mode changes would affect these checks quickly.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ibm128-cast.c`
This is a semantic diagnostics test for interactions among `__ibm128`, `__float128`, and `long double` under both default and `-mabi=ieeelongdouble` modes. The key symbols are `cast1`-`cast4`, `imp_cast`, and the `__LONG_DOUBLE_IEEE128__`/`__LONG_DOUBLE_IBM128__` branches, which flip many `expected-error` versus `expected-no-error` cases. Its integration role is frontend type-checking rather than codegen; the main risk is silently changing compatibility rules for IBM128 versus IEEE128 long double.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ignore-exceptions.cpp`
This verifies that `-fignore-exceptions` suppresses normal EH IR even when the source contains `try`/`catch`. The visible symbols are a trivial destructor `A::~A()` and `f()`, and the checks assert direct `__cxa_allocate_exception`/`__cxa_throw` with no personality, `invoke`, `landingpad`, or catch handling. Integration is between frontend exception options and LLVM IR generation; the main study note is that throwing remains, but cleanup/catch structure is intentionally discarded.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/inline-asm-constraints-error.c`
This is a negative test for PPC inline-asm constraint validation on AIX/XCOFF targets. `foo` uses `asm goto` with input constraint `"a"` on a label address, and the test requires Clang to reject it as unsupported. Its role is guarding the target constraint table; the risk is reintroducing legacy acceptance of `"a"`.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/inline-asm-matching-constraint.c`
This test checks matching-constraint handling with a fixed register variable bound to `r0`. The important case is `"=&r"(__sc_0)` plus matching input `"0"(__sc_0)`, and the FileCheck ensures the emitted asm signature is `=&{r0},{r0}` without incorrectly propagating early-clobber semantics to the input. It integrates parser/constraint lowering with PPC register naming; the risk is subtle miscompilation from bad matching-operand modeling.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/inline-asm-matching-ppc-vsx.c`
This is a VSX inline-asm clobber test across Linux and AIX, 32- and 64-bit PPC. `testVSX` uses clobber `"vs32"` and checks that it becomes `~{vs32}` in the IR asm constraint string. It depends on `+vsx` and `pwr9`; the main risk is backend/frontend disagreement on VSX register naming in clobber lists.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/musttail-forward-declaration-inline.c`
This is a negative `musttail` diagnostic test where the callee is only forward-declared as `inline` at the call site. `external_call2` must fail because PPC cannot guarantee external-call tail calls here, even though `func2` is later defined. The study point is that `inline` does not make the early call locally tail-callable on PPC.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/musttail-forward-declaration-weak.c`
This is the same forward-declaration shape, but with a later `weak` definition. The important symbol is `[[clang::musttail]] return func2(i);`, which must diagnose because weak linkage keeps the call effectively external for PPC tail-call rules. It guards linkage-sensitive `musttail` validation.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/musttail-forward-declaration.c`
This is the positive control: a plain forward declaration followed by a normal definition in the same TU. `external_call2` is expected to compile with `musttail` and no diagnostics on PPC64/PPC64LE Linux. Its integration role is showing that later TU-local resolution is sufficient when the callee is not inline/weak/external in the problematic sense.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/musttail-indirect.cpp`
This is a negative `musttail` test for indirect calls. `name` casts integer `1` to a function pointer and then uses `[[clang::musttail]] return fn(params);`, which must fail because PPC cannot tail-call indirect calls in this mode. The risk guarded here is over-permissive `musttail` acceptance in the frontend.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/musttail-inline.c`
This file checks that calling an `inline` function from `bar` with `musttail` is still rejected on PPC. The key symbols are `foo` and `bar`, with the expected external-call-tail-call diagnostic. It is another linkage/form-of-definition edge case for `musttail` analysis.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/musttail-undefined.c`
This is the undefined-callee case: `foo` is declared but never defined. `bar` must diagnose on `[[clang::musttail]] return foo(x);` because the call remains external. It reinforces that PPC `musttail` acceptance depends on knowing the call can be emitted as a valid tail call.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/musttail-weak.c`
This test splits behavior by platform: on Linux, `musttail` to a `weak` function is rejected as an external call; on AIX, `musttail` is rejected outright as unsupported. `func2` is weakly defined in the TU, so the file specifically guards both linkage-sensitive and target-wide diagnostics via `verify=aix`/`verify=linux`.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/musttail.c`
This is the central matrix for PPC `musttail`. `bar` tail-calls local `foo`; Linux is normally accepted, AIX always rejects `musttail`, and `+longcall` on PPC64LE makes the tail call impossible while `+pcrelative-memops` alone does not. The file integrates target features into semantic validation, and the main risk is feature interactions changing tail-call legality.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/powerpc-c99complex.c`
This file checks ABI lowering for `_Complex float`, `_Complex double`, and `_Complex long double` across AIX, PPC64 Linux, PPC64LE Linux, and 32-bit PPC Linux. `foo1`/`foo2`/`foo3` show when complex values are returned directly as `{T,T}` and when 32-bit Linux uses `sret`/`byval`; `foo3` also distinguishes non-128-bit versus `ppc_fp128` long double. It is ABI-focused, so the main risk is silent target-specific calling-convention drift.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/powerpc_types.c`
This is a very small ABI-layout sanity test for PPC BSD SVR4-like targets. The globals `va_list_size`, `long_double_size`, and `double_size` force `sizeof` values into IR, checking `va_list` as 12 bytes and both floating types as 8 bytes. Its integration role is catching target-data-layout regressions cheaply.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc-aggregate-abi.cpp`
This C++ ABI test covers single-float aggregates, empty members, `[[no_unique_address]]`, and base-class cases on PPC64 big- and little-endian Linux. The `pass_*` functions and two pointer call sites verify BE `sret` versus LE scalar/array return classification, especially when empty subobjects should or should not affect “float-like” status. The main risk is subtle aggregate classification drift from empty-object or endianness handling.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc-amo-header.c`
This file validates header-level `<amo.h>` wrappers against PPC atomic-memory-operation intrinsics on pwr9. The important symbols are the `amo_lwat_*`, `amo_ldat_*`, `amo_stwat_*`, and `amo_stdat_*` families, each checked for the right intrinsic and selector integer for add/xor/or/and/max/min/swap, signed and unsigned, 32- and 64-bit. Its integration role is binding C header APIs to backend intrinsics; selector mismatches are the main risk.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc-dmf-mma-builtin-err.c`
This is a feature-gating negative test for future/DMF MMA builtins. `test_mma` uses `__dmr2048`, `__dmr1024`, `__vector_pair`, and many `__builtin_mma_*`/`__builtin_dm*` routines under `target("no-mma")`, and the checks distinguish builtins needing `mma,paired-vector-memops` from those additionally requiring `isa-future-instructions`. It integrates target attributes with builtin availability; the risk is per-builtin feature strings getting out of sync.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc-dmf-paired-vec-memops-builtin-err.c`
This is a narrower negative gate for DMF paired-vector-memops builtins under `target("no-paired-vector-memops")`. The tested symbols are the `dmxvi8gerx4*` and `pmdmxvi8gerx4*` builtins, all of which must emit `mma,paired-vector-memops` diagnostics. Its role is ensuring paired-vector-memops remains a separately enforced feature, not implicitly absorbed elsewhere.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc-dmf-types.c`
This autogenerated file exhaustively pins Clang’s representation of `__dmr2048` and `__dmr1024` as `<2048 x i1>` and `<1024 x i1>` with 256- and 128-byte alignment. The `test_*` functions cover copies, casts from `int *`, const and array arguments, pointer returns, and `sizeof`/`alignof`, so it documents both layout and pointer arithmetic rules. The main study note is that these are opaque machine-facing types, so small frontend representation changes will invalidate many consumers.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc-emmintrin.c`
This is a very large header-lowering harness for `<emmintrin.h>` on PPC8/P10, BE/LE, Linux and AIX. The many `test_*` functions cover SSE2 arithmetic, compares, conversions, loads/stores, logic, shuffles, masks, fences, streams, and undefined values, while global constants like `_mm_movemask_pd.__perm_mask` and the shuffle selector tables pin endian-specific header implementation details. Integration is through Altivec/VSX intrinsics, inline asm, and PPC-specific helper builtins; the main risk is high maintenance from endian/CPU-sensitive IR exactness.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc-full-reg-names.c`
This is a driver-option forwarding test rather than a codegen test. It checks that `-mregnames` appears in `clang -###` output and `-mno-regnames` suppresses it for `powerpc64le-unknown-linux-gnu -mcpu=pwr8`. The only real integration point is clang driver argument plumbing.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc-mm-malloc-le.c`
This native-only test validates the inline implementation of `<mm_malloc.h>` on PPC64LE Linux. `test_mm_malloc` causes `_mm_malloc` and `_mm_free` helpers to be emitted, and the checks pin the `posix_memalign` call, minimum 16-byte alignment logic, null-on-failure path, and `free` call. The study note is that this depends on native host libc headers, so it is intentionally not cross-compiled.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc-mm-malloc.c`
This is the big-endian/Linux+AIX companion to the LE `_mm_malloc` test. It checks the same helper structure and behavior from `<mm_malloc.h>`, including alignment normalization, `posix_memalign`, and `_mm_free` lowering to `free`. The risk profile matches the LE file: native-header dependence and fragility to header implementation refactors.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc-mma-types.c`
This autogenerated type-layout test covers `__vector_quad` and `__vector_pair` across pwr8/pwr9/pwr10. The visible IR checks show them lowering to `<512 x i1>` and `<256 x i1>` with 64- and 32-byte alignment, and the `test*` functions cover copies, typedefs, const/array args, pointer returns, and `sizeof`/`alignof`. Its integration role is documenting the frontend ABI surface for MMA-visible opaque types; changes here would ripple through builtin headers and inline wrappers.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc-mmintrin.c`
This is the MMX compatibility-header test for `<mmintrin.h>` on PPC8/P9, multiple OSes, and both endiannesses. The `test_*` and `_m_*` alias functions cover arithmetic, comparisons, conversions, logic, multiply, packs, set/set1/setzero, shifts, subtractions, and unpacking, sometimes using scalar fallback IR and sometimes Altivec vector operations depending on CPU level. It integrates x86 MMX APIs onto PPC header emulation, with the main risks being CPU-version split behavior and alias coverage drift.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc-p10-mma-builtin-err.c`
This is a minimal negative feature-gating test for P10 MMA builtins. Under `target("no-mma")`, `test_mma` uses `__builtin_mma_xxmtacc` and `__builtin_mma_pmxvf64ger`, and both must complain that `mma,paired-vector-memops` are required. Its role is guarding precise diagnostic requirements for a small but important builtin subset.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc-p10-paired-vec-memops-builtin-err.c`
This negative test disables only `paired-vector-memops` and then exercises both paired VSX builtins and MMA builtins. The important symbols are `__builtin_vsx_assemble_pair`, `__builtin_vsx_disassemble_pair`, `__builtin_vsx_lxvp`, `__builtin_vsx_stxvp`, `__builtin_mma_xxmtacc`, and `__builtin_mma_pmxvf64ger`; all must emit the right feature errors. It ties paired-vector memory ops and MMA together at the diagnostic layer.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc-pmmintrin.c`
This file validates `<pmmintrin.h>` SSE3-on-PPC lowering. `test_pmmintrin` covers addsub, horizontal add/sub, `_mm_lddqu_si128`, duplicated loads, and move-dup shuffles, checking that header implementations map to Altivec/VSX operations such as `vec_merge*`, `vec_add/sub`, `vec_vsx_ld`, and `_mm_shuffle_pd`. The main risk is endian-sensitive shuffle/merge behavior hidden behind simple SSE3 APIs.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc-sfvarargs.c`
This is a targeted varargs ABI test for `double` under soft-float and e500 hard-float modes, across both endiannesses. The source is tiny (`va_start`, `va_arg(ap, double)`, `va_end`), and the checks focus on register-count adjustment/alignment in emitted IR (`+1`, round to even, multiply by 4). Its integration role is guarding a narrow ABI path that historically breaks under special float ABIs.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc-signbit.c`
This is a focused builtin lowering test for `__builtin_signbitl` on PPC `long double`. `test` takes `ppc_fp128`, and the checks show Clang extracting the high sign information by truncating to `i64`, comparing against zero, and zero-extending to `i32`. It guards frontend/codegen knowledge of PPC long-double layout, not library behavior.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc-smmintrin.c`
This is the large SSE4.1 compatibility test for `<smmintrin.h>` on PPC8 and P10. The `test_*` functions cover extract/insert, blend/blendv, sign- and zero-extension converts, min/max/minpos, rounding with FPSCR manipulation, `ptest`-style helpers, 64-bit comparisons, integer multiply, packus, and transitive inclusion of SSSE3; P10 also has specialized `vec_blendv` coverage. It integrates many header algorithms with Altivec/VSX and PPC floating-state intrinsics, so the main risks are feature-sensitive fast paths and exact rounding-state restoration.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc-tmmintrin.c`
This file covers SSSE3 compatibility lowering from `<tmmintrin.h>`. The important operations are abs, alignr, horizontal add/sub with and without saturation, byte shuffle, sign, `maddubs`, and `mulhrs`, implemented through `vec_perm`, `vec_sld`, `vec_slo/sro`, `vec_add/sub/subs`, unpacks, and pack operations; MMX forms extract the low 64 bits. The main study note is that many operations are emulated compositions rather than single instructions, making endian-sensitive permute masks the key risk.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc-varargs-struct.c`
This is a detailed varargs ABI test for aggregate and scalar extraction. `testva` reads `struct x`, `int`, and on PPC64 `__int128_t`, with checks showing when `va_arg` pulls from the register-save area versus overflow area, how overflow pointers are aligned/masked, and that aggregates are materialized via `llvm.memcpy`. It integrates directly with `va_list` layout and PPC calling convention rules; the main risk is subtle ABI drift affecting only certain type classes.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc-vector-compare.cpp`
This C++ codegen test checks that `operator==` on Altivec/VSX vector types returns a scalar `bool` via PPC predicate intrinsics. `test1` covers `vector unsigned short`, while `test2` covers `vector unsigned long`, `vector long`, `vector unsigned long long`, `vector long long`, and `vector double`, expecting `vcmpequh.p`, `vcmpequd.p`, and `xvcmpeqdp.p`. Its integration role is frontend operator lowering for vector comparisons, with the main risk being confusion between vector-mask and scalar-predicate semantics.
