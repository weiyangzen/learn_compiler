## `sources/llvm-project/clang/test/AST/ByteCode/builtin-bit-cast.cpp`
- Purpose: exhaustive constexpr coverage for `__builtin_bit_cast`, mostly comparing legacy vs new constant interpreter diagnostics across endianness and ABI-sensitive targets.
- Important symbols/configuration: `LITTLE_END`, helper templates `bit_cast`, `check_round_trip`, `round_trip`; many namespaces isolate cases like pointer/nullptr casts, unions, references, vectors, complexes, `_BitInt`, bit-fields, inheritance layouts, and discarded results. `// both-error`, `ref-error`, `expected-error` encode intended divergence.
- Dependencies/integration: driven by `%clang_cc1 -verify` with `-std=c++2a`, optional `-fexperimental-new-constant-interpreter`, big-endian AArch64 and PPC IEEE long double variants. Depends on Clang builtin semantics for layout, trivial-copyability, pointer/reference restrictions, and constant-expression lifetime rules.
- Risks/study notes: highly target-layout dependent; many assertions intentionally pin byte order, padding, vector packing, and `_BitInt` support. Good map of unsupported/partially supported interpreter areas: bit-fields, unions, pointers/member pointers, reference members, non-trivial classes, and non-byte-multiple `bool` vectors.

## `sources/llvm-project/clang/test/AST/ByteCode/builtin-constant-p.cpp`
- Purpose: validates constexpr behavior of `__builtin_constant_p`, especially where “constant-ness” differs from ordinary constant evaluation.
- Important symbols/configuration: direct `static_assert`s on literals, locals, parameters, nested `__builtin_constant_p`, side-effecting calls (`mutate1`, `mutate6`), `fold(x)` macro, and an attribute case using `__diagnose_if__`.
- Dependencies/integration: dual-run under C++20 for both interpreters; uses `extern int z` to force unknown-value paths and verifies GCC-aligned behavior in mutation cases.
- Risks/study notes: subtle distinction between value being usable in constexpr and expression being treated as “constant” by this builtin; pointer/address and `void` expressions are intentionally rejected. Useful file for semantic edge cases rather than codegen.

## `sources/llvm-project/clang/test/AST/ByteCode/builtin-functions.cpp`
- Purpose: broad regression suite for constexpr folding of builtin library/math/bit/vector/memory/object-lifetime operations and their diagnostics.
- Important symbols/configuration: `LITTLE_END`, custom `operator new`, minimal `std::allocator`/`construct_at`/`destroy_at`, many namespaces grouping builtins: string/wide-string ops, `nan`/`inf`/classification, bit ops (`popcount`, `clz`, `ctz`, `bswap`, rotates), vector convert/shuffle/reduce builtins, `memcpy`/`memmove`/`memcmp` families, `__builtin_launder`, `__builtin_source_location`, `__builtin_is_within_lifetime`, overflow builtins.
- Dependencies/integration: runs under multiple triples (`x86_64`, `i686`, `avr`) and C++ modes, with `-verify` comparing ref vs new interpreter. Uses ABI/type-width macros, vector extensions, `_BitInt`, and constexpr heap allocation in C++20.
- Risks/study notes: central file for unsupported territory and target-specific conditionals. Many checks intentionally depend on width, signed overflow diagnostics, null/one-past-end handling, and AVR exclusions. Good entry point for interpreter feature coverage breadth.

## `sources/llvm-project/clang/test/AST/ByteCode/builtin-object-size-codegen.c`
- Purpose: IR codegen test for `__builtin_object_size` and `pass_object_size` parameters in C mode.
- Important symbols/configuration: `PS(N)` macro for `__attribute__((pass_object_size(N)))`, four wrappers `ObjectSize0..3`, `struct Foo`, and call sites expecting concrete size arguments in IR. `foo` exercises a prior crash on `void`-typed array subscripting.
- Dependencies/integration: `%clang_cc1 -emit-llvm` piped to `FileCheck`; runs with and without new interpreter on Darwin x86_64 triple.
- Risks/study notes: verifies frontend lowering rather than constexpr semantics. Sensitive to ABI/layout math: `&t[1]` should materialize object sizes like `360` and field-offset-derived `36`.

