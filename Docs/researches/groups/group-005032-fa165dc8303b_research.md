## `sources/llvm-project/clang/test/AST/ast-print-openacc-combined-construct.cpp`
AST-printer regression for OpenACC combined compute+loop pragmas under `-fopenacc`. It stress-tests canonical printing for `parallel/serial/kernels loop` with a very broad clause matrix (`dtype/device_type`, `self/if/default`, mapping clauses, `async/wait`, `collapse/tile`, `gang/worker/vector`, reductions), using `get_value`, `iPtr`, `array`, and `arrayPtr` as operands; role is to lock pragma spelling/order after parse normalization, and risk is high brittleness to printer formatting or clause-order changes, especially around deprecated aliases and duplicated gang forms.

## `sources/llvm-project/clang/test/AST/ast-print-openacc-compute-construct.cpp`
Covers standalone OpenACC compute constructs (`parallel`, `serial`, `kernels`) printed around `while(true)` bodies instead of loops. Important symbols are simple operands (`i`, `iPtr`, `array`, `arrayPtr`, `SomeB`) used to exercise control, mapping, async/wait, device selection, and reduction clauses; integration-wise this complements the combined-loop test by isolating compute-construct printing, with the same formatting-sensitivity risk.

## `sources/llvm-project/clang/test/AST/ast-print-openacc-data-construct.cpp`
Printer test for OpenACC data-region directives: `data`, `enter data`, `exit data`, and `host_data`, with `-Wno-source-uses-openacc` and deprecated-alias suppression enabled. It checks canonical clause spelling for `copy*`, `present*`, `no_create`, `deviceptr/attach/detach/delete`, `async/wait/finalize/if_present`, using `Var`, `i`, `iPtr`, `array`, `arrayPtr`; study note is that this file separates region-style data directives from compute directives, and risks cluster around clause reordering/normalization.

## `sources/llvm-project/clang/test/AST/ast-print-openacc-declare-construct.cpp`
Verifies AST printing for `#pragma acc declare` on globals, namespace members, static data, locals, parameters, and externs. Key configurations are `deviceptr`, `copyin`, `create(zero: ...)`, `present`, `device_resident`, and `link`; its integration role is to preserve source-faithful printing across declaration contexts, with risk around scope qualification and attribute attachment points.

## `sources/llvm-project/clang/test/AST/ast-print-openacc-init-construct.cpp`
Small printer regression for `#pragma acc init` forms. It exercises `device_type(*)`, `device_num(Int)`, `if(Int == 5)`, and a concrete device name (`radeon`); role is to lock normalized clause order for runtime-init directives, with low logic complexity but high dependence on exact printer text.

## `sources/llvm-project/clang/test/AST/ast-print-openacc-loop-construct.cpp`
Printer coverage for the standalone `#pragma acc loop` directive and nested loop-associated clauses. Important cases include `device_type/dtype`, `independent/seq/auto`, `private`, `collapse/tile`, `gang/worker/vector`, reductions, and interaction with enclosing `parallel/kernels/serial` pragmas; this is the loop-only counterpart to the combined-construct test, and it carries several known normalization edge cases such as `gang(i)` printing as `gang(num: i)`.

## `sources/llvm-project/clang/test/AST/ast-print-openacc-routine-construct.cpp`
Exercises printing of `#pragma acc routine` across free functions, lambdas, namespace-qualified entities, member functions, static members, and dependent template contexts. Key symbols are `Lambda`, `function`, `S`, `DepS<T>`, and `TemplFunc`; this file is important because it locks name qualification and template substitution in printed routine targets, with risks around dependent-name pretty-printing and attribute placement on lambdas versus declarations.

## `sources/llvm-project/clang/test/AST/ast-print-openacc-set-construct.cpp`
Covers canonical printing for the OpenACC `set` directive. It tests combinations of `default_async(Int)`, `if(...)`, `device_type(...)`, and `device_num(Int)`; integration role is narrow runtime-control coverage, and the main risk is clause ordering drift.

## `sources/llvm-project/clang/test/AST/ast-print-openacc-shutdown-construct.cpp`
Printer regression for `#pragma acc shutdown`, mirroring the `init` coverage. It verifies normalized output for wildcard and named `device_type`, optional `device_num`, and optional `if`; study note: this file exists mainly so init/shutdown printer paths cannot diverge silently.

