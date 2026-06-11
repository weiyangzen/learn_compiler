## `sources/llvm-project/clang/test/CIR/CodeGen/binassign.c`
- Purpose: regression coverage for simple assignment lowering in C23 across three pipelines: CIR text (`-emit-cir`), CIR-to-LLVM (`-emit-llvm -fclangir`), and legacy Clang LLVM (`OGCG`).
- Important symbols/config: `binary_assign`, `binary_assign_struct`, `ignore_result_assign`; globals `gs`, `gsv`; `struct S` vs `struct SV` checks `cir.copy` and volatile memcpy behavior. `-Wno-unused-value` is needed for discarded assignment expressions.
- Dependencies/integration: depends on CIR ops such as `cir.alloca`, `cir.store`, `cir.copy`, `cir.cast ptr_to_bool`, `cir.if`, and LLVM lowering to `alloca`, `store`, `llvm.memcpy`, `icmp`. This is a direct CodeGen contract test for scalar, aggregate, volatile, array-index, and assignment-in-condition handling.
- Risks/study notes: good file to study result-value preservation vs ignored assignment results. Volatile struct assignment is the main semantic edge: CIR marks `cir.copy ... volatile`, LLVM expects `memcpy(..., i1 true)`.

## `sources/llvm-project/clang/test/CIR/CodeGen/binop.c`
- Purpose: narrow C test for logical `&&` result typing and implicit cast insertion.
- Important symbols/config: `conditionalResultIimplicitCast(int,int,float)` checks `cir.ternary` producing `!cir.bool`, then `bool_to_int`, then optionally `int_to_float`.
- Dependencies/integration: validates consistency between CIR casts and LLVM `zext`/`sitofp` in both CIR and legacy pipelines.
- Risks/study notes: catches a common lowering bug where logical operators are treated as already-typed integers/floats instead of C’s boolean result followed by implicit conversions.

## `sources/llvm-project/clang/test/CIR/CodeGen/binop.cpp`
- Purpose: broad C++ binary-operator lowering coverage for arithmetic, bitwise, shift, logical-short-circuit, and comparison-driven boolean expressions.
- Important symbols/config: `b0`, `testFloatingPointBinOps`, `signed_shift`, `unsigned_shift`, `zext_shift_example`, `sext_shift_example`, `long_shift_example`, `b1`, `b3`. CIR checks opcode selection (`cir.mul/div/rem/add/sub/and/xor/or`, `cir.shift`, `cir.ternary`, `cir.cmp`) and integral extension before shifts.
- Dependencies/integration: ties CIR integer signedness to LLVM `ashr` vs `lshr`, small-type promotions to `zext`/`sext`, and short-circuit lowering to CFG+phi in LLVM. Also exercises C++ name mangling in all labels.
- Risks/study notes: best study file for how CIR preserves source-level type intent while LLVM normalizes to integer widths and branch-based short-circuit control flow. The `long long` shift case is especially ABI-relevant because LLVM widens the shift count to the data width.

## `sources/llvm-project/clang/test/CIR/CodeGen/bitfield-assignment-loc.c`
- Purpose: verifies debug/source location attachment for bitfield assignment in CIR.
- Important symbols/config: `struct C { int c : 8; }`, `foo`, and the `cir.set_bitfield ... loc(...)` check with fused begin/end source locations.
- Dependencies/integration: depends on `-Wno-bitfield-constant-conversion` so the out-of-range `800` assignment still reaches codegen.
- Risks/study notes: narrowly guards location fidelity rather than semantics; useful when studying MLIR/CIR location fusion for compound lvalue operations.

## `sources/llvm-project/clang/test/CIR/CodeGen/bitfield-union.c`
- Purpose: exercises union layout and union bitfield store lowering.
- Important symbols/config: unions `demo` and `zero_bit`; globals `d`, `z`; function `f`; CIR record types plus `#cir.bitfield_info` for `y` and `z`.
- Dependencies/integration: checks CIR member access to union fields and lowering of `cir.set_bitfield` to byte-level masking/or in LLVM. Also confirms zero-width bitfield in a union does not change overall LLVM storage type here (`{ i32 }`).
- Risks/study notes: union bitfields are sensitive to storage type and offset computation. This file is concise evidence that CIR models bitfield storage separately from the nominal field types.