## `sources/llvm-project/clang/test/AST/ByteCode/builtin-object-size-codegen.cpp`
- Purpose: C++ IR codegen coverage for `__builtin_object_size` across inheritance, arrays, flexible zero-length members, globals, and by-value parameters.
- Important symbols/configuration: local and global `A/B/C` hierarchies, multiple `gi = __builtin_object_size(...)` cases using modes `0..3`, zero-length `double c[0]`, and casts through base pointers.
- Dependencies/integration: `FileCheck` against LLVM IR objectsize intrinsic calls and constant stores; dual-run with old/new interpreter flags but the assertions are codegen-oriented.
- Risks/study notes: layout-sensitive due to inheritance offsets and subobject boundaries. Distinguishes when frontend can fold to a constant (`store i32 16/8/4`) vs when it must call `llvm.objectsize`.

## `sources/llvm-project/clang/test/AST/ByteCode/builtin-object-size.cpp`
- Purpose: constexpr semantic test for `__builtin_object_size` in C++.
- Important symbols/configuration: globals/scalars/arrays, member/subobject queries, derived `B : A`, and invalid-base cases via non-constexpr calls and non-literal temporaries.
- Dependencies/integration: `-verify` only; `ref-no-diagnostics` means current interpreter should accept the ordinary success cases, while explicit invalid-base diagnostics are expected.
- Risks/study notes: small but useful semantic baseline. Shows that regular object/subobject sizes are constexpr, while expression evaluation of the builtin’s first argument still obeys normal constant-expression restrictions.

## `sources/llvm-project/clang/test/AST/ByteCode/builtins.c`
- Purpose: C-mode smoke/regression tests for builtin folding and rejection paths in the bytecode interpreter.
- Important symbols/configuration: struct-backed string buffer for `strlen`, illegal `__atomic_is_lock_free`, null-pointer arithmetic into `__builtin_strlen`, `strcmp` on incompatible storage, and invalid `__builtin_bswap64("")`.
- Dependencies/integration: `%clang_cc1` with/without new interpreter in C mode using `-verify=expected,both` and `ref,both`.
- Risks/study notes: intentionally mixes compile-time constant requirements with C builtins that resemble libc. Good for catching invalid constant folding of pointers and string builtins in C, not C++.

## `sources/llvm-project/clang/test/AST/ByteCode/builtins.cpp`
- Purpose: focused C++ tests for a few builtins with runtime/codegen consequences: `__builtin_is_constant_evaluated`, `__builtin_assume`, OS log sizing, and `__builtin_addc`.
- Important symbols/configuration: `std::is_constant_evaluated()` shim, `assume()`/`assumeArgIsUnevaluated()`, `test_builtin_os_log`, and `addc_dummy`.
- Dependencies/integration: runs with `-emit-llvm` plus `FileCheck`; checks that `__builtin_is_constant_evaluated()` lowers to `false` at runtime and that side-effecting assume arguments warn but remain unevaluated.
- Risks/study notes: narrow scope but important for distinguishing constexpr-only behavior from emitted runtime IR. MS extensions are enabled.

## `sources/llvm-project/clang/test/AST/ByteCode/c.c`
- Purpose: large C11 constant-evaluation stress test covering GNU extensions, pedantic diagnostics, object/pointer arithmetic, initializers, compound literals, complex numbers, function-pointer arithmetic, and array bounds reasoning.
- Important symbols/configuration: heavy use of `_Static_assert`, `intptr_t`/`ptrdiff_t`, null and non-array pointer arithmetic, designated initializers, compound literals, empty initializers, statement expressions, address-of-label, implicit-int/prototype-era constructs, `_Complex`, vector types, and duplicate-member failure.
- Dependencies/integration: four RUN lines compare pedantic vs non-pedantic and old vs new interpreter on x86_64 Linux. Diagnostics use `expected/ref/pedantic-*` prefixes heavily.
- Risks/study notes: very broad and intentionally non-portable. Best read as a catalog of C constant-expression corners and extension handling, especially where diagnostics differ under pedantic mode or between GNU folding and strict ICE rules.

## `sources/llvm-project/clang/test/AST/ByteCode/c23.c`
- Purpose: C23-specific constexpr and `nullptr` coverage, plus a vector cast/endian regression.
- Important symbols/configuration: `typeof(nullptr)` alias, `constexpr` in C23, `DECL_BUFFER` aligned raw storage macro, endian macro block, vector type `u8x4_t`, and out-of-bounds constexpr array access in `ghissue109095`.
- Dependencies/integration: runs on native and big-endian AArch64 triples with both interpreters.
- Risks/study notes: target byte order matters for vector scalar-to-bytes reinterpretation. Also confirms C23 constexpr still rejects runtime UB like `1.0/0.0` when evaluated as a constant expression.

