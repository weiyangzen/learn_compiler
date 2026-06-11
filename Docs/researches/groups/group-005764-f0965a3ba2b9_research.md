## `sources/llvm-project/clang/test/CodeGen/complex-convert.c`
- Purpose: exhaustive CodeGen coverage for conversions between scalar integer types and complex integer types, including assignment and binary `+` promotion paths across `signed char`/`unsigned char` and `signed/unsigned long long`.
- Important symbols/configuration: single driver function `foo(...)`; `FileCheck` captures target-dependent bit widths/alignment via `CHSIZE`, `LLSIZE`, `CHALIGN`, `LLALIGN`, and arithmetic promotion width `ARSIZE`; final regression `pr44624` checks a former crash on casting global `_Complex int a` to `_Complex double`.
- Dependencies/integration/risk/study notes: depends on `%clang_cc1 -emit-llvm` and stable LLVM IR shape for complex layout `{T,T}`, `getelementptr`, `sext`/`zext`/`trunc`, and real-part-only scalar extraction; risk is brittleness because the test encodes many exact instruction sequences, but that is intentional for ABI/codegen locking.

## `sources/llvm-project/clang/test/CodeGen/complex-indirect.c`
- Purpose: regression test for indirect passing of `__complex__ char` through a dereference in a call expression, specifically avoiding old crashes and unwanted byval lowering.
- Important symbols/configuration: declaration `void a(..., __complex__ char);`, wrapper `void b(__complex__ char *y) { a(..., *y); }`, triple `x86_64-apple-darwin10`.
- Dependencies/integration/risk/study notes: checks Clang lowers the final argument as `i16` instead of a byval aggregate, leaving alignment enforcement to the backend; tightly coupled to calling-convention lowering for tiny complex integer types.

## `sources/llvm-project/clang/test/CodeGen/complex-init-list.c`
- Purpose: validates Clang’s extension allowing component-wise initialization of complex numbers with initializer lists.
- Important symbols/configuration: global `_Complex float x = { 1.0f, 1.0f/0.0f };`, functions `f` and `f2` covering local init and compound-literal return; checks `{ float, float }` storage and `+inf` folding.
- Dependencies/integration/risk/study notes: integrates parser/semantic extension with CodeGen lowering to pair storage or vector return; useful study case for how Clang represents complex aggregates in globals and locals.

## `sources/llvm-project/clang/test/CodeGen/complex-libcalls-2.c`
- Purpose: ensures `conj*` complex library calls are recognized as builtin-able and reduced to imaginary-part negation instead of emitting actual libcalls.
- Important symbols/configuration: prototypes `conjf`, `conj`, `conjl`; tests `test_conjf`, `test_conj`, `test_conjl`; run lines cover default and `-fmath-errno`.
- Dependencies/integration/risk/study notes: depends on builtin folding in CodeGen independent of errno mode; study note: unlike many complex functions, conjugation is purely structural and should compile to `fneg` on the imaginary lane.

## `sources/llvm-project/clang/test/CodeGen/complex-libcalls.c`
- Purpose: verifies declaration signatures and LLVM function attributes for a broad set of complex math library calls under normal mode and `-fmath-errno`.
- Important symbols/configuration: one sink function `foo(float f)` triggers declarations for `cabs*`, trig/hyperbolic/log/pow/proj families, plus checks that `cimag`, `creal`, and `conj` are handled without external calls; attribute groups distinguish `READNONE`, `NOT_READNONE`, and `WILLRETURN_NOT_READNONE`.
- Dependencies/integration/risk/study notes: tests integration between builtin classification, target ABI lowering for `float`/`double`/`long double complex`, and errno semantics; notable ABI detail is `long double complex` passed by `byval({ x86_fp80, x86_fp80 }) align 16`; risk is sensitivity to attribute policy changes.

## `sources/llvm-project/clang/test/CodeGen/complex-math-mixed.c`
- Purpose: checks mixed arithmetic between floating complex values and `int`, especially that addition/subtraction/multiplication use scalar promotion to the real floating type rather than promoting the `int` all the way to complex except where division requires it.
- Important symbols/configuration: functions cover `float _Complex` and `double _Complex` for `+ - * /` in both operand orders; AST check explicitly rejects `FloatingRealToComplex`.
- Dependencies/integration/risk/study notes: integrates semantic conversions with backend lowering; key behavioral split is `complex / int` lowered as lane-wise scalar division, while `int / complex` calls `__divsc3` or `__divdc3`; good study file for “usual arithmetic conversions” with complex operands.

