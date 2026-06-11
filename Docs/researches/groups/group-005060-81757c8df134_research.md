## `sources/llvm-project/clang/test/CIR/CodeGen/new.cpp`
Purpose: exhaustive CIR codegen coverage for C++ `new`/`new[]`, comparing CIR, CIR→LLVM, and OGCG on scalar/object allocation, array cookies, zero/value/init-list initialization, constructor loops, multidimensional arrays, and overflow-aware dynamic sizing.  
Important symbols/configuration: `%clang_cc1 -std=c++20 -fclangir`, `-emit-cir`, `-emit-llvm`, `--mlir-print-ir-before=cir-lowering-prepare`; key runtime entrypoints are `_Znwm` and `_Znam`; key CIR ops are `cir.call`, `cir.cast`, `cir.ptr_stride`, `cir.mul.overflow`, `cir.add.overflow`, `cir.libc.memset`, and lowered `cir.array.ctor` loops.  
Dependencies/integration role: validates the CIR lowering contract against LLVM and legacy Clang codegen for ABI-relevant behaviors like array cookies, alignment offsets, constructor invocation order, memset-based zero fill, and overflow saturation to `-1`.  
Risks/study notes: this file is a hotspot for regressions because it mixes trivial/non-trivial element types, aligned types, partial initialization, GNU/C complex, value-init semantics, and pre/post-lowering expectations; especially important are cookie layout (`C`, `D`, `E`), per-element ctor lowering from `cir.array.ctor`, and the deliberate CIR/OGCG divergence for `OuterZero` zero-init strategy.

## `sources/llvm-project/clang/test/CIR/CodeGen/no-builtin-attr-automatic.cpp`
Purpose: checks automatic propagation of `no_builtin` restrictions from command-line flags and declarations onto CIR function attributes and call-site attributes.  
Important symbols/configuration: runs with `-fno-builtin-memset` and also with global `-fno-builtin`; tests `__attribute__((no_builtin))`, `no_builtin("memcpy")`, and a user-defined `memset`; key expected attribute is CIR `nobuiltins = [...]` and LLVM `no-builtins` / `no-builtin-*`.  
Dependencies/integration role: ties frontend flags, declaration attributes, and call lowering together so CIR and LLVM preserve builtin-disabling semantics uniformly.  
Risks/study notes: merge behavior matters: file-specific builtin suppression and global `-fno-builtin` interact differently, and call-site `nobuiltin` on the LLVM side must stay aligned with CIR’s explicit list encoding.

## `sources/llvm-project/clang/test/CIR/CodeGen/no-builtin-attr.cpp`
Purpose: validates composition rules for `no_builtin` attributes with default settings, per-builtin CLI disables, multiple disables, and full `-fno-builtin`.  
Important symbols/configuration: functions `normal`, `no_builtins`, `no_memcpy`, `no_memcmp`, `no_both`, plus `caller`; check prefixes `CIR-DEF`, `CIR-SPC`, `CIR-BTH`, `CIR-ALL` model incremental attribute accumulation.  
Dependencies/integration role: serves as the main matrix test for attribute set unioning between source annotations and global compiler options, both on definitions and emitted call attributes.  
Risks/study notes: this is mostly attribute-set semantics; failures would likely show up as missed or duplicated `nobuiltins` entries, especially when explicit source attributes should override “normal” default behavior under `-fno-builtin`.

## `sources/llvm-project/clang/test/CIR/CodeGen/no-common.c`
Purpose: tests CIR handling of tentative definitions and `common`/`nocommon` semantics across default, `-fno-common`, and `-fcommon`.  
Important symbols/configuration: globals `a`..`h`, function pointer global `ABC`, and attributes `common` / `nocommon`; CIR distinguishes `cir.global external` vs `cir.global common`.  
Dependencies/integration role: verifies linkage/storage-class decisions that affect object layout and symbol resolution, while comparing CIR, CIR→LLVM, and OGCG.  
Risks/study notes: the interesting edge is that CIR sometimes prints explicit zero initializers even when LLVM/OGCG textual forms differ slightly; tentative `const` objects and `common` on initialized vs uninitialized globals are the key cases.