## `sources/llvm-project/clang/test/CIR/CodeGen/bitfields.c`
- Purpose: main C bitfield coverage file for layout, signed/unsigned extraction, stores, volatile accesses, unary/binop updates, and aggregate shapes.
- Important symbols/config: record-layout checks for `A`, `D`, `S`, `T`, `U`, `Clip`; accessors `load_field`, `load_field_unsigned`; mutators `store_field`, `store_bitfield_to_bitfield`, `get_volatile`, `set_volatile`, `unOp`, `binOp`; many `#bfi_*` metadata references.
- Dependencies/integration: validates CIR `get_member`, `get_bitfield`, `set_bitfield` against LLVM shift/mask/trunc/zext/sext patterns and volatile load/store emission. Also covers packed/padded record layout in CIR vs LLVM structural types.
- Risks/study notes: this is the central study file for CIR bitfield semantics. Volatile bitfields and read-modify-write updates are the most regression-prone paths because they combine layout, sign extension, masking, and memory ordering rules.

## `sources/llvm-project/clang/test/CIR/CodeGen/bitfields.cpp`
- Purpose: C++ counterpart of basic bitfield read/write coverage, with mangled names and chained assignment behavior.
- Important symbols/config: `S`, `T`, `def`, `load_field`, `store_field`, `store_bitfield_to_bitfield`; same `!rec_S`, `#bfi_c` style checks as C version.
- Dependencies/integration: ensures CIR C++ frontend feeds the same bitfield machinery as C, while preserving C++ ABI/mangling.
- Risks/study notes: smaller than `bitfields.c`; useful to isolate C++-specific path differences, especially assignment return values in `s->a = s->b = 3`.

## `sources/llvm-project/clang/test/CIR/CodeGen/bitfields_be.c`
- Purpose: big-endian bitfield layout and masking regression test on `aarch64_be`.
- Important symbols/config: `struct S { int a:4; int b:11; int c:17; }`, `init`, `load`; triple is `aarch64_be-unknown-linux-gnu`.
- Dependencies/integration: checks that CIR still uses abstract `get_bitfield`/`set_bitfield`, while LLVM masks/shifts differ from little-endian expectations. This is important target-specific lowering coverage.
- Risks/study notes: endian-sensitive tests are high value because layout bugs often pass on x86. Compare `and/or` constants here against little-endian files to see which responsibility belongs to data layout vs generic bitfield logic.

## `sources/llvm-project/clang/test/CIR/CodeGen/bitint.c`
- Purpose: validates `_BitInt` type representation, alignment, globals, and calling convention distinctions from ordinary integers like `__int128`.
- Important symbols/config: CIR aliases such as `!s32i_bitint`, `!s128i_bitint`, `!s256i_bitint`; globals `bitint128_var`, `int128_var`, `bitint254_var`, `bitint257_var`; functions taking 32/128/254/257-bit values.
- Dependencies/integration: compares CIR type spelling with LLVM IR choices and legacy ABI lowering, especially by-value vs byval-pointer passing for large odd-width integers in OGCG.
- Risks/study notes: ABI behavior is the key topic. The file shows a visible divergence: CIR/LLVM pipeline can represent `i254/i257` directly, while OGCG falls back to padded/byval forms for some widths.

## `sources/llvm-project/clang/test/CIR/CodeGen/bool-bitfield.cpp`
- Purpose: regression coverage for `bool` bitfields and mixed bool/int bitfield behavior in C++.
- Important symbols/config: `struct B` with `flag`/`other`, `struct M` with `bool b:1` and `int n:7`; functions cover store, used store, load, compound `|=`, copy between bitfields, and non-bool bitfield access.
- Dependencies/integration: checks CIR `cir.get_bitfield`/`cir.set_bitfield` with `!cir.bool` payloads and explicit `bool_to_int`/`int_to_bool` only where compound operations require them. LLVM checks byte masking and truncation.
- Risks/study notes: useful for verifying that bool bitfields do not accidentally route through generic integer semantics except when required. `load_int_bitfield` and `store_int_bitfield` explicitly guard against spurious bool casts.