## `sources/llvm-project/clang/test/AST/ast-print-openacc-update-construct.cpp`
Tests AST printing for `#pragma acc update` with `self/host/device` targets. Important clauses are `if_present`, `if`, `async`, multiple `wait(...)` forms, `device_type/dtype`, and list-item syntax including array sections; this locks printer behavior for update directives, with risk around multi-part wait clause formatting.

## `sources/llvm-project/clang/test/AST/ast-print-openacc-wait-construct.cpp`
Minimal regression for standalone `#pragma acc wait`. It covers `if(...)`, `async`, queue lists, and `devnum` variants over simple operands; integration role is to ensure the dedicated wait directive prints consistently with the embedded wait clauses tested elsewhere.

## `sources/llvm-project/clang/test/AST/ast-print-out-of-line-func.cpp`
C++ AST-printer test for out-of-line definitions of nested classes, operators, conversions, templates, explicit specializations, and nested template members. Symbols like `ns::Wrapper::Inner`, `TemplateRecord`, and `OuterTemplateRecord<T>::Inner<U>` are used to lock qualification syntax in printed declarations; risk centers on pretty-printer regressions for scopes, operators, and template prefix stacking.

## `sources/llvm-project/clang/test/AST/ast-print-overflow-behavior.cpp`
Regression for printing experimental overflow-behavior type attributes with `-fexperimental-overflow-behavior-types`. It checks that GNU spelling and shorthand spell as `__ob_trap` / `__ob_wrap` in AST output and survive round-tripping through printed source; integration role is attribute canonicalization, and the explicit diff run makes this sensitive to any printer instability.

## `sources/llvm-project/clang/test/AST/ast-print-packindexingexpr.cpp`
Tiny C++2c printer test for pack indexing syntax `params...[N]`. The only important symbol is template `foo`; role is to preserve new syntax in `-ast-print`, with the obvious risk that parser/printer support for fresh standard features changes shape.

## `sources/llvm-project/clang/test/AST/ast-print-pragmas.cpp`
Tests printing of non-OpenACC pragmas, mainly `#pragma clang loop` variants and MSVC `#pragma init_seg`. It verifies loop hint forms (`vectorize_width`, `interleave_count`, `vectorize/distribute/interleave/vectorize_predicate`) and Windows-specific translation of `init_seg(compiler)` to `.CRT$XCC`; integration-wise this covers frontend pragma canonicalization outside AST node attributes, with target- and mode-specific brittleness.

## `sources/llvm-project/clang/test/AST/ast-print-record-decl.c`
Large cross-language printer/LLVM regression for record declarations as `struct` or `union`, with optional C++ base lists via macros `KW` and `BASES`. It exercises attribute placement (`aligned`, `deprecated`, `may_alias`), self-references, decl groups, member pointers, out-of-line nested record definitions, and template default arguments; study note: comments call out known oddities in redecl linkage and implicit-attribute suppression, so this file is a dense map of record-printing edge cases.

## `sources/llvm-project/clang/test/AST/ast-print-sycl-unique-stable-name.cpp`
Checks AST printing for `__builtin_sycl_unique_stable_name` in templates and instantiated specializations under `-fsycl-is-device`. Important symbols are `WrappedInTemplate`, `Type`, and dependent forms `T`, `typename T::type`, `decltype(t.foo())`; role is to ensure printer preserves dependent spelling before and after instantiation.

## `sources/llvm-project/clang/test/AST/ast-print-vector-size-bool.c`
Single-purpose printer test that `_Bool` vector typedefs print with `ext_vector_type(32)`. Integration role is narrow type-printer coverage for boolean vector extensions.

## `sources/llvm-project/clang/test/AST/ast-printer-lambda.cpp`
Regression for lambda capture-list printing in C++17. It enumerates plain captures, defaults, init-captures, pack captures, `this`, and body printing inside `S::test1`; this is valuable because lambda syntax has many printing corner cases, especially mixed pack/init capture forms.