## `sources/llvm-project/clang/test/CodeGen/complex-math.c`
- Purpose: large matrix test for complex arithmetic across scalar/complex combinations, precisions (`float`, `double`, `long double`), comparisons, target ABIs, and fast-math optimizations.
- Important symbols/configuration: many `add_*`, `sub_*`, `mul_*`, `div_*`, `eq_*`, `ne_*`, plus ARM/AArch64/SPIR-specific checks; multiplication expects inline formula with NaN-detection fallback to `__mul*3`; division usually expects `__div*3`, but AArch64 with `-ffast-math -complex-range=improved` expects expanded Smith-style division.
- Dependencies/integration/risk/study notes: this is a core integration test across Clang CodeGen, target ABI classification, compiler-rt/libgcc helper naming (`__mulsc3`, `__muldc3`, `__mulxc3`, `__multc3`, `__div*3`), and LLVM intrinsic use (`llvm.fabs` in improved division); risk is high brittleness but it intentionally documents canonical lowering choices.

## `sources/llvm-project/clang/test/CodeGen/complex-strictfp.c`
- Purpose: validates strict floating-point codegen for complex operations under local FP environment controls, ensuring constrained intrinsics carry AST-derived metadata rather than global defaults.
- Important symbols/configuration: `#pragma float_control(except, on)` and `#pragma STDC FENV_ROUND FE_UPWARD`; globals `g1`, `g2`, `cf`, `D`; tests `test3a`-`test3e`, `t1`, `t2`, `t91`, `t92`.
- Dependencies/integration/risk/study notes: depends on LLVM constrained intrinsics such as `llvm.experimental.constrained.fadd`, `fpext`, `fptrunc`; complex division still goes through `__divdc3`, but surrounding conversions/truncations must be strict; good study file for how strictfp interacts with mixed complex/scalar expressions and conditional promotion.

## `sources/llvm-project/clang/test/CodeGen/complex.c`
- Purpose: broad baseline CodeGen test for complex numbers in C, covering arithmetic, unary operators, extraction, calling conventions, integer complex behavior, compound literals, atomic complex casts, and several historical regressions.
- Important symbols/configuration: `main`, `test2`, `test3`, `test3int`, `t1`-`t9func`, `real_on_scalar_with_type_promotion`, and explicit atomic-complex cast tests; autogenerated `FileCheck` locks exact IR including NaN fallback to `__muldc3` and `__divdc3`.
- Dependencies/integration/risk/study notes: integrates front-end semantics, ABI coercion of complex returns/arguments, integer complex lowering, `_Atomic _Complex` load/store representation, and constant folding; this is effectively a reference map for many complex-language features, but the exact IR expectations make it fragile to refactors.

## `sources/llvm-project/clang/test/CodeGen/complex_Float16.c`
- Purpose: targeted check that `_Complex _Float16` and `__builtin_complex` lower correctly.
- Important symbols/configuration: single function `builtin_complex`; expected return type `<2 x half>` with temporary `{ half, half }` storage.
- Dependencies/integration/risk/study notes: useful ABI note that small complex floating types may be returned as vector values; minimal regression surface, mostly ensuring half-precision complex is not mishandled.

## `sources/llvm-project/clang/test/CodeGen/compound-assign-atomic-bool.c`
- Purpose: ensures compound assignment on `_Atomic _Bool` performs integer-to-bool normalization via compare-with-zero instead of raw truncation.
- Important symbols/configuration: `compund_assign_add` and `compund_assign_minus`; checked operations are `add`/`sub`, then `icmp ne`, then atomic update via `cmpxchg` or `__atomic_compare_exchange`.
- Dependencies/integration/risk/study notes: ties together C boolean semantics and atomic RMW expansion on multiple targets; the misspelling in function names is harmless test-local naming.

## `sources/llvm-project/clang/test/CodeGen/compound-assign-overflow.c`
- Purpose: verifies UBSan emits overflow checks for compound assignments with the correct promoted type/source-location metadata.
- Important symbols/configuration: sanitizer flags enable signed and unsigned overflow recovery; functions `compaddsigned`, `compaddunsigned`, `compdiv`; `#line` directives force deterministic line metadata for `__ubsan_handle_*`.
- Dependencies/integration/risk/study notes: depends on sanitizer instrumentation and accurate source type descriptors (`'int32_t'`, `'uint32_t'`); good study case for how compound ops are sanitized after conversion/promotion.