## `sources/llvm-project/clang/test/CIR/CodeGen/builtin-call.cpp`
- Purpose: tests builtin-related global initialization and inline builtin wrapper calls in C++.
- Important symbols/config: global `parsed = strtod(str, nullptr)` and `v = memcpy(nullptr, nullptr, 1)`; checks both pre-lowering CIR ctor form and lowered `__cxx_global_var_init*` functions.
- Dependencies/integration: exercises global-init lowering, builtin/external function references, null pointer constants, and CIR call emission inside synthesized init functions. `memcpy.inline` demonstrates inline wrapper preservation around `__builtin_memcpy`.
- Risks/study notes: notable for showing two stages of CIR: before lowering-prep and after. Good reference for how constant-looking globals that need runtime calls are split into zero-initialized storage plus init functions.

## `sources/llvm-project/clang/test/CIR/CodeGen/builtin-invoke-varargs-member.cpp`
- Purpose: validates `__builtin_invoke` on a pointer-to-member-function with varargs.
- Important symbols/config: `S::foo(int, ...)`, `invoke(S&, int (S::*)(int,...))`, `test()` passing `nullptr`.
- Dependencies/integration: checks CIR function-pointer type formation with varargs and indirect call emission; LLVM/OGCG expect a direct indirect-call signature `(ptr, i32, ...)`.
- Risks/study notes: narrow ABI-sensitive case. Pointer-to-member plus varargs is a useful stress point for type lowering and call formation.

## `sources/llvm-project/clang/test/CIR/CodeGen/builtin-verbose-trap.cpp`
- Purpose: ensures `__builtin_verbose_trap` lowers to plain trap operations, ignoring message strings in observable IR here.
- Important symbols/config: `test_basic`, `test_multiple(bool)`; CIR expects `cir.trap`, LLVM/OGCG expect `llvm.trap`.
- Dependencies/integration: minimal builtin lowering coverage with C++20 enabled.
- Risks/study notes: the key invariant is that multiple source trap sites remain distinct trap ops/calls; no visible metadata for category/reason is asserted in this file.

## `sources/llvm-project/clang/test/CIR/CodeGen/builtins-x86.c`
- Purpose: large target-builtin coverage file for x86 fences, cache ops, vector comparisons, reciprocal/rsqrt intrinsics, AVX512 FP16/BF16 intrinsics, `__builtin_convertvector`, and `__builtin_bzero`.
- Important symbols/config: target features `+avx512fp16 +avx512bf16 +avx512vl`; vector typedefs `v4f`, `v4i`, `v2d`, `v32h`, `v8bf`; many `test_*` functions map directly to `cir.call_llvm_intrinsic`, `cir.vec.cmp`, or `cir.libc.memset`.
- Dependencies/integration: strong dependence on target-feature gating and LLVM intrinsic names. CIR either preserves an abstract vector op (`cir.vec.cmp`, `cir.cast`) or names the exact LLVM intrinsic.
- Risks/study notes: this file is both semantic and ABI/tooling relevant because vector types and target features affect IR signatures. `test_cmpordps` is especially instructive: CIR expresses it as unordered compare plus `cir.not`, while OGCG uses `fcmp ord`.

## `sources/llvm-project/clang/test/CIR/CodeGen/c89-implicit-int.c`
- Purpose: verifies C89 implicit `int` handling for undeclared type specifiers on globals and functions.
- Important symbols/config: global `test = 0;` and `func(void)` returning `0`; `-std=c89`.
- Dependencies/integration: checks CIR defaults to `!s32i` and LLVM to `i32`.
- Risks/study notes: tiny but useful compatibility test; it guards parsing/type lowering rather than complex codegen.