## `sources/llvm-project/clang/test/AST/atomic-expr.cpp`
AST-dump regression for builtin atomic expressions, both directly and through PCH serialization. `pr43370` and `foo` instantiate `__atomic_store_n` and `__atomic_compare_exchange_n` on arrays to verify `AtomicExpr` shape, implicit array-to-pointer decay, and argument order; risk is dump-format fragility, but it also guards serialization correctness.

## `sources/llvm-project/clang/test/AST/attr-annotate-type.c`
Confirms AST dump includes `[[clang::annotate_type]]` in printed type strings for variables and pointers. Comments note a known limitation: attribute arguments are not printed, so this is coverage for presence/placement rather than full fidelity.

## `sources/llvm-project/clang/test/AST/attr-counted-by-late-parsed-struct-ptrs.c`
Late-parse attribute regression for `__counted_by` on struct member pointers with `-fexperimental-late-parse-attributes`. It shows the successful decl-attribute case, including anonymous-struct `IndirectFieldDecl` resolution to `count`, and explicitly documents that type-position parsing is still missing; role is both regression coverage and executable documentation of current limits.

## `sources/llvm-project/clang/test/AST/attr-counted-by-or-null-late-parsed-struct-ptrs.c`
Same structure as the previous file, but for `__counted_by_or_null`. It verifies late parsing resolves field references in decl-attribute position and preserves the known TODO for type-attribute parsing; study note: compare this with the non-late-parsed variant to understand current attachment semantics.

## `sources/llvm-project/clang/test/AST/attr-counted-by-or-null-struct-ptrs.c`
General AST-dump coverage for `__counted_by_or_null` on struct pointers, with and without experimental late parsing. It exercises complete types, anonymous structs, type-position spelling, nested pointers, and function-pointer oddities, while comments call out current misparsing as declaration attributes and sema gaps; integration role is to pin down current AST behavior, even when behavior is known wrong.

## `sources/llvm-project/clang/test/AST/attr-counted-by-struct-ptrs.c`
Parallel to the previous file but for `__counted_by`. It captures the same important edge cases: anonymous-field indirection, type-position spelling being treated as declaration attributes, nested-pointer misattachment, and function-pointer acceptance that should likely be rejected; risk is that future fixes will intentionally break these expectations.

## `sources/llvm-project/clang/test/AST/attr-lifetime-capture-by.cpp`
Tests explicit and implicit `[[clang::lifetime_capture_by]]` propagation. It first checks a direct method attribute on `S::foo`, then relies on `[[gsl::Pointer()]]` types and STL-like `vector`/`map` declarations to verify inferred `LifetimeCaptureByAttr` on container APIs for pointer-like value types but not raw pointers or scalars; integration role is semantic attribute inference during template instantiation.

## `sources/llvm-project/clang/test/AST/attr-print-emit.cpp`
AST-printer regression for a wide spread of declaration attributes and their emitted parameter indices. It covers `assume_aligned`, `xray_log_args`, `alloc_size`, `format`, `nonnull`, ownership/type-tag attrs, GNU/C++11 `annotate`, and member-function index shifting due to implicit `this`; study note: this file is especially useful when changing attribute pretty-printing or parameter-number rebasing logic.

## `sources/llvm-project/clang/test/AST/attr-sized-by-late-parsed-struct-ptrs.c`
Late-parse regression for `__sized_by`, mirroring the `counted_by` file. It verifies decl-position attributes can resolve `count` even through anonymous-field indirection and documents that type-position parsing is still not late parsed.

## `sources/llvm-project/clang/test/AST/attr-sized-by-or-null-late-parsed-struct-ptrs.c`
Late-parse coverage for `__sized_by_or_null`. Same integration role and same current limitation as the other late-parsed bounds-attribute tests.

## `sources/llvm-project/clang/test/AST/attr-sized-by-or-null-struct-ptrs.c`
General AST coverage for `__sized_by_or_null` attachment and field-reference resolution. Important cases are anonymous structs, type-position spelling, nested pointers, and function pointers; like the `counted_by_or_null` test, comments intentionally preserve known AST/sema bugs as current behavior.

## `sources/llvm-project/clang/test/AST/attr-sized-by-struct-ptrs.c`
Non-`or_null` counterpart for `__sized_by`. It validates the current AST layout for declaration-attribute treatment, anonymous fields, and nested/function-pointer edge cases; future parser or sema fixes are the main risk to this file.

