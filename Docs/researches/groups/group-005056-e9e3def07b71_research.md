## `sources/llvm-project/clang/test/CIR/CodeGen/complex-plus-minus.cpp`
- Purpose: regression coverage for binary `+`/`-` on `_Complex` integers and floats in CIR, CIR-lowered LLVM, and legacy Clang LLVM.
- Important symbols/config: `cir.complex.add`, `cir.complex.sub`, `cir.alloca/load/store`; `RUN` lines compare `-emit-cir`, `-fclangir -emit-llvm`, and plain `-emit-llvm` on `x86_64-unknown-linux-gnu`.
- Dependencies: relies on `FileCheck`, `%clang_cc1`, and CIR complex type spellings like `!cir.complex<!s32i>` / `!cir.complex<!cir.float>`.
- Integration role: checks that CIR keeps complex arithmetic as first-class ops, while LLVM lowering expands to `{real, imag}` aggregates with `extractvalue`/`insertvalue`; OGCG remains scalarized via GEP/load/store.
- Risks: narrow coverage only for add/sub, only `int`/`float`, and only simple temporaries plus left-associated nesting; no ABI, volatile, promotion, or overflow/FP-edge checks.
- Study notes: `foo3`/`foo6` are the useful shape tests because they show CIR preserving nested complex expressions and LLVM rebuilding aggregates between steps.

## `sources/llvm-project/clang/test/CIR/CodeGen/complex-unary.cpp`
- Purpose: validates unary complex operations and their canonicalization/lowering: conjugation-like `~`, prefix/postfix `++/--`, unary `+`, unary `-`, and `_Float16 _Complex` promotion behavior.
- Important symbols/config: uses `--mlir-print-ir-before=cir-canonicalize` and `--mlir-print-ir-after=cir-lowering-prepare`; key ops are `cir.not`, `cir.inc`, `cir.dec`, `cir.minus`, then lowered into `cir.complex.real/imag/create`.
- Dependencies: CIR pass pipeline behavior is part of the contract here, not just final LLVM; LLVM checks expect `fneg`, integer `sub 0, x`, and real-part-only increment/decrement.
- Integration role: documents the intended rewrite from whole-complex unary ops into per-component operations before LLVM lowering.
- Risks: highly pass-structure-sensitive; some checks depend on exact decomposition strategy and temporary promotion to `float` for `_Float16 _Complex`.
- Study notes: notable semantic points are that `~a` keeps real and negates imaginary, `++/--` affect only the real component, and `_Float16 _Complex` goes through explicit widen/narrow steps.

## `sources/llvm-project/clang/test/CIR/CodeGen/complex.cpp`
- Purpose: broad end-to-end suite for complex-number codegen in CIR: globals, initialization forms, builtin creation, `__real__/__imag__`, comparison, arrays, templates, `_Generic`, varargs, atomics, function ABI-adjacent cases, scalar interactions, and volatile access.
- Important symbols/config: extensive use of `cir.const_complex`, `cir.complex.create`, `cir.complex.real/imag`, `cir.complex.real_ptr/imag_ptr`, `cir.cmp`, `cir.va_arg`, `cir.copy`, `cir.call`; multiple TODOs explicitly note ABI/calling-convention lowering gaps between CIR-lowered LLVM and OGCG.
- Dependencies: depends on C/C++ complex extensions, GNU imaginary literals, `_Atomic`, `_Float16`, `__builtin_complex`, `__builtin_va_arg`, templates, and default arguments.
- Integration role: this is the main spec-like regression file for how CIR represents complex values before backend lowering and where current lowering intentionally differs from OGCG.
- Risks: very wide surface means brittle maintenance; several tests encode current temporary materialization choices rather than only observable semantics, and ABI TODOs mark known instability.
- Study notes: useful clusters are initialization (`foo`-`foo9`, `foo14`, `foo30`), lvalue/projection ops (`foo10`-`foo13`, `foo31`-`foo36`), comparisons/mixed scalar-complex comparisons (`foo18`-`foo21`, `eq_*`/`ne_*`), and ABI-sensitive calls/returns/default args near the end.