## `sources/llvm-project/clang/test/CIR/CodeGen/call-no-decl.c`
- Purpose: regression test for undeclared-function call typing in GNU89 mode.
- Important symbols/config: `bar` calls declared `foo` and undeclared `printf`; comments reference LLVM issue `#182175`.
- Dependencies/integration: CIR must synthesize `printf` as a variadic function so later calls with different arities remain verifier-safe.
- Risks/study notes: this is about frontend symbol/type recovery more than call lowering. The essential invariant is “no prior declaration => variadic CIR function type.”

## `sources/llvm-project/clang/test/CIR/CodeGen/call-via-class-member-funcptr.cpp`
- Purpose: C++ call lowering through class members that resolve to callable entities.
- Important symbols/config: `F::b()` calling static `A::b(h)` through member `g`; `C::call_indirect` calling through data member reference `inner.indirect_callee_int_ref`.
- Dependencies/integration: exercises CIR `get_member`, loads of function-pointer-like members, and indirect `cir.call` on loaded callee values. Also checks Android/AArch64 C++ ABI triple.
- Risks/study notes: `call_indirect` is the more interesting case because the callable is stored in an object field, not a plain local function pointer.

## `sources/llvm-project/clang/test/CIR/CodeGen/call.c`
- Purpose: C call-lowering coverage for aggregate by-value params/returns, temporary aggregate calls, pure/const call attributes, and atomic function pointer calls.
- Important symbols/config: `f2/f4/f7/f8/f9/f12/f13`; structs `S`, `Big`; attributes `pure` and `const`; `_Atomic(void(*)(void)) fp`.
- Dependencies/integration: compares CIR abstract aggregate calls with LLVM ABI lowering differences, especially OGCG byval/sret behavior for large structs. Also maps CIR `side_effect(pure|const)` to LLVM memory effects attributes.
- Risks/study notes: best single file for studying call ABI divergence between CIR->LLVM and legacy codegen. `f13` is a focused atomic-load-then-call test.

## `sources/llvm-project/clang/test/CIR/CodeGen/call.cpp`
- Purpose: C++ call-lowering coverage for direct calls, return values, pointer arguments, indirect function pointers, varargs, aggregate returns, `noexcept`, trivial destructor calls on scalar temporaries, and template-instantiated callable parameters.
- Important symbols/config: `f2`, `f4`, `f6`, `f7`, `f9`, `f11`, `f12`, `f14`, `f16`, `TakesFunc`, `use_TakesFunc`.
- Dependencies/integration: verifies mangled names, indirect `cir.call`, aggregate-return temporaries, `nothrow` marking for `noexcept`, and template-generated function-pointer parameter types.
- Risks/study notes: `TakesFunc` is a useful study anchor for how a function template receiving a callable reference becomes a loaded function pointer and indirect call in CIR/LLVM.

## `sources/llvm-project/clang/test/CIR/CodeGen/cast-cxx20.cpp`
- Purpose: C++20 cast tests around array references, incomplete array types, and qualification-preserving pointer/reference conversions.
- Important symbols/config: aliases `Arr4Ty`, `ArrNTy`, `CArrNTy`; functions `cast1`-`cast4`; CIR uses pointer `bitcast` between complete/incomplete array pointer types.
- Dependencies/integration: depends on C++20 array static_cast/reference binding semantics, but the observable codegen is mostly pointer storage and bitcasts.
- Risks/study notes: this file is about type-system edge cases, not arithmetic casts. Good reference for how CIR encodes incomplete arrays as length `0` in types.

## `sources/llvm-project/clang/test/CIR/CodeGen/cast-lvalue-conv.cpp`
- Purpose: tests lvalue-path handling of constructor conversion and user-defined conversion operators.
- Important symbols/config: `Source::operator int() const`, `Dest(const Source&)`, `takeDestRef`, `testConstructorConversion`, `testUserDefinedConversion`.
- Dependencies/integration: ensures conversion-related lvalue emission eventually reaches constructor call or conversion operator call rather than mis-lowering as a raw cast.
- Risks/study notes: small but important for C++ cast categories that do not map to primitive IR casts. The file explicitly targets `emitCastLValue` pass-through behavior.