## `sources/llvm-project/clang/test/AST/attr-target-ast.c`
Very small dump regression ensuring malformed/combined `target("arch=hiss,arch=woof")` strings do not surface raw architecture names in AST output. Its role is negative coverage for target attribute canonicalization/filtering.

## `sources/llvm-project/clang/test/AST/attr-target-version.c`
AArch64-specific dump test for `target_version` and `target_clones`. It checks canonical feature-string normalization (`sve2-bitperm+sha2`, reordered `fp+lse+sha3`) and priority encoding (`+P0`...`+P7`), so it guards backend-facing attribute canonicalization rather than AST printing aesthetics.

## `sources/llvm-project/clang/test/AST/auto-pragma.cpp`
Regression that `#pragma GCC visibility push(hidden)` does not leak `VisibilityAttr` onto an `auto`-typed variable in the AST dump. Integration role is a narrow interaction check between pragmas and deduced variables.

## `sources/llvm-project/clang/test/AST/bitint-suffix.c`
C2x AST-dump test for `wb`/`uwb` literal suffix typing. It uses many `typeof(...)` typedefs to assert the exact `_BitInt(N)` or `unsigned _BitInt(N)` widths chosen for zero, negative zero, small literals, and values beyond `uintmax_t`; role is literal-type inference coverage.

## `sources/llvm-project/clang/test/AST/bitint-suffix.cpp`
C++ analogue of the previous test, using GNU-style `__wb`/`__uwb` spelling. It serves the same integration purpose but on the C++ tokenization/parsing path.

## `sources/llvm-project/clang/test/AST/builtins-arm-strex-rettype.c`
Target-specific regression confirming `__builtin_arm_strex` is typed as returning `int` on `thumbv7m-apple-darwin-eabi`. Minimal but ABI-relevant.

## `sources/llvm-project/clang/test/AST/c-casts.c`
C-only AST-dump regression for implicit and explicit pointer casts, especially qualifier-dropping `NoOp` casts and `char*` to `void*` `BitCast`s. It intentionally distinguishes C behavior from C++ behavior and is useful when touching `CheckAssignmentConstraints` or scalar-cast preparation.

## `sources/llvm-project/clang/test/AST/cc-modifier.cpp`
Syntax-only test for `%cc` inline-asm modifiers against function operands. It has no FileCheck output; role is simply to ensure AST/sema accepts the construct without diagnostics on the given triple.

## `sources/llvm-project/clang/test/AST/cfi-unchecked-callee.cpp`
Checks that `__attribute__((cfi_unchecked_callee))` survives from declaration to later definition and appears identically on both `FunctionDecl`s in the redeclaration chain. This is redecl-attribute propagation coverage.

## `sources/llvm-project/clang/test/AST/conditionally-trivial-smfs-2.cpp`
Small regression that a class template with a constructor template still gets the expected instantiated constructor in AST. `DefaultConstructibleWithTemplate<int>` is the focal symbol; role is to prevent omission/crash in conditionally trivial special-member analysis.

## `sources/llvm-project/clang/test/AST/conditionally-trivial-smfs.cpp`
Large JSON AST regression for class-template specializations whose special member functions are conditionally defaulted, deleted, or user-provided via `requires`. It checks `definitionData` flags (`isTrivial`, `isLiteral`, `copyCtor`, `moveAssign`, etc.) across default/copy/move ctor and assignment cases; integration role is semantic classification of class properties, with high brittleness to JSON schema or trait computation changes.

## `sources/llvm-project/clang/test/AST/const-fpfeatures.c`
LLVM IR regression for constant evaluation under `#pragma STDC FENV_ROUND` in C. It covers scalar, complex, integer-to-float, vector literals, and `__builtin_convertvector`, verifying that compile-time folded constants honor upward/downward rounding; this is more about constant evaluator/codegen interaction than AST shape.

## `sources/llvm-project/clang/test/AST/const-fpfeatures.cpp`
C++ counterpart to the previous file, with constexpr functions, lambdas, macros, templates, and explicit instantiations under changing rounding modes. It is a broad integration test for rounding mode capture during constant evaluation and template/lambda instantiation; study note: several sections ensure literal rounding is bound at definition/instantiation time rather than call site.