## `sources/llvm-project/clang/test/CIR/CodeGen/no-odr-use.cpp`
Purpose: covers non-ODR use of constexpr/static data in C++11 vs C++20, including constant aggregates, pointer-to-member arrays, and member-function pointer arrays.  
Important symbols/configuration: private constant globals for `A a`, `PR42276::State::m`, and `dms`; separate check prefixes for `CXX11` vs `CXX2A`; CIR uses `cir.get_global`, `cir.get_member`, `cir.get_element`, and `cir.copy`.  
Dependencies/integration role: validates when constants are materialized as private backing globals versus direct inline use, and how language-version rules change linkage (`.const` private copies in C++11 vs `linkonce_odr`/direct symbols in C++20).  
Risks/study notes: important ABI-sensitive pieces are member-pointer encodings and symbol/linkage selection by standard mode; the file also documents emission-order differences between CIR and OGCG.

## `sources/llvm-project/clang/test/CIR/CodeGen/no-proto-fn-ptr-global-init.c`
Purpose: ensures global initializers referencing no-prototype functions remain type-correct when later declarations/definitions refine the prototype.  
Important symbols/configuration: structs `S1`..`S4` store function pointers of prototype and no-prototype forms; checks focus on record type definitions and `#cir.global_view<@f*>` initializer types.  
Dependencies/integration role: guards CIR type validity when symbol declarations are replaced during semantic analysis but existing global initializers already captured the symbol.  
Risks/study notes: the core risk is stale function-pointer type in a global constant record; CIR must use the field’s pointer type, not the current `FuncOp` signature, after redeclaration merging.

## `sources/llvm-project/clang/test/CIR/CodeGen/no-proto-then-def.c`
Purpose: tests taking the address of a no-prototype declaration before its prototyped definition arrives, then using it through an older function-pointer type.  
Important symbols/configuration: `default_proc()` is first declared without prototype, stored through `int (*)()`, then defined as `int default_proc(int)`; CIR checks for `cir.get_global` followed by a bitcast to `!cir.func<(...) -> !s32i>`.  
Dependencies/integration role: ensures symbol replacement during definition merging does not break earlier uses typed from K&R-style declarations.  
Risks/study notes: the main failure mode is losing the ability to bitcast the final typed function back to the originally inferred no-proto pointer type for stores/calls.

## `sources/llvm-project/clang/test/CIR/CodeGen/no-prototype.c`
Purpose: broad coverage for K&R/no-prototype C functions, including correct and incorrect calls, declaration/definition order, and missing definitions.  
Important symbols/configuration: `noProto0`..`noProto5`; CIR distinguishes direct calls to known definitions from indirect-style calls via `cir.get_global` plus bitcasts to synthesized callable types.  
Dependencies/integration role: validates CIR’s model for historical C calling semantics where the frontend may only know a no-proto declaration at call time and must later reconcile it with a typed definition.  
Risks/study notes: this file explicitly permits undefined-behavior calls to compile; the tricky area is preserving enough type information for later replacement while still allowing variadic/no-proto call formation.

## `sources/llvm-project/clang/test/CIR/CodeGen/no-unique-address.cpp`
Purpose: tests record-lowering for `[[no_unique_address]]`, including tail-padding overlap and regression coverage for unions/final classes.  
Important symbols/configuration: `Middle`, `Outer`, `OuterUnion`, `OuterFinal`; CIR expects a base-subobject storage type (`!rec_Middle2Ebase`) and constructor copy with `skip_tail_padding`.  
Dependencies/integration role: this is a layout/ABI test for CIRRecordLowering and constructor emission, mirrored against LLVM struct layouts and memcpy size.  
Risks/study notes: the documented regression was a crash from unset base-subobject type for union/final records; overlap correctness and non-crashing storage-type selection are the main study points.

## `sources/llvm-project/clang/test/CIR/CodeGen/noexcept.cpp`
Purpose: verifies compile-time lowering of the `noexcept(expr)` operator to boolean constants.  
Important symbols/configuration: `function_may_throw`, `function_no_except() noexcept`, and local bools `a`, `b`, `c`; CIR emits `#true/#false` stores only.  
Dependencies/integration role: ensures semantic analysis feeds constant exception-spec knowledge directly into CIR/LLVM without generating runtime checks.  
Risks/study notes: simple but useful as a baseline that exception specifications are queried, not executed.

## `sources/llvm-project/clang/test/CIR/CodeGen/nofpclass.c`
Purpose: checks propagation of `-menable-no-infs -menable-no-nans` into function parameter/result attributes.  
Important symbols/configuration: functions `identity`, `add`, `ret_complex`, `non_fp`; CIR uses `llvm.nofpclass = 519`, LLVM spells `nofpclass(nan inf)`.  
Dependencies/integration role: ties frontend floating-point mode flags to IR-level ABI-affecting argument/result attributes.  
Risks/study notes: the attribute should appear only on floating and complex-floating values, never on integer parameters like `non_fp`.