## `sources/llvm-project/clang/test/AST/ByteCode/c2y.c`
- Purpose: minimal C2y regression for nested aligned raw buffers and typed access through them.
- Important symbols/configuration: `DECL_BUFFER`, `struct T` containing raw bytes for `struct S`, and `quorble()` writing/reading through casted storage.
- Dependencies/integration: simple `-verify` test on x86_64 Linux in C2y mode; both interpreters expect no diagnostics.
- Risks/study notes: effectively checks newer language mode acceptance of this raw-storage pattern without extra semantic churn.

## `sources/llvm-project/clang/test/AST/ByteCode/char-buffer-arithmetic.c`
- Purpose: fortify-oriented diagnostic test for string builtins when the source pointer walks across and beyond a literal/char buffer.
- Important symbols/configuration: repeated `"42" + offset` calls into `__builtin_strcat`, `__builtin_strcpy` from a non-null-terminated `test_buffer`, and `_Static_assert(__builtin_strlen(...))` at boundary and out-of-bounds offsets.
- Dependencies/integration: syntax-only C23 test with `-Wfortify-source` and `-Wno-string-plus-int`, run with and without the new interpreter.
- Risks/study notes: key boundary is offset `3` vs `4`; the file is about correct start-pointer/object-size reasoning, not successful evaluation.

## `sources/llvm-project/clang/test/AST/ByteCode/codegen-constexpr-unknown.cpp`
- Purpose: codegen regression test for cases where constexpr revisitation must not over-fold or mis-scope locals/bindings.
- Important symbols/configuration: `to_address`/`rightscope`, mutable member write through `setI`, structured binding comparison in `main2`, and copy-returning `test24` with exception support.
- Dependencies/integration: `-emit-llvm -fcxx-exceptions` with `FileCheck`, both with and without `-fexperimental-new-constant-interpreter`.
- Risks/study notes: guards against wrong constant propagation that would erase branches or introduce EH pads. Integration role is in CodeGen’s “constant folds to simple integer” path, not just AST eval.

## `sources/llvm-project/clang/test/AST/ByteCode/codegen-cxx20.cpp`
- Purpose: tiny C++20 codegen regression ensuring a mutable lambda capture is not incorrectly treated as constant and dead-code-eliminated.
- Important symbols/configuration: `somefunc()` defines `auto foo = [a = false]() mutable { if (a) e(); }; foo();`.
- Dependencies/integration: LLVM IR checked for preserved call to `e()` under both interpreters with exceptions enabled.
- Risks/study notes: very focused bug guard: an incorrect read of mutable state during folding would remove the only side effect.

## `sources/llvm-project/clang/test/AST/ByteCode/codegen.c`
- Purpose: C codegen checks for pointer arithmetic and offsetof-like expressions folded into globals/statics.
- Important symbols/configuration: `Z1`, `Z2` pointer-int arithmetic constants, struct offset expression `A`, and static local `i23` from `&(((struct X *)0)->a[1])`.
- Dependencies/integration: `-emit-llvm | FileCheck` with and without new interpreter.
- Risks/study notes: relies on target pointer width and C’s historical constant-folding of null-based address expressions; useful for backend-visible constant materialization.

## `sources/llvm-project/clang/test/AST/ByteCode/codegen.cpp`
- Purpose: broad C++ codegen regression suite for constant-emitted references/pointers, inheritance offsets, reinterpret casts, temporary materialization, lambdas, and exception-aware returns.
- Important symbols/configuration: globals like `PR11705`, `pastEnd`, `F`, huge array `q`, subobject reference `sp`, reinterpret-cast references, base-class offset globals, temporary-bound references in `ExprBase` and `Bitfield`, `Null::null()` conversions, mutable lambda `notdead`, parameter address comparison, and `test24`.
- Dependencies/integration: LLVM IR `FileCheck` with exceptions on, old/new interpreter variants.
- Risks/study notes: catches subtle backend-visible layout and lifetime issues. Many checks are about whether the frontend emits a stable global/offset/pointer rather than trying to execute semantics at runtime.