## `sources/llvm-project/clang/test/CIR/CodeGen/cast.c`
- Purpose: C cast coverage for union functional-style casts and GCC assign-from-cast extension.
- Important symbols/config: `union Union`, `toUnion`, `toUnionAssign`, external `getF`.
- Dependencies/integration: shows CIR bitcasting function pointers to exact call signatures, storing scalar payloads into union storage via pointer bitcast, and returning unions by value.
- Risks/study notes: `toUnionAssign` is the ABI-interesting part because it materializes union storage then writes through an integer-typed view.

## `sources/llvm-project/clang/test/CIR/CodeGen/cast.cpp`
- Purpose: broad C++ cast coverage for integral truncation/extension, signedness changes, bool/int/ptr/float casts, vector bitcasts, int-to-ptr, null pointer constants, and user-defined pointer conversion.
- Important symbols/config: `cxxstaticcast_0`, `cStyleCasts_0`, `cptr`, `should_not_cast`, `bitcast`, `f(long)`, `int_cast`, `null_cast`, `B::operator int*`, `test_unser_defined_cast_with_aligned_load`.
- Dependencies/integration: maps CIR cast kinds (`integral`, `bool_to_int`, `int_to_bool`, `ptr_to_bool`, `float_to_bool`, `floating`, `bitcast`, `int_to_ptr`) to LLVM `trunc/zext/sext/icmp/fpext/fptrunc/bitcast/inttoptr`.
- Risks/study notes: this is the main cast-semantics reference. `should_not_cast` is useful because it guards against over-emitting no-op casts.

## `sources/llvm-project/clang/test/CIR/CodeGen/catch-in-loop.cpp`
- Purpose: regression test for try/catch flattening inside a `do-while` loop with a conditional return in the catch block.
- Important symbols/config: `test_catch_in_loop`, `std::bad_alloc`, `may_throw`, `check`; comments mention prior assertion in `flattenCatchHandler`.
- Dependencies/integration: validates CIR exception constructs (`cir.try`, `cir.begin_catch`, `cir.cleanup.scope`, `cir.end_catch`) and LLVM landingpad / `__cxa_begin_catch` / `__cxa_end_catch`.
- Risks/study notes: control-flow shape is the key here, not payload types. Good for studying how nested conditionals inside handlers must still allow structured end-catch lowering.

## `sources/llvm-project/clang/test/CIR/CodeGen/character-literal.c`
- Purpose: verifies constant folding/sign interpretation of character literals assigned to signed and unsigned `char`.
- Important symbols/config: `high_byte_to_signed_char`, `boundary_byte`, `low_byte`, `high_byte_to_unsigned_char`.
- Dependencies/integration: CIR checks exact integer constants like `-1`, `-128`, `255`; LLVM stores the byte pattern directly.
- Risks/study notes: useful reminder that source-level signedness matters in CIR constants even when LLVM memory representation is the same byte.

## `sources/llvm-project/clang/test/CIR/CodeGen/choose-expr.cpp`
- Purpose: checks `__builtin_choose_expr` constant-folding in C++ frontend/codegen.
- Important symbols/config: `choose_expr`, `choose_expr_non_constant`; the selected branch is emitted, the unselected one disappears from IR.
- Dependencies/integration: very light-weight; validates frontend constant-expression selection before CIR/LLVM lowering.
- Risks/study notes: the non-constant operands case is still compile-time-selected because the chooser argument is constant `1`.

## `sources/llvm-project/clang/test/CIR/CodeGen/class.cpp`
- Purpose: class-record representation coverage for incomplete classes, complete classes, inheritance, base access, and empty derived chains.
- Important symbols/config: `IncompleteC`, `CompleteC`, `Base`, `Derived`, `EmptyDerived`, `EmptyDerived2`; globals `p`, `cc`; functions `use`, `use_base`, `use_base_via_pointer`, `use_empty_derived2`.
- Dependencies/integration: CIR introduces explicit record metadata and `cir.base_class_addr`; LLVM/OGCG use GEPs over laid-out class types.
- Risks/study notes: this file is the basic study reference for CIR class type modeling. Incomplete classes are visible only in CIR type metadata, not LLVM structural types.