## `sources/llvm-project/clang/test/CIR/CodeGen/non-odr-use-const-bool.cpp`
Purpose: ensures a `static const bool` used in expression contexts is constant-folded instead of forcing storage/ODR use.  
Important symbols/configuration: `Foo::flag`, `pass_to_call`, `use_in_if`, `short_circuit`; CIR checks for `cir.const #true` in call/if/ternary contexts.  
Dependencies/integration role: validates the frontend-to-CIR constant-expression path for class static integral members.  
Risks/study notes: if storage were emitted or a load introduced, this would become an ODR-use regression rather than a pure constant-folding case.

## `sources/llvm-project/clang/test/CIR/CodeGen/non-odr-use-non-ref.cpp`
Purpose: tests non-ODR-use and alignment behavior for static arrays, range-for lowering, and destructor calls on differently aligned non-trivial objects.  
Important symbols/configuration: private array `_ZL1a`, types `NonTrivialDestructor` and `BiggerNonTrivialDestructor`; checks emphasize stored global address alignment and destructor call `llvm.align`.  
Dependencies/integration role: covers a mix of global constant referencing and cleanup-call metadata generation.  
Risks/study notes: alignment is the real point here; destructor calls must inherit the correct object alignment from type size/layout, not a default byte alignment.

## `sources/llvm-project/clang/test/CIR/CodeGen/non-scalar-lval-return.cpp`
Purpose: verifies member access on a returned aggregate temporary (`getStruct(0).member`) is lowered by materializing the aggregate result before lvalue projection.  
Important symbols/configuration: `Struct`, `getStruct`, `use`; CIR uses a temporary alloca, stores the returned record, then `cir.get_member` and `cir.load`.  
Dependencies/integration role: exercises expression lowering where an rvalue record must become an addressable temporary for subobject access.  
Risks/study notes: CIR→LLVM and OGCG differ because OGCG scalarizes the small return; the test mainly protects CIR’s temporary-materialization strategy.

## `sources/llvm-project/clang/test/CIR/CodeGen/non-type-template-param.cpp`
Purpose: confirms instantiation-time constant substitution for a non-type template parameter.  
Important symbols/configuration: `template_foo<1>()` and local `a = N + 5`; CIR shows explicit constants and `cir.add`, while LLVM/OGCG collapse to store `6`.  
Dependencies/integration role: basic template constant-evaluation sanity check for CIR frontend lowering.  
Risks/study notes: useful as a minimal “constant dependent expression becomes concrete IR” check; nothing ABI-heavy beyond correct instantiation.

## `sources/llvm-project/clang/test/CIR/CodeGen/nonnull.c`
Purpose: verifies `nonnull` attributes on declarations become IR parameter attributes.  
Important symbols/configuration: `take_nonnull(int *p) __attribute__((nonnull(1)))` and function-level `__attribute__((nonnull))` on `take_all_nonnull`; CIR expects `{llvm.nonnull, llvm.noundef}`.  
Dependencies/integration role: checks source attributes survive into CIR and LLVM function signatures.  
Risks/study notes: pointer-only application matters; this is attribute propagation, not runtime checking.

## `sources/llvm-project/clang/test/CIR/CodeGen/nonzeroinit-struct.cpp`
Purpose: tests lowering of non-zero-initializable member-pointer/data-member-pointer fields from high-level CIR types into concrete ABI storage.  
Important symbols/configuration: `WithMemPtr`, `Trivial`, globals/local constants, and `-mmlir --mlir-print-ir-before=cir-cxxabi-lowering`; pre-lowering uses `!cir.method` / `!cir.data_member`, post-lowering rewrites them to integer/record storage (`!s64i`, `{i64,i64}`).  
Dependencies/integration role: important ABI-lowering test for C++ member pointer representations in globals and local constant copies.  
Risks/study notes: zero initialization is subtle: method pointers can be zero-initialized, but data-member null uses `-1`; the before/after phase split is the core study point.