## `sources/llvm-project/clang/test/AST/ByteCode/comma.cpp`
- Purpose: simple no-diagnostic regression for comma-operator initialization of references.
- Important symbols/configuration: `void (&g)() = (void(), f);` and `int (&b)[1] = (void(), a);`.
- Dependencies/integration: syntax-only under both interpreters.
- Risks/study notes: tiny parser/semantic sanity check for discarding lhs and preserving reference binding type/value.

## `sources/llvm-project/clang/test/AST/ByteCode/complex.c`
- Purpose: C-mode complex-number regression coverage, including constant assertions and atomic-complex stripping.
- Important symbols/configuration: runtime multiply of uninitialized complex vars to force interpreter path, `_Static_assert` equality/inequality on complex literals, truthiness of `_Complex float`, `_Atomic(_Complex float)` load/store, and a `_BitInt`-suffixed literal division expression.
- Dependencies/integration: runs with `-Wno-unused-value` under both interpreters.
- Risks/study notes: mixes semantic correctness and crash resistance; not all expressions are constexpr-valid, but they should diagnose consistently and handle complex typing correctly.

## `sources/llvm-project/clang/test/AST/ByteCode/complex.cpp`
- Purpose: extensive C++ constexpr suite for `_Complex` arithmetic, casts, comparisons, component access, builtins, division/infinity behavior, and diagnostics.
- Important symbols/configuration: `__real`/`__imag` references, literal forms like `1.0j`, multiplication/division with infinities, integer complex arithmetic, setter/getter patterns, zero-init, cast-to-bool namespace, binary op namespaces, `__builtin_complex`, `ComplexConstexpr`, `Discard`, and memcpy-style type punning.
- Dependencies/integration: `-verify` old/new interpreter; uses both builtin floating classification and language complex extensions.
- Risks/study notes: large semantic matrix with several intentional failures. Valuable for understanding how the interpreter models complex storage as two adjacent scalars, and where division-by-zero / one-past-end pointer diagnostics surface.

## `sources/llvm-project/clang/test/AST/ByteCode/cond.cpp`
- Purpose: no-diagnostic check for short-circuiting in constexpr boolean expressions and recursion avoidance.
- Important symbols/configuration: `cond_then_else`, recursive `dontCallMe`, `assertNotReached`, and many `static_assert`s on `||`/`&&`.
- Dependencies/integration: C++17 syntax-only for both interpreters.
- Risks/study notes: confirms the evaluator does not eagerly execute unreachable recursive calls in short-circuit expressions.

## `sources/llvm-project/clang/test/AST/ByteCode/const-base-cast.cpp`
- Purpose: codegen test for base-subobject offset computation from a synthetic address in multiple inheritance.
- Important symbols/configuration: hierarchy `X`, `A : X`, `B`, `C : A, B`; globals `x`, `y`, `z` compute cast deltas from `(C*)0x1000`.
- Dependencies/integration: emits LLVM IR for Itanium ABI triple and checks byte offsets `0`, `51`, `0`.
- Risks/study notes: layout/ABI sensitive by design; ties directly to base-cast constant folding and object model lowering.

## `sources/llvm-project/clang/test/AST/ByteCode/const-eval.c`
- Purpose: port of `Sema/const-eval.c` trimmed for bytecode-interpreter support, stressing C constant folding, pointer arithmetic, complex values, weak symbols, flexible-array abuse, huge offsets, and target-width-dependent behavior.
- Important symbols/configuration: `EVAL_EXPR` macro manufactures enum constants and array bounds, many numbered cases, `NEW_INTERP` guard for unsupported new-interpreter behavior, `_Complex`, weak globals, flexible array member `PR35214_X`, and 32-bit `intptr_t` assumptions in the additions block.
- Dependencies/integration: runs on Linux x86_64 and AIX PPC64, with and without new interpreter; warnings about pointer arithmetic and compile-time-constant status are integral to the test.
- Risks/study notes: one of the densest semantic baselines in the set. Many cases exist to prevent crashes or accidental acceptance of non-ICE expressions; comments explicitly document new-interpreter gaps.

## `sources/llvm-project/clang/test/AST/ByteCode/const-fpfeatures.cpp`
- Purpose: codegen test for constant folding under explicit floating-point rounding modes.
- Important symbols/configuration: `#pragma STDC FENV_ROUND FE_UPWARD/FE_DOWNWARD`, globals `F1u/F2u/...`, integer-to-float rounding cases, and constexpr helpers `add_round_down/up`, `add_cast_round_down/up`.
- Dependencies/integration: i386 LLVM IR checked with `FileCheck`; runs with and without new interpreter.
- Risks/study notes: frontend must preserve current rounding mode when evaluating constants. Sensitive to target FP semantics and IR literal exactness.