## `sources/llvm-project/clang/test/AST/constexpr-lambda-diagnostic.cpp`
Diagnostic regression for constexpr lambdas that fail constant evaluation. It checks note stacks for unnamed, nested, named, undeclared, and parameterized lambdas, both with the default and experimental constant interpreter; role is user-facing diagnostic quality rather than AST structure.

## `sources/llvm-project/clang/test/AST/constraints-explicit-instantiation.cpp`
Verifies explicit instantiation of a constrained class template instantiates the correct constrained member overloads. `A<N>::f` calls `canary1` or `canary2` depending on `requires`, and the checked template arguments indirectly prove candidate selection; risk is semantic changes in explicit-instantiation behavior for constrained members.

## `sources/llvm-project/clang/test/AST/coroutine-co_yield-source-range.cpp`
AST-dump regression for source ranges and lowering structure of `co_yield`, `co_return`, and `co_await` in a coroutine using visible `std-coroutine.h`. Important symbol is `Chat::promise_type`; integration role is preserving precise AST source locations for coroutine expressions.

## `sources/llvm-project/clang/test/AST/coroutine-locals-cleanup.cpp`
Checks AST cleanup structure around `co_await` inside `switch` cases. It verifies `ExprWithCleanups`, `CXXBindTemporaryExpr`, `MaterializeTemporaryExpr`, and awaiter calls are emitted in both cases for `Task::Awaiter`; this guards lifetime/cleanup lowering around coroutine temporaries.

## `sources/llvm-project/clang/test/AST/coroutine-source-location-crash.cpp`
Regression against an AST-dump crash for `co_await` source locations, including PCH deserialization. It uses a minimal awaitable `A` and coroutine return type `coro_t`; role is stability of coroutine AST dumping rather than semantic depth.

## `sources/llvm-project/clang/test/AST/cxx2c-variadic-friends.cpp`
C++2c test for variadic friend declarations and their AST/printer output. It covers multiple friend types in one declaration, friend packs, friend template declarations, and dependent qualified friends like `N::C<Ts>...`; integration role is new grammar coverage for friend pack expansion.

## `sources/llvm-project/clang/test/AST/deduction-guides.cpp`
AST-dump regression for generated and explicit deduction guides, especially when constructor parameters use dependent type aliases and inherited aliases. `HasDeductionGuide`, `HasDeductionGuideTypeAlias`, and `Derived` exercise both implicit guide generation and instantiated type-alias substitution; this is good study material for CTAD plumbing.

## `sources/llvm-project/clang/test/AST/dump.cpp`
Broad OpenMP AST-dump test. It covers `threadprivate`, `declare reduction`, `parallel for` clauses capturing members, `declare simd`, legacy versus begin/end `declare target`, and newer OpenMP 6.0 `enter/link/local` mapping forms; role is frontend AST node coverage for OpenMP directives, with version-gated expectations as the main maintenance risk.

## `sources/llvm-project/clang/test/AST/dynamic-alloc-lvalue.cpp`
PCH-only crash regression for serialization of `DynamicAllocLValue` APValues. The file is intentionally tiny: `const A &w = A{ new int(10) };` exists solely to ensure deserialization does not crash.

## `sources/llvm-project/clang/test/AST/explicit-base-class-move-cntr.cpp`
JSON AST regression for return-by-value initialization of derived objects with explicit versus implicit base constructors. `makeDerived1` and `makeDerived2` lock the exact tree of temporaries, base construction kind, and move/copy selection; this is valuable when touching aggregate/list initialization or base-subobject construction rules.

## `sources/llvm-project/clang/test/AST/explicit-instantiation-source-info.cpp`
Comprehensive AST-dump coverage for `ExplicitInstantiationDecl` source/type-location info across function templates, variable templates, class templates, members, nested classes/templates, arrays, `extern template`, deduced empty `<>`, and default template args. Key namespace is `ns`; integration role is preserving rich source-location info for explicit instantiations, not just semantic correctness.

## `sources/llvm-project/clang/test/AST/fixed-point-zero-init.cpp`
Simple constexpr regression for zero-initialization of `_Accum` arrays under `-ffixed-point`. It ensures constant evaluation sees zeroed elements correctly.