## `sources/llvm-project/clang/test/CIR/CodeGen/noreturn.cpp`
Purpose: checks `noreturn` on function declarations and call sites in CIR and LLVM.  
Important symbols/configuration: GNU `__attribute((noreturn))` on `bar`, C++ `[[noreturn]]` on `foo`, and calls from `caller`/`caller2`; CIR emits `noreturn` in both function and `cir.call` attributes.  
Dependencies/integration role: ensures function-level semantic attributes are preserved through call lowering and do not get confused by unrelated trap intrinsics.  
Risks/study notes: small but ABI/control-flow relevant; missing call-site `noreturn` can affect later optimization and CFG assumptions.

## `sources/llvm-project/clang/test/CIR/CodeGen/nrvo.cpp`
Purpose: validates named return value optimization and its interaction with cleanup generation, plus behavior under `-fno-elide-constructors`.  
Important symbols/configuration: `S f1()` and `NonTrivial test_nrvo()`; CIR checks direct construction into `__retval` for NRVO, extra copy when elision is disabled, and an `nrvo` flag guarding destructor emission in the non-trivial case.  
Dependencies/integration role: covers return-slot construction, cleanup scopes, and destructor suppression when ownership transfers via NRVO.  
Risks/study notes: the file documents a current CIR artifact (`cir.trap` after the cleanup scope) and incomplete cleanup modeling; it is a good place to study how CIR currently approximates normal-cleanup plus return.

## `sources/llvm-project/clang/test/CIR/CodeGen/nullptr-init.cpp`
Purpose: ensures `nullptr`, integer zero, and C-style cast zero all lower to null pointer constants in C++.  
Important symbols/configuration: locals `p1`, `p2`, `p3`; CIR uses `#cir.ptr<null>` for all three initializers.  
Dependencies/integration role: canonical pointer-null initialization sanity test across CIR, CIR→LLVM, and OGCG.  
Risks/study notes: trivial, but protects normalization of several source spellings into the same IR form.

## `sources/llvm-project/clang/test/CIR/CodeGen/object-size-flex-array.c`
Purpose: checks lowering and constant folding of `__builtin_object_size` / `__builtin_dynamic_object_size` for flexible-array-like members under different `-fstrict-flex-arrays` levels.  
Important symbols/configuration: `foo_t`, `foo0_t`, `foo1_t`, `foo2_t`, `foofoo0_t`..`foofoo2_t`; CIR emits either `cir.objsize` or compile-time constants depending on strictness and array spelling.  
Dependencies/integration role: important frontend semantic test feeding into optimization/bounds reasoning, with parity checks against LLVM’s `llvm.objectsize` intrinsic.  
Risks/study notes: the strictness matrix is the key content: trailing `[0]`, `[1]`, `[2]`, and flexible `[]` are intentionally treated differently, and non-trailing zero/one-element members are separately pinned down.

## `sources/llvm-project/clang/test/CIR/CodeGen/opaque.c`
Purpose: tests GNU `a ?: b` with `_Complex float` in C mode under LLVM opaque pointers.  
Important symbols/configuration: `foo2` with locals `a`, `b`, `c`; CIR decomposes the complex load into real/imag parts, computes truthiness, then reselects the chosen complex value via `cir.ternary`.  
Dependencies/integration role: verifies CIR’s structured complex ops map cleanly to aggregate LLVM IR even when pointer types are opaque.  
Risks/study notes: OGCG and CIR differ structurally: CIR works at value level, OGCG manually projects/stitches components; both must preserve the GNU “use `a` if nonzero complex” semantics.

## `sources/llvm-project/clang/test/CIR/CodeGen/opaque.cpp`
Purpose: C++ counterpart for GNU omitted-middle conditional (`a ?: b`) across scalar, complex, lvalue, compound-assignment, and pointer-lvalue cases.  
Important symbols/configuration: `foo`, `foo2`, `foo3`, `test_gnu_binary_lvalue_assign`, `...compound`, `...ptr`; CIR uses `cir.ternary` both for values and for lvalue pointer selection.  
Dependencies/integration role: protects CIR’s expression-category handling under opaque-pointer lowering, especially when the conditional must yield an addressable location rather than a plain value.  
Risks/study notes: lvalue-preserving GNU semantics are the interesting part; the pointer-returning ternary in assignment/compound cases is easy to break if CIR collapses everything to rvalues too early.

## `sources/llvm-project/clang/test/CIR/CodeGen/openmp_default_simd_align.c`
Purpose: checks constant folding of `__builtin_omp_required_simd_align` for a small record type.  
Important symbols/configuration: `struct s0` with a bit-field and function `f0`; expected result is constant `16`.  
Dependencies/integration role: small builtin-lowering test ensuring OpenMP alignment queries become compile-time constants.  
Risks/study notes: straightforward; useful only as a guard that target/platform defaults are wired into semantic evaluation.