## `sources/llvm-project/clang/test/CodeGen/compound-literal.c`
- Purpose: exercises compound literal lowering in globals and locals, including scalars, structs, complex numbers, vectors, return-slot construction, and deduplication of global backing storage.
- Important symbols/configuration: globals `MyCLH`, `a`, `b`, `x`, `y`, `compound_array`; functions `f`, `g`, `compareMyCLH`, `compound_array_fn`; run line also covers new constant interpreter.
- Dependencies/integration/risk/study notes: integrates constant evaluation, lifetime/storage selection, memcpy-based struct assignment, aggregate return coercion, and address identity of global compound literals; notable risk area is accidental duplication of constant globals or wrong evaluation slot choice.

## `sources/llvm-project/clang/test/CodeGen/compound-type.c`
- Purpose: tiny regression confirming compound assignments on `unsigned char` use proper promoted arithmetic in IR.
- Important symbols/configuration: globals `a`, `b`; functions `c` (`a <<= b`) and `d` (`a /= b`); run lines grep for `shl i32` and `div i32`.
- Dependencies/integration/risk/study notes: study note is integer promotion: even though operands are `unsigned char`, the arithmetic is emitted on `i32` before narrowing back.

## `sources/llvm-project/clang/test/CodeGen/compound.c`
- Purpose: smoke test for assorted compound operations without `FileCheck`.
- Important symbols/configuration: `test1` covers `A /= B`, pointer decrement, and pointer subtraction; `test2` covers `short += char`; `foo` covers pointer arithmetic through local `stufflen`; `f` tests casting aggregate-to-void.
- Dependencies/integration/risk/study notes: this file relies mostly on “must compile” behavior rather than locked IR; it covers promotion, pointer arithmetic, and aggregate expression disposal in one place.

## `sources/llvm-project/clang/test/CodeGen/conditional-gnu-ext.c`
- Purpose: tests GNU omitted-middle conditional operator `x ?: y`, including scalar, pointer, and `_Complex int` cases, with a side-effect-safety regression.
- Important symbols/configuration: `foo`, `test`, `test1`, `getComplex`, `complx`; `getComplex` increments `count` and aborts on second evaluation to prove the lhs is evaluated once.
- Dependencies/integration/risk/study notes: integration point is GNU extension semantics in CodeGen; the complex case is especially useful because it checks truthiness and result forwarding for aggregate-like scalar pairs.

## `sources/llvm-project/clang/test/CodeGen/conditional.c`
- Purpose: mixed conditional-operator test for scalars, mixed arithmetic types, `void`, pointer compatibility, function pointer decay, and constant-foldable selects.
- Important symbols/configuration: `test1`-`test13`; `FileCheck` focuses on `select` generation in `test10`-`test12` and call emission in `test13`.
- Dependencies/integration/risk/study notes: covers standard conditional conversions plus function designator decay (`test8`) and void-valued branches; good study file for C’s type merging rules in ternaries.

## `sources/llvm-project/clang/test/CodeGen/const-arithmetic.c`
- Purpose: verifies constant pointer arithmetic folding for global initializers involving negative struct-array offsets.
- Important symbols/configuration: extern `g0[]` with element type `{ unsigned char a, b; }`; globals `g1`, `g2` use `g0 + -1` and `g0 - 23`; checks canonical `getelementptr (i8, ptr @g0, i64 -2/-46)`.
- Dependencies/integration/risk/study notes: highlights that constant folding operates in bytes after element-size scaling; useful for studying how typed pointer arithmetic becomes byte GEPs in LLVM IR.

## `sources/llvm-project/clang/test/CodeGen/const-init.c`
- Purpose: very broad constant-initializer coverage file spanning strings, pointer/function decay, complex constants, packed structs/bitfields, pointer-int casts, self-references, vector constants, compound literals, constant arrays, and C/Clang extensions.
- Important symbols/configuration: many globals `a`..`GH84784_inf`, local statics in `g11`-`g31`; run lines also exercise strict FP mode and the new constant interpreter to prove global evaluation is mode-independent.
- Dependencies/integration/risk/study notes: integrates constant evaluator, target data layout, packed layout emission, pointer provenance representation (`ptrtoint`, `inttoptr`), complex constant folding, `__func__`, and self-referential static initialization; this is a key repository study file for “what Clang can materialize as a constant.”

## `sources/llvm-project/clang/test/CodeGen/const-label-addr.c`
- Purpose: checks constant initialization with GNU label addresses and blockaddress arithmetic.
- Important symbols/configuration: `a` stores `&&A` into a static; `b` stores `&&l2 - &&l1` into a static int; requires assertions.
- Dependencies/integration/risk/study notes: depends on LLVM `blockaddress` constants and integer subtraction of label pointers; niche but ABI/tooling-relevant for compilers supporting computed goto extensions.