## `sources/llvm-project/clang/test/AST/fixed_point.c`
Large AST-dump test for fixed-point types and literals in C with `-ffixed-point`. It covers every signed/unsigned/saturated `_Accum`/`_Fract` spelling, mixes with qualifiers/`_Atomic`, typedef propagation, and many literal forms/exponents/rounding edge cases; role is both parser/type-printer coverage and fixed-point literal semantic validation.

## `sources/llvm-project/clang/test/AST/fixed_point_to_string.c`
Ensures `FixedPointLiteral` dumps print stable decimal values regardless of whether unsigned fixed-point uses padding bits. Integration-wise this is output normalization coverage across two frontend configuration modes.

## `sources/llvm-project/clang/test/AST/float16.cpp`
Extensive AST-dump coverage for `_Float16` and `__fp16` across namespaces, files, classes, templates, locals, literals, implicit casts, array initializers, and target option `-fnative-half-type`. It is both a type-system and conversion-behavior test, especially for mixed `_Float16`/`__fp16` arithmetic and AST differences when native half is enabled.

## `sources/llvm-project/clang/test/AST/function-alias.cpp`
Crash regression for function type comparison ignoring exception specs when a type alias is involved. `using F = int();` plus constexpr call flow through `g(F *p)` exercises `ASTContext::getFunctionTypeWithExceptionSpec` indirectly.

## `sources/llvm-project/clang/test/AST/gen_ast_dump_json_test.py`
Helper script that runs `clang -cc1 -ast-dump=json`, normalizes unstable fields (`0x...`, file paths), optionally filters subtrees by kind, and appends autogenerated `FileCheck` expectations back into test files. Important functions are `normalize`, `filter_json`, and `process_file`; risks include dependence on the first `RUN:` line format, the autogenerated-disclaimer convention, and raw JSON shape from clang.

## `sources/llvm-project/clang/test/AST/implicit-cast-dump.c`
Minimal AST-dump regression ensuring integer literal `0` becomes `NullToPointer` when passed to `void*` and `void* const` parameters. It is a narrow guard on implicit-cast classification.

## `sources/llvm-project/clang/test/AST/issue53742.cpp`
Syntax-only negative test for `new char[]()` without a deducible bound, expecting a diagnostic, while bounded `new bool[100]()` and `new char[100]()` remain valid. Role is regression coverage for array-new size deduction diagnostics.

## `sources/llvm-project/clang/test/AST/language_address_space_attribute.cpp`
Verifies OpenCL language address space attributes are understood and dumped consistently in GNU and C++11 attribute syntaxes, both before and after the base type. It covers `global`, `global_device`, `global_host`, `local`, `constant`, `private`, and `generic`; this is type-attribute attachment coverage.

## `sources/llvm-project/clang/test/AST/loop-recovery.cpp`
Parser recovery test for malformed `while/for/range-for/do/if/switch` conditions. It checks that AST dumping preserves surrounding statement structure and inserts `RecoveryExpr` where supported; study note: comments explicitly mark a few current limitations, so the file doubles as a recovery-behavior TODO list.

## `sources/llvm-project/clang/test/AST/ms-constexpr-new.cpp`
MSVC-compat AST-dump regression for `[[msvc::constexpr]]` on placement `operator new` and an attributed statement inside `construct_at`. It verifies both declaration-level and statement-level `MSConstexprAttr` nodes and uses `static_assert` to show the construct participates in constant evaluation.

## `sources/llvm-project/clang/test/AST/ms-constexpr.cpp`
Companion test for `[[msvc::constexpr]]` on ordinary and virtual functions plus attributed return statements inside `constexpr` wrappers. Important symbols are `f1`, `f2`, and `S1::{vm,cm}`; integration role is AST representation of MSVC-specific constexpr annotations under compatibility mode.

## `sources/llvm-project/clang/test/AST/multistep-explicit-cast-json.c`
Autogenerated JSON AST test for multi-step integral casts, comparing implicit return conversion and explicit C-style casts from `unsigned int`/`int` to `unsigned char`/`signed char`. It locks nested `ImplicitCastExpr`/`CStyleCastExpr` structure, `LValueToRValue`, `IntegralCast`, and `isPartOfExplicitCast`; this is very precise dump-schema coverage and therefore highly brittle by design.