## `sources/llvm-project/clang/test/CIR/CodeGen/opt-info-attr.cpp`
Purpose: verifies module-level CIR optimization metadata reflects frontend optimization mode.  
Important symbols/configuration: runs at `-O0/-O1/-O2/-O3/-Os/-Oz`; expected module attribute is `cir.opt_info<level=..., size=...>`, absent at `-O0`.  
Dependencies/integration role: this is CIR-only module metadata plumbing, not function codegen.  
Risks/study notes: the important mapping is `Os/Oz` both using level 2 with different `size` values.

## `sources/llvm-project/clang/test/CIR/CodeGen/optsize-func-attr.cpp`
Purpose: checks function and call-site `optsize`/`minsize` attributes under `-Os` and `-Oz`, and their suppression on `optnone`.  
Important symbols/configuration: `normal`, `optnone`, and `caller`; CIR should attach `optsize` and additionally `minsize` under `-Oz`, but neither on `optnone`.  
Dependencies/integration role: connects global optimization mode to emitted function attributes while honoring source-level opt-out.  
Risks/study notes: call-site attributes are also checked, so regressions can appear even if function definitions look correct.

## `sources/llvm-project/clang/test/CIR/CodeGen/pack-indexing.cpp`
Purpose: tests C++26 pack indexing (`p...[0]`) and instantiation over scalar and complex arguments.  
Important symbols/configuration: generic `pack_indexing(auto... p)`, scalar caller, and complex caller; CIR materializes each pack element as a separate alloca and selects the first one.  
Dependencies/integration role: frontend feature coverage for a new language construct, plus ABI observations for complex returns.  
Risks/study notes: the file notes current CIR/OGCG divergence on complex calling convention lowering; the semantic focus is simple first-pack-element selection.

## `sources/llvm-project/clang/test/CIR/CodeGen/paren-init-list-eh.cpp`
Purpose: tests exception-safe aggregate/paren-style initialization when subobject constructors can throw and destructors must unwind correctly.  
Important symbols/configuration: `Struk`, `Outer`, and `test_init_list_with_dtor`; CIR uses nested `cir.cleanup.scope` regions with `cleanup eh` and final object-dtor cleanup.  
Dependencies/integration role: validates CIR exception-region lowering for partially initialized aggregates and alignment with LLVM invoke/landingpad structure.  
Risks/study notes: cleanup ordering is the key: if `s2` construction throws, only `s1` is destroyed before resume; successful construction still registers whole-object cleanup.

## `sources/llvm-project/clang/test/CIR/CodeGen/paren-init-list.cpp`
Purpose: covers C++20 parenthesized aggregate/list initialization in non-throwing cases, including copy-from-private-constant and normal cleanup for local objects with destructors.  
Important symbols/configuration: `CompleteS`, `HasDtor`, `Outer`; CIR uses private constant globals plus `cir.copy` for trivial constant aggregates, and direct field stores plus a normal cleanup calling `OuterD1Ev` for non-trivial locals.  
Dependencies/integration role: complements the EH variant by pinning the “happy path” and constant-materialization strategy.  
Risks/study notes: good contrast with `paren-init-list-eh.cpp`: here no nested EH cleanup is needed, but lifetime cleanup of the full object still must be emitted.

## `sources/llvm-project/clang/test/CIR/CodeGen/paren-list-agg-init.cpp`
Purpose: large feature matrix for parenthesized aggregate initialization across inheritance, unions, default member initializers, arrays, references/rvalue refs, temporaries, constexpr globals, array `new[]`, and several regression namespaces.  
Important symbols/configuration: many record types (`A`..`G`, `U`, namespace-specific structs), constexpr globals (`a1`, `b1`, `c1`, `d1`, arrays), and functions `foo1`..`foo27`; common CIR patterns are `cir.copy` from private constants, `cir.base_class_addr`, explicit member stores, array-init loops, and `_Znam`-based array allocations.  
Dependencies/integration role: this is a broad integration test for parenthesized aggregate semantics spanning constant evaluation, layout, construction, array filling, builtin `__builtin_FUNCTION`, move construction, and reference binding.  
Risks/study notes: several comments mark current CIR limitations or structural differences from OGCG/LLVM; the file is best read as a regression bundle for many small frontend/codegen corners rather than a single coherent behavior.