## `sources/llvm-project/clang/test/CIR/CodeGen/compound_assign.cpp`
- Purpose: verifies lowering of integer compound assignments to the expected CIR arithmetic/bitwise ops and matching LLVM instructions.
- Important symbols/config: `cir.mul/div/rem/add/sub/shift/and/xor/or` over `!s32i`; test function `_Z15compound_assigni` is the only exercised path.
- Dependencies: plain `FileCheck` against CIR, CIR-lowered LLVM, and OGCG LLVM.
- Integration role: serves as a compact opcode-mapping sanity test for assignment-update expressions.
- Risks: only signed `int`; no volatile, sequencing, truncation/promotion, or result-value-use checks beyond simple store-back.
- Study notes: this file is mainly a lookup table from compound syntax to CIR op names and LLVM opcodes.

## `sources/llvm-project/clang/test/CIR/CodeGen/compound_literal.cpp`
- Purpose: checks compound literal codegen for scalar, complex, vector, and struct cases.
- Important symbols/config: scalar/complex literals allocate `.compoundliteral` temporaries; struct literal `(Point){5,10}` is emitted as a private constant plus `cir.copy`; vector literal uses `#cir.const_vector`.
- Dependencies: C compound literal semantics, vector extensions via `__attribute__((vector_size(16)))`, and `llvm.memcpy` for aggregate copies.
- Integration role: distinguishes when CIR materializes a temporary alloca versus when it can lower to a constant global plus copy.
- Risks: OGCG divergence for vectors is explicitly called out as a FIXME/oversight, so this area is intentionally unstable.
- Study notes: the struct case is the best example of CIR preferring a constant global aggregate and copy, while scalar/complex cases still materialize locals.

## `sources/llvm-project/clang/test/CIR/CodeGen/concept-specialization.cpp`
- Purpose: verifies that a simple C++20 concept specialization used as a constant expression folds to a boolean constant in codegen.
- Important symbols/config: `template <typename T> concept C = sizeof(T) % 2 == 0;` and `bool a = C<int>;`; CIR emits `#true`.
- Dependencies: `-std=c++20` concept support and constant-evaluation before CIR emission.
- Integration role: minimal proof that concept satisfaction is resolved in semantic analysis, not represented dynamically in CIR.
- Risks: extremely narrow; only one satisfied concept case, no substitution failures or unsatisfied branches.
- Study notes: useful only as a “concepts disappear into constants” checkpoint.

## `sources/llvm-project/clang/test/CIR/CodeGen/constant-expr.cpp`
- Purpose: ensures `consteval` member calls returning scalar, complex, and void are folded away at codegen sites.
- Important symbols/config: `StructWithConstEval` has `consteval_ret_complex`, `consteval_ret_int`, `consteval_ret_void`; CIR only emits constants/stores for the non-void results.
- Dependencies: `-std=c++20` and front-end constant evaluation of `consteval` methods.
- Integration role: validates that CIR receives materialized constants rather than runtime calls for `consteval`.
- Risks: only immediate calls on a local object; no template, reference, or aggregate-return coverage here.
- Study notes: the absence of any emitted call is the key assertion.

## `sources/llvm-project/clang/test/CIR/CodeGen/constant-inits.cpp`
- Purpose: regression suite for constant global initialization of records, arrays, packed/aligned structs, and several bitfield layouts.
- Important symbols/config: checks `#cir.const_record`, `#cir.const_array`, `#cir.zero`, anonymous record layouts for packed bitfield storage, and exact byte-level encodings.
- Dependencies: relies on record layout decisions, `[[no_unique_address]]`, `[[gnu::packed]]`, `alignas`, and C++ constant initialization.
- Integration role: acts as a structural contract for CIR constant emitter output and highlights differences versus OGCG padding/undef treatment.
- Risks: layout-sensitive and target-sensitive; OGCG intentionally leaves some padding `undef` where CIR/LLVM zero-fill, so tests encode behavioral mismatch rather than convergence.
- Study notes: the bitfield globals are the most informative part because they show how CIR serializes packed sub-byte values into raw bytes.

