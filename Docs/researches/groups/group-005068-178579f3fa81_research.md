## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/xop-builtins.c`
- Purpose: regression test for XOP builtin lowering across `emit-cir`, CIR-to-LLVM, and direct old codegen (`OGCG`) on `x86_64-apple-darwin` with `+xop`; it runs in both C/C++ and with/without `-fno-signed-char`.
- Important symbols: `_mm_roti_epi{8,16,32,64}` are expected to lower to `cir.vec.splat` + `cir.call_llvm_intrinsic "fshl"` / `llvm.fshl.*`; `_mm_com_epi*` and `_mm_com_epu*` validate signed vs unsigned `cir.vec.cmp` forms and sign-extension of compare masks back into vector integer lanes; immediates `6` and `7` test constant false/all-true paths.
- Dependencies/integration/risk/study notes: depends on `<x86intrin.h>` builtin definitions and stable mapping from XOP compare immediates to predicates; this file is a CIR parity test against existing Clang behavior, and the main risk is predicate/immediate decoding drift, signedness mishandling, or mask materialization differences between CIR and OGCG.

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/xsave-builtins.c`
- Purpose: verifies XSAVE-family builtins on `x86_64-unknown-linux` with `+xsave +xsaveopt +xsavec +xsaves`, checking CIR, LLVM via CIR, and OGCG lowering.
- Important symbols: `__builtin_ia32_xsave*`, `xrstor*`, `xsaveopt*`, `xsavec*`, `xsaves*`, `xrstors*`, `xgetbv`, and `xsetbv`; `test_xsave` is the fully expanded pattern showing 64-bit mask split into upper/lower 32-bit pieces via right shift and truncation before the intrinsic call.
- Dependencies/integration/risk/study notes: integration point is direct lowering to `llvm.x86.*` intrinsics plus correct ABI handling of the mask argument; later tests intentionally only check intrinsic names once the shared lowering pattern is covered, so regressions are most likely in mask splitting, intrinsic selection, or target-feature gating.

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-address-of.cpp`
- Purpose: minimal C++20 test that `__builtin_addressof` on a local object becomes a plain address store under CIR/LLVM/OGCG.
- Important symbols: `Container`, local `a`, pointer `b`; checks `cir.alloca` for record/pointer locals and `cir.store` of `a`’s address into `b`.
- Dependencies/integration/risk/study notes: this is effectively an aliasing/addressability sanity check for builtin lowering in C++; risk is overcomplicating `addressof` or failing record-pointer typing in CIR.

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-bcopy.cpp`
- Purpose: tests `__builtin_bcopy` and `bcopy` call folding to memmove-style IR, including conditional expressions/branches and address-of-pointer cases.
- Important symbols: `foo` checks array decay, bitcasts to `void*`, byte-count computation, and `cir.libc.memmove`; `test_conditional_bcopy` and `another_conditional_bcopy` ensure control flow emits branch-local memmoves without PHIs; `testbcopy` shows library call folding; `testaddressof` combines `__builtin_addressof` with bcopy.
- Dependencies/integration/risk/study notes: depends on CIR libc-memory ops mapping to `llvm.memmove`; the main risk is argument order/size calculation mistakes or CFG formation that introduces unnecessary PHIs and changes semantics.

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-bit-cast.cpp`
- Purpose: C++20 `__builtin_bit_cast` coverage across scalar, aggregate, array, and rvalue cases on AArch64, with explicit comparison between LLVM via CIR and direct LLVM.
- Important symbols: `test_scalar`, `test_aggregate_to_scalar`, `test_aggregate_record`, `test_aggregate_array`, `test_scalar_to_aggregate`, `test_array`, `test_rvalue_aggregate`; CIR uses either pointer bitcasts + loads for scalar-size-compatible cases or `cir.libc.memcpy` for aggregate materialization.
- Dependencies/integration/risk/study notes: integration relies on type-size equality and ABI-sensitive return lowering; the file documents known divergence where CIR and direct LLVM return signatures differ for aggregate returns, so study it as both builtin coverage and a record of outstanding calling-convention work.

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-bit-clz-ctz-target.cpp`
- Purpose: target-sensitive regression test that `__builtin_clz/__builtin_ctz` honor `isCLZForZeroUndef()` differences between AArch64 and x86.
- Important symbols: `test_builtin_ctz`/`clz` check whether CIR emits `poison_zero` and whether LLVM uses `llvm.cttz/ctlz(..., i1 true|false)`; `test_builtin_ctzg_fallback` and `clzg_fallback` show that fallback forms always use poison semantics internally and then select the fallback on zero.
- Dependencies/integration/risk/study notes: depends on target lowering policy, not just builtin syntax; the main regression risk is forgetting to thread target-specific zero semantics through CIR, which would silently change UB/defined-behavior boundaries.

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-bit.cpp`
- Purpose: broad scalar builtin test matrix for bit/count/rotate primitives on x86_64, covering CIR custom ops and the LLVM intrinsics they should map to.
- Important symbols: `cir.clrsb`, `cir.ctz`, `cir.clz`, `cir.ffs`, `cir.parity`, `cir.popcount`, `cir.bitreverse`, `cir.byte_swap`, and `cir.rotate`; the checks show expected LLVM expansions such as `ctlz/cttz/ctpop`, `fshl/fshr`, and explicit `ffs` lowering through `cttz + 1 + zero select`.
- Dependencies/integration/risk/study notes: this file is effectively the builtin-to-CIR opcode catalog for integer bit ops, including `u128` gated on `__SIZEOF_INT128__`; notable risks are type-width mismatches, incorrect sign/zero extension, and CIR-vs-OGCG differences around rotate-amount canonicalization.

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-call.cpp`
- Purpose: mixed builtin-call testbed covering constexpr-foldable builtins, library builtins, assumption builtins, unreachable/trap, and builtin alloca behavior in C++11.
- Important symbols: global constexpr initializers for `__builtin_is_constant_evaluated`, `__builtin_huge_val*`; runtime forms of `__builtin_assume*`, `__builtin_expect*`, `__builtin_unreachable`, `__builtin_trap`, and `__builtin_alloca`; CIR models assumptions explicitly (`cir.assume`, alignment/storage/dereferenceable metadata forms).
- Dependencies/integration/risk/study notes: integration spans constant evaluation, libc call emission, LLVM metadata-bearing `llvm.assume`, and control-flow terminators; study notes include intentional `-O0` passthrough behavior for `expect*` and visible CIR/OGCG divergence in dead code after `trap`/`unreachable`.

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-constant-p.c`
- Purpose: semantic regression suite for `__builtin_constant_p` across expressions, globals, arrays, function pointers, compound literals, and unevaluated side-effecting expressions.
- Important symbols: `cir.is_constant` / `llvm.is.constant.*` appear only when the result is not trivially folded; many cases are expected to fold to literal `0` or `1`, while `test0` and `test6` preserve dynamic evaluation into `llvm.is.constant`.
- Dependencies/integration/risk/study notes: depends on front-end constant-ness classification more than backend lowering; high-value risk areas are accidental evaluation of side-effecting operands (`test11`) and over/under-folding when lvalues, aggregates, or function addresses are involved.

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-fcmp-sse.c`
- Purpose: checks lowering of selected SSE compare builtins that return vector mask values encoded as floating-point vectors.
- Important symbols: `__builtin_ia32_cmpnleps/pd` and `cmpnltps/pd`; CIR computes the positive predicate (`le`/`lt`), negates the integer mask with `cir.not`, then bitcasts back to float/double vectors, while OGCG uses directly inverted unordered predicates (`ugt`/`uge`).
- Dependencies/integration/risk/study notes: depends on precise NaN-sensitive predicate equivalence and bit-pattern mask conventions (`all ones` for true); risk is semantic mismatch if negate-after-ordered-compare is not actually equivalent to the intended SSE unordered/not-less forms.

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-float.c`
- Purpose: covers floating builtins that map to LLVM numeric intrinsics or libc entry points, plus ordered/unordered comparison builtins across float, double, mixed, and `__fp16`.
- Important symbols: `cir.frexp`, `cir.modf`, `cir.call_llvm_intrinsic "powi"`, and `cir.cmp` predicates for `__builtin_isgreater` family; `modff128` is notable because CIR/LLVM call a library function rather than an LLVM intrinsic.
- Dependencies/integration/risk/study notes: integration spans tuple-return intrinsics (`frexp`, `modf`), scalar/vector FP comparisons, and promotion rules (`__fp16` to float, float to double in mixed comparisons); main risks are return-value extraction order, ABI handling of exotic FP types, and incorrect ordered/unordered predicate selection.

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-fpclassify.c`
- Purpose: validates `__builtin_fpclassify` lowering on float inputs into a staged classification decision tree.
- Important symbols: macros `FP_NAN`, `FP_INFINITE`, `FP_ZERO`, `FP_SUBNORMAL`, `FP_NORMAL`; CIR uses repeated `cir.is_fp_class` plus nested ternaries/selects, LLVM via CIR uses `llvm.is.fpclass.f32`, and OGCG shows its older manual decomposition via `fcmp`, `fabs`, and thresholds.
- Dependencies/integration/risk/study notes: this is both semantic coverage and a parity check showing CIR’s more direct use of fpclass intrinsics; risk lies in preserving classification priority order and mask constants, especially distinguishing normal vs subnormal after ruling out zero/nan/inf.

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-inline.c`
- Purpose: tests interaction between builtin recognition and user-provided `extern inline`/`gnu_inline` definitions for libc-like functions.
- Important symbols: inline `memcpy` should synthesize a private internal `memcpy.inline` helper; later shadowing with a full `memmove` definition should suppress any `.inline` clone and call the real function instead.
- Dependencies/integration/risk/study notes: integration point is symbol management around builtin declarations vs user definitions; the file documents a current CIR-vs-OGCG difference for `test_shadowed_memmove` because CIR has not yet implemented `nobuiltin` handling.

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-isfpclass.c`
- Purpose: direct tests for `__builtin_isinf`, `isfinite`, `isnormal`, `issubnormal`, `iszero`, `issignaling`, and generic `__builtin_isfpclass`.
- Important symbols: CIR’s `cir.is_fp_class` categories (`fcInf`, `fcFinite`, `fcNormal`, `fcSubnormal`, `fcZero`, `fcSNan`, `fcNan`) and the corresponding numeric masks passed to `llvm.is.fpclass.*`; includes half, float, double, long double, and `_Float16`.
- Dependencies/integration/risk/study notes: integration relies on correct category-to-mask mapping and type-specific intrinsic selection; the commented-out strict-FENV and vector cases show current unsupported/unfinished surface area.

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-isinf-sign.c`
- Purpose: tests `__builtin_isinf_sign`, which returns `-1`, `0`, or `1` depending on infinity and sign.
- Important symbols: CIR sequence is `cir.is_fp_class fcInf` + `cir.signbit` + nested `cir.select`; LLVM via CIR uses `llvm.is.fpclass.f32` and sign extraction via bitcast-to-`i32`, while OGCG still derives infinity through `fabs == inf`.
- Dependencies/integration/risk/study notes: integration combines classification and sign extraction rather than a single intrinsic; risk is incorrect sign handling for infinities or accidental classification of NaNs/non-infinite values.

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-memchr.c`
- Purpose: ensures `__builtin_char_memchr` and generic `__builtin_memchr` lower to libc `memchr` calls.
- Important symbols: `test_char_memchr` uses constant pattern `123` and size `32`; CIR emits `cir.libc.memchr`, LLVM calls `@memchr`.
- Dependencies/integration/risk/study notes: this is a thin builtin-to-libcall bridge test; the main thing to watch is correct integer-width handling for the pattern and length parameters and pointer constness decay.

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-new-delete.cpp`
- Purpose: checks builtin forms of C++ allocation/deallocation operators, including sized delete, and verifies builtin-related attributes survive lowering.
- Important symbols: `__builtin_operator_new`, `__builtin_operator_delete`, mangled callees `_Znwm`, `_ZdlPv`, `_ZdlPvm`; CIR attaches `allocsize` and `builtin`, LLVM/OGCG check attribute groups containing `builtin`.
- Dependencies/integration/risk/study notes: integration is ABI-sensitive because these are ordinary operator calls with special builtin provenance; risk is dropping builtin attributes or selecting the wrong delete overload.

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-object-size.c`
- Purpose: large semantic suite for `__builtin_object_size` in C, mixing compile-time-known objects, unknown pointers, flexible array members, incomplete types, nested aggregates, and pointer arithmetic.
- Important symbols: CIR either folds to constants or emits `cir.objsize` with `max/min` and `nullunknown` modes corresponding to builtin kinds `0..3`; many tests show how kind changes switch between whole-object and subobject minima.
- Dependencies/integration/risk/study notes: this is a core front-end analysis test rather than a backend one; the major risks are subtle size-mode mistakes, off-by-one reasoning around subobjects/out-of-bounds pointers, and unsupported constructs explicitly called out as NYI (for example some void-pointer arithmetic cases).

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-object-size.cpp`
- Purpose: C++-specific `__builtin_object_size` coverage, mainly around inheritance and base-subobject casts.
- Important symbols: `test1` exercises object-size reasoning across `C`, `(A*)&c`, `(B*)&c`, and corresponding `char*` casts; `test2` covers array-of-derived objects and object sizes seen through an inherited base with some `DerivedToBase` cases marked NYI.
- Dependencies/integration/risk/study notes: integration depends on C++ layout/cast semantics, not just raw offsets; the study value is in seeing where CIR already folds exact sizes and where inheritance-aware cast stripping is still incomplete.

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-offset-of.cpp`
- Purpose: validates compile-time lowering of `__builtin_offsetof` in C++20 for direct fields and nested array-element/member paths.
- Important symbols: `Struct`, `StructWithArray`; expected constants are materialized into locals (`0/4/8/16` and `0/124/248/376`), so the test implicitly checks layout computation and nested indexing arithmetic.
- Dependencies/integration/risk/study notes: fully front-end constant-folding; risks are struct layout/packing assumptions or incorrect path offset accumulation through multi-dimensional arrays.

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-prefetch.c`
- Purpose: tests `__builtin_prefetch` lowering variants for default/read/write/locality arguments.
- Important symbols: CIR emits `cir.prefetch read|write locality(n)`, LLVM uses `llvm.prefetch.p0(ptr, rw, locality, cachetype)` with cache type fixed to `1`.
- Dependencies/integration/risk/study notes: small but important mapping test because defaults are semantic (`rw=0`, `locality=3`); the main regression risk is misordered constant arguments or lost defaults.

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-printf.cpp`
- Purpose: checks that `__builtin_printf` becomes ordinary variadic `printf` calls and that format literals are emitted as globals.
- Important symbols: private globals `@.str` and `@.str.1`, `cir.get_global` + array-to-pointer decay, and three call shapes: null format, single `%s`, and `%s %d\n`.
- Dependencies/integration/risk/study notes: integration covers string-literal materialization and varargs call construction; risk is mostly in pointer decay and preserving `noundef`/variadic calling structure.

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-rotate.c`
- Purpose: AArch64-side rotate builtin coverage for constant and variable rotate amounts, both left and right, across several integer widths and signed/unsigned source types.
- Important symbols: CIR `cir.rotate left/right`, LLVM `llvm.fshl/fshr.*`; the simple `f()` case proves literal `1` survives as a constant rotate amount.
- Dependencies/integration/risk/study notes: unlike some x86 tests, this file expects direct intrinsic calls without explicit modulus canonicalization in the checked output; risk is width/sign normalization issues when source parameter types are signed but the rotate op is conceptually unsigned-width based.

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-setjmp-longjmp.c`
- Purpose: tests builtin SjLj exception-style lowering for `__builtin_setjmp` and `__builtin_longjmp` under `-O2`.
- Important symbols: `cir.frame_address`, `cir.stacksave`, `cir.ptr_stride`, `cir.eh.setjmp`, `cir.eh.longjmp`, and terminal `cir.unreachable`; LLVM counterparts are `llvm.frameaddress`, `llvm.stacksave`, and `llvm.eh.sjlj.{setjmp,longjmp}`.
- Dependencies/integration/risk/study notes: integration is ABI/runtime-sensitive because the environment layout is manually populated before the SjLj intrinsic call; risk is extremely high for offset/layout mistakes or forgetting the post-longjmp `unreachable`.

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-signbit.c`
- Purpose: validates `__builtin_signbit` over representative double values: signed zero, finite numbers, NaNs, and infinities.
- Important symbols: CIR uses `cir.signbit` and boolean-to-int cast; LLVM checks the implementation strategy of bitcasting the double to `i64` and testing the sign bit with `icmp slt`.
- Dependencies/integration/risk/study notes: this is a pure semantic bit-pattern test; study it for confirmation that signbit is defined over NaNs and signed zero, not just ordinary ordered numeric values.

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-structured-binding-size.cpp`
- Purpose: checks compile-time evaluation of `__builtin_structured_binding_size` for a simple aggregate type.
- Important symbols: `struct S { int a; double b; char c; }` and constant result `3` stored/returned.
- Dependencies/integration/risk/study notes: front-end-only trait-style builtin; risk is mainly incorrect counting rules if bindings for fields vs base classes ever diverge.

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-trivally-copyable.cpp`
- Purpose: verifies `__is_trivially_copyable` constant-folding in both value and boolean-control-flow contexts.
- Important symbols: global `g`, `store_trivially_copyable_result`, and `test_trivially_copyable_as_bool`; CIR materializes `true`/`false` constants and a dead `if` branch, while OGCG folds all the way to `ret i32 0`.
- Dependencies/integration/risk/study notes: this is a type-trait lowering test; note the filename typo (`trivally`) is in the path itself, and the main risk is inconsistent constant-folding between CIR and direct codegen.

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-types-compatible.c`
- Purpose: tests GNU C `__builtin_types_compatible_p` folding and conversion into regular integer/bool control flow.
- Important symbols: `store_types_compatible_result` stores literal `1` for `int` vs `const int`; `test_convert_bool_to_int` shows CIR’s `int_to_bool`, `cir.not`, and conditional return structure.
- Dependencies/integration/risk/study notes: entirely front-end type-system driven; study it as the C analogue of trait builtins, with risk concentrated in qualifier-stripping rules and value-category conversion around folded boolean constants.

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-undef-rvalue.cpp`
- Purpose: negative-path test for an unimplemented builtin (`__builtin_reduce_or`) ensuring CIR/LLVM still produce an undef rvalue after emitting a diagnostic.
- Important symbols: `expected-error` annotation, `cir.const #cir.undef : !s32i`, and LLVM store/return of `undef`.
- Dependencies/integration/risk/study notes: this is a failure-mode contract test; important because unimplemented builtin lowering must remain diagnosable without crashing the pipeline or fabricating a valid value.

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtins-elementwise.c`
- Purpose: large AArch64 test matrix for `__builtin_elementwise_*` math/bit builtins on scalars and vectors.
- Important symbols: unary math (`abs/acos/asin/atan/exp/exp2/log/log2/log10/cos/floor/round/rint/nearbyint/sin/sqrt/tan/trunc`), binary `atan2`, and funnel shifts `fshl/fshr`; CIR maps them to dedicated ops or `cir.call_llvm_intrinsic`, LLVM checks the exact scalar/vector intrinsic names.
- Dependencies/integration/risk/study notes: this file is the main elementwise builtin coverage surface, depending on vector type support and correct overload resolution across scalar/vector integer and FP types; risk is mostly in width/type selection, especially for signed integer `abs` and vector funnel-shift forms.