## `sources/llvm-project/clang/test/CIR/CodeGen/cleanup-automatic-eh.cpp`
- Purpose: exception-enabled cleanup test for a temporary bound to a reference with automatic storage duration.
- Important symbols/config: `Struk`, `mayThrow`, `test_cleanup_with_automatic_storage_duration`; CIR uses `cleanup all`.
- Dependencies/integration: checks constructor call, `cir.cleanup.scope`, destructor in both normal and EH paths, and LLVM `invoke`/landingpad/resume structure.
- Risks/study notes: clear minimal example for “temporary lifetime extends to end of full expression, including unwind path.”

## `sources/llvm-project/clang/test/CIR/CodeGen/cleanup-conditional-eh.cpp`
- Purpose: exception-enabled version of conditional-cleanup tests for ternaries producing temporaries and nested full-expression cleanup scopes.
- Important symbols/config: `S`, `A`, `B`, `T`; functions `test_ternary_temporary`, `test_ternary_both_branches`, `test_return_ternary`, `test_false_positive_conditional`, `test_nested_ewc`.
- Dependencies/integration: validates CIR `cleanup all` plus per-branch cleanup flags, and LLVM/OGCG unwind CFG differences when constructors or method calls can throw.
- Risks/study notes: main topic is conditional destructor activation under EH. The comments explicitly distinguish CIR->LLVM and OGCG structural choices, making this a good comparative study file.

## `sources/llvm-project/clang/test/CIR/CodeGen/cleanup-conditional-with-wrapper-eh.cpp`
- Purpose: EH-enabled regression suite for harder conditional cleanup cases involving wrapper temporaries, shared aggregate temp slots, and nested cleanup scopes.
- Important symbols/config: `Wrapper` with `std::unique_ptr<Base>`, `makeWrapper`; `APInt`/`APFixedPoint::add`; `Path`, `Iter`, `Entry`, `makeEntry`.
- Dependencies/integration: stresses hoisting of aggregate temporaries outside cleanup scopes so destructors dominate both normal and EH cleanup regions. CIR tracks boolean cleanup guards; LLVM/OGCG show differing invoke placement strategies.
- Risks/study notes: highest-value file for conditional cleanup implementation details. Shared temporary storage with multiple conditional cleanup flags is the core subtlety.

## `sources/llvm-project/clang/test/CIR/CodeGen/cleanup-conditional-with-wrapper.cpp`
- Purpose: non-EH version of the wrapper/aggregate conditional cleanup scenarios.
- Important symbols/config: same visible actors as EH variant: `Wrapper`, `APInt`, `APFixedPoint`, `Path`, `Iter`, `Entry`.
- Dependencies/integration: checks `cleanup normal` rather than `cleanup all`, with simpler CFG and plain calls instead of invokes/landingpads.
- Risks/study notes: useful paired reading with the EH file to isolate what changes solely because exceptions are enabled.

## `sources/llvm-project/clang/test/CIR/CodeGen/cleanup-conditional.cpp`
- Purpose: main non-EH cleanup regression file for ternaries, nested `ExprWithCleanups`, lvalue-result cleanups, lvalue-base spilling across cleanup scopes, and complex-result expressions.
- Important symbols/config: many focused functions including `test_ternary_temporary`, `test_ternary_both_branches`, `test_return_ternary`, `test_false_positive_conditional`, `test_nested_ewc`, `test_lvalue_ternary_cleanup`, `test_lvalue_reload`, `test_complex_cond_cleanup`; structs `S`, `A`, `B`, `T`, `U`, `V`, `R`, `CplxD`.
- Dependencies/integration: CIR exercises `cleanup normal`, conditional flags, `cir.ternary`, `cir.select`, temporary materialization, reference/lvalue handling, and spill/reload of computed lvalue bases. LLVM/OGCG show the concrete CFG and destructor ordering.
- Risks/study notes: this is the richest study file in the subset for full-expression cleanup semantics without EH. `test_lvalue_reload` is especially important because it checks SSA dominance issues when an lvalue address is computed inside a cleanup scope but used after it.