## `sources/llvm-project/clang/test/CIR/CodeGen/consteval-aggregate.cpp`
- Purpose: checks how CIR handles `consteval` functions returning aggregates when only a field is used.
- Important symbols/config: `retAgg()` returns `Agg{13,17}`; CIR uses a global constant temporary plus `cir.copy`; LLVM uses `llvm.memcpy`; comments note this differs from OGCG’s direct stores.
- Dependencies: aggregate constant materialization and memcpy lowering.
- Integration role: documents a current CIR strategy for consteval aggregate temporaries and flags it as a future unification point.
- Risks: current behavior is known non-final; tests may need updates once CIR matches OGCG’s inline-store strategy.
- Study notes: this is mainly a “current implementation note” test, not a settled ABI/IR design.

## `sources/llvm-project/clang/test/CIR/CodeGen/convert-incomplete-type.cpp`
- Purpose: tests calling through a function pointer returning a type that was incomplete at pointer declaration time but complete at call time.
- Important symbols/config: global `Delayed (*fp)();`, later-completed `struct Delayed { int x; };`, and call `Delayed result = fp();`.
- Dependencies: front-end type completion rules plus function-pointer call lowering.
- Integration role: confirms CIR can represent the completed return type in calls even when the earlier declaration used an incomplete type.
- Risks: explicit ABI mismatch remains: CIR-lowered LLVM returns `%struct.Delayed`, while OGCG uses an `i32` ABI form on this target.
- Study notes: useful for separating semantic type completeness from ABI lowering completeness.

## `sources/llvm-project/clang/test/CIR/CodeGen/copy-constructor-memcpy.cpp`
- Purpose: verifies that a trivial copy in a user-defined constructor is emitted as aggregate copy/memcpy, not as a call to a synthesized copy constructor.
- Important symbols/config: `struct W { S s; W(const S &src) : s(src) {} }`; CIR asserts `cir.copy` and explicitly rejects `cir.call @_ZN1SC...`.
- Dependencies: trivial special-member analysis and aggregate copy lowering to `llvm.memcpy`.
- Integration role: codifies the “memcpy-equivalent special member” optimization path in CIR.
- Risks: only one trivial nested-member case; does not cover padding-sensitive, non-trivial, or base-class copies.
- Study notes: the `CIR-NOT` line is the core requirement.

## `sources/llvm-project/clang/test/CIR/CodeGen/copy-constructor.cpp`
- Purpose: checks defaulted copy-constructor emission for a type with a scalar array member.
- Important symbols/config: `HasScalarArrayMember::HasScalarArrayMember(const HasScalarArrayMember&) = default;`; CIR navigates to `arr` with `cir.get_member` then `cir.copy` on the nested array.
- Dependencies: constructor alias mode is enabled (`-mconstructor-aliases`), though this file’s main content is copy-constructor body generation.
- Integration role: proves CIR copies array subobjects as one aggregate operation instead of element-wise loops/stores.
- Risks: narrow coverage of a single aggregate-member shape; no base/member mixture or non-trivial elements.
- Study notes: compare this with `copy-constructor-memcpy.cpp`: both test aggregate copy lowering, but this one targets a synthesized defaulted copy ctor body.