## `sources/llvm-project/clang/test/AST/ByteCode/const-temporaries.cpp`
- Purpose: codegen regression for constant-emitted temporaries, destructor registration, reference-bound temporaries, and variable-template storage.
- Important symbols/configuration: `B b` with subobject mutations in constexpr ctor, `ModifyStaticTemporary::A` cases (`a`, `b`, `c`) showing full vs partial constant emission, variable templates binding references and packs, plus `Z`/`Z2` examples mutating static temporaries during initialization.
- Dependencies/integration: Darwin x86_64 `-emit-llvm` with C++14 and new interpreter only; `FileCheck` verifies globals like `_ZGR...` temporary backing storage and `__cxa_atexit`.
- Risks/study notes: focuses on how partially evaluated initializers are serialized to IR, especially when references name temporaries whose values are later mutated.

## `sources/llvm-project/clang/test/AST/ByteCode/constexpr-frame-describe.cpp`
- Purpose: diagnostic-quality regression for stack-frame descriptions in constexpr failures.
- Important symbols/configuration: `Foo::zomg`, `S::operator==`, `S::heh`, nested structs `A/B/C/D`, templated `Bar::fail1/fail2/fail3`, and `MemPtr` using member pointers with a non-constexpr object.
- Dependencies/integration: dual verify under C++20, comparing diagnostic text from old/new interpreter. Many notes assert the exact “in call to ...” formatting.
- Risks/study notes: not about acceptance; it ensures failure traces include the right method/template/member-pointer spellings and object-navigation context.

## `sources/llvm-project/clang/test/AST/ByteCode/constexpr-nqueens.cpp`
- Purpose: diagnostic regression using a recursive constexpr n-queens solver with intentionally uninitialized `State` to force a deep failure trace.
- Important symbols/configuration: `Board` with missing `State` init in constructors, recursive `buildBoardRecurse`, `buildBoardScan`, `tryBoard`, and `q8 = buildBoard(8)`.
- Dependencies/integration: C++20 syntax-only under both interpreters.
- Risks/study notes: designed to exercise `InterpFrame::describe()` on a realistic recursive call chain; the important failure is “read of uninitialized object” propagated through several helper calls.

## `sources/llvm-project/clang/test/AST/ByteCode/constexpr-steps.cpp`
- Purpose: enforces step-limit diagnostics for infinite constexpr loops.
- Important symbols/configuration: `foo()` with `while(1){}`, `addr()` with `for(;;)`, and `-fconstexpr-steps=100`.
- Dependencies/integration: new interpreter only, using verify expectations for “hit maximum step limit”.
- Risks/study notes: tiny but important resource-governance test; ensures the evaluator terminates with a targeted diagnostic instead of hanging.

## `sources/llvm-project/clang/test/AST/ByteCode/constexpr-vectors.cpp`
- Purpose: massive constexpr semantic suite for vector extensions, covering arithmetic, shifts, comparisons, logical ops, unary ops, mixed scalar/vector forms, templates, and bool-vector shuffles.
- Important symbols/configuration: vector aliases for `vector_size` and `ext_vector_type`, macro-generated operation exercisers `MathShiftOps`/`MathShiftOpsInts`, generic templates `CmpMul`/`CmpDiv`/..., and large usage blocks for char/int/float/`__int128`/bool vectors.
- Dependencies/integration: C++14 syntax-only on x86_64 GNU triple under both interpreters; uses `__builtin_fabs` for float comparison and `__builtin_shufflevector`.
- Risks/study notes: extremely broad operator-surface test. Some expressions intentionally diagnose, such as `~` on float vectors. Good reference for lane-wise semantics and result encodings like `-1` masks for comparisons.

## `sources/llvm-project/clang/test/AST/ByteCode/crash-GH49103-2.cpp`
- Purpose: crash regression for `__make_integer_seq` failure handling across language modes.
- Important symbols/configuration: incomplete template `template<class> struct A;`, invalid base `struct S : __make_integer_seq<A, int, 42> { };`, and global `S s;`.
- Dependencies/integration: runs from C++98 through C++2c with the new interpreter and `-verify`.
- Risks/study notes: minimal reproducer for GitHub issue 49103; the value is stability across all standard modes rather than semantic depth.