## `sources/llvm-project/clang/test/CodeGen/const-unordered-compare.c`
- Purpose: ensures unordered floating comparison with NaNs is constant-folded correctly.
- Important symbols/configuration: `nan_ne_check` returns `(__builtin_nanf("") != __builtin_nanf("")) ? 1 : 0`; expected `ret i32 1`.
- Dependencies/integration/risk/study notes: simple constant-folder regression; study note is that `!=` on NaNs is true because unordered compares satisfy inequality.

## `sources/llvm-project/clang/test/CodeGen/constant-comparison.c`
- Purpose: verifies compile-time folding of constant comparisons in global initializers and suppresses spurious warnings/duplicate symbol emission.
- Important symbols/configuration: globals `c1`-`c6` use folded relational/equality expressions; run lines ensure no warnings and only one `@b` in IR.
- Dependencies/integration/risk/study notes: integrates semantic constant evaluation with pointer arithmetic in initializers; useful for checking constant conditions across mixed integer and floating operands.

## `sources/llvm-project/clang/test/CodeGen/constantexpr-fneg.c`
- Purpose: regression for bitcode writing when a simplify-able floating negation constant expression appears in a compound expression.
- Important symbols/configuration: `main` returns `-(*c = &b != a);`; run pipeline emits bitcode then disassembles it.
- Dependencies/integration/risk/study notes: key point is preserving valid IR/bitcode for `fneg` generated from a boolean-to-float path; this is more about serializer robustness than language semantics.

## `sources/llvm-project/clang/test/CodeGen/constexpr-c23-internal-linkage.c`
- Purpose: checks C23 `constexpr` variables are emitted with internal linkage and can back address-taken globals.
- Important symbols/configuration: `constexpr` globals `var_int`, `var_char`, `var_float`; pointer globals `p_i`, `p_c`, `p_f`; `-std=c23`.
- Dependencies/integration/risk/study notes: small but important language-mode test for new C23 storage/linkage rules; relevant to ABI because pointer initializers must reference internal constants correctly.

## `sources/llvm-project/clang/test/CodeGen/constrained-math-builtins.c`
- Purpose: comprehensive coverage of constrained floating-point builtin lowering under strict exception semantics, plus constrained fused multiply-add formation when FP contraction is on.
- Important symbols/configuration: `#pragma float_control(except, on)`; large `foo(...)` exercises dozens of builtins across `float`, `double`, `x86_fp80`, `fp128`, and `_Float16`; `bar` checks constrained `fmuladd`.
- Dependencies/integration/risk/study notes: heavily depends on LLVM experimental constrained intrinsics and correct metadata (`round.tonearest`, `fpexcept.strict`); useful as a catalog of which builtins lower to intrinsics vs ordinary libcalls (`exp10*` stays external).

## `sources/llvm-project/clang/test/CodeGen/construction-vtable-visibility.cpp`
- Purpose: verifies construction vtables for a diamond/virtual inheritance hierarchy inherit hidden visibility under `-fvisibility=hidden`.
- Important symbols/configuration: `Base`, `Parent1`, `Parent2`, `Child`, and `test()` constructing `Child`; checks `_ZTC...` symbols are `linkonce_odr hidden unnamed_addr constant`.
- Dependencies/integration/risk/study notes: C++ ABI visibility test, important for shared-library symbol hygiene; narrow but ABI-sensitive.

## `sources/llvm-project/clang/test/CodeGen/constructor-attribute.c`
- Purpose: tests `constructor`/`destructor` attributes, priority ordering, synthesized init wrappers, and registration strategy differences between plain dtors, `atexit`, and `__cxa_atexit`.
- Important symbols/configuration: functions `A`-`G`, user-defined `__GLOBAL_init_789(int)`, and checks on `@llvm.global_ctors`, absence/presence of `@llvm.global_dtors`, generated `__GLOBAL_init_*` wrappers, and debug info under `-debug-info-kind=line-tables-only`.
- Dependencies/integration/risk/study notes: integrates Clang attribute lowering, target runtime policy flags (`-fregister-global-dtors-with-atexit`, `-fno-use-cxa-atexit`), constructor priority naming, and Mach-O section placement; high-value study file for startup/teardown ABI mechanics.

## `sources/llvm-project/clang/test/CodeGen/convergent-functions.cpp`
- Purpose: checks the `-fconvergent-functions` flag adds LLVM `convergent` to function attributes.
- Important symbols/configuration: single `func(void)`; dual run lines with and without the flag on `i386-pc-win32`.
- Dependencies/integration/risk/study notes: minimal attribute-plumbing test; useful if studying how frontend flags map to IR function attributes.