## `sources/llvm-project/clang/test/CIR/CodeGen/coro-task.cpp`
- Purpose: large coroutine regression suite for CIR over a Folly-like `Task<T>` model, covering initial/final suspend, `co_await`, `co_yield`, `co_return`, cleanup scopes, lambdas, function pointers, destructors, and complex-valued await results.
- Important symbols/config: CIR coroutine constructs include `cir.func coroutine`, `cir.await(init|user|yield|final, ...)`, `cir.coro.body`, `cir.co_return`, cleanup scopes, and builtin coroutine hooks (`__builtin_coro_id/alloc/size/begin/end/free`).
- Dependencies: coroutine library surface is stubbed locally (`coroutine_handle`, `suspend_always`, `Task<T>`, `optional`, `string`), plus backend coroutine intrinsics visible in OGCG checks.
- Integration role: this is effectively the main executable spec for CIR coroutine lowering structure before LLVM coroutine passes.
- Risks: very implementation-sensitive; many checks depend on exact temporary layout, cleanup nesting, and promise protocol sequencing. The file also contains FIXME comments and only partial CIR support notes.
- Study notes: `silly_task` is the base pattern; `yield1`, `go1`, `go1_lambda`, `go4`, and `co_return_with_dtor` each isolate a distinct coroutine feature; `complex_co_await` is the notable ABI-adjacent case for complex resume values.

## `sources/llvm-project/clang/test/CIR/CodeGen/count-of.c`
- Purpose: checks C2y `_Countof` on array type expressions involving VLA dimensions.
- Important symbols/config: `-std=c2y`; one test expects constant `5` for `_Countof(int[5][size])`, another expects runtime `size` for `_Countof(int[size][size])`.
- Dependencies: C2y `_Countof` semantics and VLA type evaluation rules.
- Integration role: ensures CIR folds only the outer known bound when valid and preserves runtime dependence for fully variable bounds.
- Risks: small surface and a likely typo in comments/check variable names (`REET_ADDR` vs `RET_ADDR`) indicates some brittleness; no side-effectful bound expressions are tested.
- Study notes: the contrast between the two functions captures the semantic rule cleanly.

## `sources/llvm-project/clang/test/CIR/CodeGen/ctor-alias-prev-decl.cpp`
- Purpose: verifies constructor alias generation still works when the constructor call site appears before the constructor definition.
- Important symbols/config: `B::B()` definition comes after `bar()`, but CIR still emits call to `C1` and later a private alias from `C1` to `C2`.
- Dependencies: `-mconstructor-aliases` and constructor alias emission/RAUW behavior.
- Integration role: guards declaration replacement logic so earlier call sites keep using the proper alias symbol.
- Risks: focused only on the default constructor with no bases or overload complexity.
- Study notes: the important property is symbol management order, not constructor body contents.

## `sources/llvm-project/clang/test/CIR/CodeGen/ctor-alias.cpp`
- Purpose: baseline constructor-alias coverage plus a non-alias case handled via RAUW for an inline constructor.
- Important symbols/config: `B::B()` produces `C1 -> C2` alias in CIR/LLVM/OGCG; `Struk`’s inline ctor does not emit a separate `C1` in CIR and calls `C2` directly.
- Dependencies: `-mconstructor-aliases`, Itanium ctor naming (`C1` complete, `C2` base), and symbol replacement logic.
- Integration role: distinguishes when CIR creates explicit aliases versus when it canonicalizes calls to the emitted constructor definition.
- Risks: symbol-emission-order-sensitive and easy to regress during constructor emission refactors.
- Study notes: `bar` exercises alias call sites; `baz` exercises the RAUW path.

## `sources/llvm-project/clang/test/CIR/CodeGen/ctor-null-init.cpp`
- Purpose: tests null/zero initialization of base subobjects during constructor paths that trigger base initialization synthesis.
- Important symbols/config: `cir.base_class_addr` is central; empty-base case only computes the base address, while non-empty/base-chain cases materialize zero records and store them.
- Dependencies: C++ aggregate/value-initialization semantics, inheritance layout, and CIR base-address ops.
- Integration role: validates CIR’s base-subobject initialization strategy and exposes differences from LLVM/OGCG, which may optimize away or use `memset`.
- Risks: target/layout-sensitive and limited to simple single inheritance; empty-base optimization means the IR can look surprisingly sparse.
- Study notes: compare the three cases to see when CIR emits no store, a direct record constant store, or a nested zero record for base chains.