## `sources/llvm-project/clang/test/CodeGen/convertvector.c`
- Purpose: validates `__builtin_convertvector` lowering for float trunc/extend, fp-int conversions, sign/zero extension, and template use from C++ mode.
- Important symbols/configuration: typedefs for several vector widths; functions `flt_trunc`, `flt_ext`, `flt_tosi`, `flt_toui`, `fltd_toui`, `int_zext`, `int_sext`, `int_tofp`, `uint_tofp`, and templated `int_toT_fp`.
- Dependencies/integration/risk/study notes: ties Clang builtin semantics directly to elementwise LLVM conversion ops (`fptrunc`, `fpext`, `fptosi`, `fptoui`, `zext`, `sext`, `sitofp`, `uitofp`); good reference for vector conversion ABI-neutral lowering.

## `sources/llvm-project/clang/test/CodeGen/count-builtins.c`
- Purpose: ensures count/bit-scan builtins lower to the expected LLVM intrinsics by operand width.
- Important symbols/configuration: globals `leading`, `trailing`, `pop`; functions `test_i16`, `test_i32`, `test_i64`; builtins `__builtin_clz[s][ll]`, `ctz[s][ll]`, `popcount[ll]`.
- Dependencies/integration/risk/study notes: directly covers mapping to `llvm.ctlz`, `llvm.cttz`, and `llvm.ctpop`; note that `test_i64(float P)` intentionally passes a `float`, relying on implicit conversion before builtin lowering.

## `sources/llvm-project/clang/test/CodeGen/coverage-compilation-dir.c`
- Purpose: tests that `-fcoverage-compilation-dir` propagates into emitted coverage mapping data.
- Important symbols/configuration: run script copies the file to a relative path and compiles with `-fprofile-instrument=clang -fcoverage-mapping -fcoverage-compilation-dir=/nonsense`; trivial `f(void)`.
- Dependencies/integration/risk/study notes: integration target is coverage metadata rather than executable semantics; useful if tracing source path normalization in coverage output.

## `sources/llvm-project/clang/test/CodeGen/coverage-target-attr.c`
- Purpose: verifies coverage support functions inherit target-specific attributes when compiling with AArch64 HWASan and tagged globals.
- Important symbols/configuration: checks internal coverage functions `__llvm_gcov_writeout`, `__llvm_gcov_reset`, `__llvm_gcov_init` and `hwasan.module_ctor`; expects `"target-cpu"="generic"` and `"+tagged-globals"`.
- Dependencies/integration/risk/study notes: integrates sanitizer instrumentation and gcov support with target attribute propagation; ABI-relevant because helper functions must be emitted with compatible target features.

## `sources/llvm-project/clang/test/CodeGen/cspgo-instrumentation.c`
- Purpose: pass-manager regression test for context-sensitive PGO (CSPGO) instrumentation and use passes in normal non-LTO compilation.
- Important symbols/configuration: run lines inspect `-fdebug-pass-manager` output for `PGOInstrumentationGenCreateVar`, `PGOInstrumentationGen`, and `PGOInstrumentationUse`; uses merged profdata inputs from test fixtures.
- Dependencies/integration/risk/study notes: no source body is needed because the test is about pipeline construction; useful for studying front-end flag combinations that should trigger one or multiple PGO passes.

## `sources/llvm-project/clang/test/CodeGen/cspgo-instrumentation_lto.c`
- Purpose: analogous CSPGO pass-manager test for full LTO, separating prelink and postlink expectations.
- Important symbols/configuration: prelink compile with `-flto` expects `Use` plus `GenCreateVar` but not `Gen`; postlink IR compile expects `Gen` only; cs-profile mode expects `Use` once prelink and once postlink.
- Dependencies/integration/risk/study notes: integration target is LTO pipeline staging; key study point is that instrumentation generation is deferred until postlink, while profile use may run in both phases depending on profile kind.

## `sources/llvm-project/clang/test/CodeGen/cspgo-instrumentation_thinlto.c`
- Purpose: same CSPGO pipeline validation for ThinLTO, including the case where non-CS profile data should not trigger postlink `PGOInstrumentationUse`.
- Important symbols/configuration: uses `llvm-lto -thinlto` to generate index files, then recompiles IR with `-fthinlto-index`; checks prelink and postlink pass sequences separately.
- Dependencies/integration/risk/study notes: important integration between Clang front-end flags, ThinLTO indexing, and pass-manager behavior; study note: this file documents phase-specific pass ownership more clearly than the non-LTO variant.
