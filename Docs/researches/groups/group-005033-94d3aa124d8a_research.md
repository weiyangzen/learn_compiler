## `sources/llvm-project/clang/test/AST/multistep-explicit-cast-json.cpp`
JSON AST regression for multi-step integral casts in C++. It drives `%clang_cc1 -fsyntax-only -ast-dump=json` and checks `ImplicitCastExpr`, `CStyleCastExpr`, `CXXStaticCastExpr`, and `CXXFunctionalCastExpr`, including alias-preserving `qualType`/`desugaredQualType`, `castKind`, source ranges, and `isPartOfExplicitCast`; the main risk is brittle FileCheck coupling to JSON shape and token offsets, but it is a precise map of how explicit casts wrap inner implicit conversions.

## `sources/llvm-project/clang/test/AST/multistep-explicit-cast.c`
C AST-dump regression for distinguishing ordinary implicit conversions from implicit nodes inserted inside explicit C casts. The important contract is that plain `return x;` emits `ImplicitCastExpr` nodes without `part_of_explicit_cast`, while `(unsigned char)x` / `(signed char)x` mark only the inserted `LValueToRValue` under `CStyleCastExpr`; serialization through PCH is also covered, so this guards AST persistence as well as initial construction.

## `sources/llvm-project/clang/test/AST/multistep-explicit-cast.cpp`
C++ counterpart of the prior C test, expanded to `CStyleCastExpr`, `CXXStaticCastExpr`, and `CXXFunctionalCastExpr` plus type aliases. The notable detail is that the outer explicit cast nodes dump as `<NoOp>` while the real narrowing work appears in nested `ImplicitCastExpr <IntegralCast>` nodes flagged `part_of_explicit_cast`; this is easy to regress if AST dump formatting or cast classification changes.

## `sources/llvm-project/clang/test/AST/nested-array-init-loop-in-lambda-capture.cpp`
Crash/regression test for lambda capture of a nested array under the experimental constant interpreter. It compares `%clang_cc1 -fexperimental-new-constant-interpreter` against the reference interpreter with `-verify`; no AST checking is done, so its integration role is pure “must not diagnose / must not crash” coverage for array capture and lambda invocation.

## `sources/llvm-project/clang/test/AST/new-unknown-type.cpp`
AST recovery test for `new Unknown` expressions when the allocated type is invalid. It checks that parsing/semantic recovery produces `RecoveryExpr` plus `UnresolvedLookupExpr` around `foo(...)` calls, while unrelated valid declarations like `b::Bar` and `bar` still build correctly; risk area is error recovery accidentally dropping later AST or crashing on malformed `new` nodes.

## `sources/llvm-project/clang/test/AST/nrvo.c`
AST-dump test that C returns of local `struct A` objects are marked `nrvo`, including inside a block literal with `-fblocks`. Important symbols are `VarDecl ... nrvo`, the `ReturnStmt`, and the `LValueToRValue` cast on the returned variable; this is compiler-internal NRVO bookkeeping rather than codegen validation.

## `sources/llvm-project/clang/test/AST/overflow-behavior-keywords-ast.cpp`
Feature test for experimental overflow-behavior-qualified integer types. It verifies that attribute syntax `__attribute__((overflow_behavior(...)))` and keyword syntax `__ob_wrap` / `__ob_trap` both produce the same dumped type spelling (`'__ob_wrap int'`, `'__ob_trap int'`); the dependency is `-fexperimental-overflow-behavior-types`, so this is a language-extension AST surface test.

## `sources/llvm-project/clang/test/AST/overloaded-destructors.cpp`
JSON AST regression for destructor overload resolution constrained by `requires` clauses. `template struct A<N>` instantiations are checked for `definitionData` flags such as `trivial`, `nonTrivial`, `isLiteral`, `isTriviallyCopyable`, and `canPassInRegisters`, with separate expectations for Linux/Win32; risk is subtle propagation from selected destructor to class properties after constrained overload resolution.

## `sources/llvm-project/clang/test/AST/pr43983.cpp`
Small AST test for `_Alignas` on an anonymous struct member inside `struct B`. It confirms that `AlignedAttr` contains a folded `ConstantExpr` with value `64`; the integration role is preserving alignment-expression AST through dump and PCH serialization.

## `sources/llvm-project/clang/test/AST/pr47636.cpp`
Regression for rvalue-reference binding to array temporaries via list-init, at global, static local, and constexpr scopes. The key AST nodes are `ExprWithCleanups`, `MaterializeTemporaryExpr` extended by the reference variable, and `InitListExpr`; this guards lifetime-extension modeling for array temporaries.

## `sources/llvm-project/clang/test/AST/pragma-attribute-cxx-subject-match-rules.cpp`
Large pragma-attribute subject-matcher coverage test using `#pragma clang attribute push(..., apply_to = any(SUBJECT))` with many `-DSUBJECT=` configurations. It validates which declarations receive `AnnotateAttr` across namespaces, aliases, enums, records, fields, functions, variables, and predicate filters like `is_member`, `is_global`, `unless(is_union)`; risk is matcher routing or AST dump order drift, and the file doubles as a compact spec for subject rules.

## `sources/llvm-project/clang/test/AST/pragma-multiple-attributes-declspec.cpp`
Windows/MS-compatibility regression for applying multiple `__declspec` attributes via `#pragma clang attribute`. It checks that `func1` gets both `DLLExportAttr` and `NoInlineAttr` under `-fms-extensions -fms-compatibility`; this is a narrow pragma plumbing test for declspec lists.

## `sources/llvm-project/clang/test/AST/pragma-multiple-attributes.cpp`
Generic attribute-list counterpart to the previous file, covering GNU and C++11 attribute spellings. It ensures `#pragma clang attribute` can attach both `DisableSanitizerInstrumentationAttr` and `AnnotateAttr` to globals; risk is partial application of multi-attribute bundles.

## `sources/llvm-project/clang/test/AST/rdr6094103-unordered-compare-promote.c`
Minimal AST sanity test for builtin unordered comparison promotion. The run line pipes dumped AST through `grep ImplicitCastExpr | count 4`, so the purpose is only to ensure the builtin `__builtin_isgreater(x, y)` inserts the expected number of implicit casts, especially promoting `double` to `long double`.

## `sources/llvm-project/clang/test/AST/regression-new-expr-crash.cpp`
Crash/regression test mixing array `new` with a constant expression from a global array element and a separate lambda-in-`decltype` diagnostic. It uses `-fsyntax-only -verify`; the important point is that sema must reject the unevaluated lambda case while still safely handling the `new Foo[arr[0].a]` path.

## `sources/llvm-project/clang/test/AST/solaris-tm.cpp`
ABI/mangling regression for Solaris-specific treatment of `std::tm` and `std::ldiv_t` declared in `extern "C"` inside `namespace std`. LLVM IR symbol names are FileChecked for Solaris vs Linux triples, so the integration role is frontend ABI naming correctness rather than AST shape.

## `sources/llvm-project/clang/test/AST/sourceranges.cpp`
Broad AST source-range regression covering `new`, constructors, destructor member expressions, attributed declarations/statements, initializer-list temporaries, in-class initializers, delegating constructor init, and C++17-only cases. It is valuable as a “surface contract” file for source ranges and node kinds, but high-risk for churn because it checks many independent language features in one place.

## `sources/llvm-project/clang/test/AST/spurious-regparm.c`
ARM CMSE regression ensuring function-pointer attributes do not pick up a spurious `regparm 0`. The entire check is negative (`CHECK-NOT: regparm 0`) on a typedef using `cmse_nonsecure_call`; this is a targeted ABI-attribute dump test.

## `sources/llvm-project/clang/test/AST/static-compound-literals-crash.cpp`
Known-crash reproducer for C++20 static compound literals during codegen. Both namespaces exercise constant/static initialization paths involving compound literal arrays and self-referential evaluation; `not --crash` plus `expected-no-diagnostics` marks this as a bug tracker test, with the main study note being the FIXME that semantic acceptance still leads to backend failure.

## `sources/llvm-project/clang/test/AST/static-compound-literals-reeval.cpp`
Codegen check for successful compilation of a `constinit` object initialized from a compound literal, especially under ASAN-sensitive reevaluation paths. It FileChecks LLVM IR for a zero-initialized internal compound literal and documents a known wrong-value bug (`z.z` becomes `1` despite `z.y->r` being `0`), so this is part correctness test, part bug marker.

## `sources/llvm-project/clang/test/AST/static-compound-literals.cpp`
Syntax-only acceptance test for a constexpr object initialized from a compound literal array and then used in a boolean conversion path. It has no AST/FileCheck assertions; its role is regression coverage that this C++20 construct parses and semantically validates without diagnostics.

## `sources/llvm-project/clang/test/AST/template-implicit-vars.cpp`
AST dump/PCH regression for implicit range-for variables in template instantiation. The visible contract is that instantiating `f(1)` produces two `__range` and one each `__begin` / `__end` `VarDecl`s marked `implicit used`; this guards synthesized-variable creation and serialization.

## `sources/llvm-project/clang/test/AST/variadic-promotion.c`
AST regression for default argument promotions at a variadic call site. `variadic(3, *f16, f32, f64)` must insert `FloatingCast` to `double` for `__fp16` and `float`, while leaving `double` unchanged; this is a compact check of variadic ABI promotion semantics.

## `sources/llvm-project/clang/test/ASTMerge/APValue/APValue.cpp`
AST-merge stress test for constant evaluation payloads (`APValue`) across many kinds: integers, `__uint128_t`, floats, structs, bases, vectors, arrays, unions, member pointers, lvalues, `type_info`, and string literals. It is currently `XFAIL`, which signals that merged constant-value serialization/import is incomplete; still, the file documents the expected dumped shapes for a wide APValue matrix.

## `sources/llvm-project/clang/test/ASTMerge/anonymous-fields/Inputs/anonymous-fields1.cpp`
Input TU defining `class A` with two fields of distinct anonymous-struct types. Its role is to provide anonymous field layout/type identities for later AST merge, with the risk area being unnamed type matching.

## `sources/llvm-project/clang/test/ASTMerge/anonymous-fields/Inputs/anonymous-fields2.cpp`
Same base definition as the first input, plus `useA(A&)` accessing `a.f.foo` and `a.g.foo`. This forces imported anonymous field/member lookup to stay coherent after merge, not just the declarations themselves.

## `sources/llvm-project/clang/test/ASTMerge/anonymous-fields/test.cpp`
Harness that emits PCH for both anonymous-field inputs and merges them into an object build expecting no diagnostics. Integration-wise it validates ODR/import handling of repeated anonymous record fields and their member references.

## `sources/llvm-project/clang/test/ASTMerge/asm/Inputs/asm-function.cpp`
Input TU containing two functions with GNU inline asm, one using named operands and constraints (`"=la"`, `"0"`, `"c"`) and one simpler register move/increment asm. The important dependency is AST import support for `AsmStmt` details, especially constraints, clobbers, and labels.

## `sources/llvm-project/clang/test/ASTMerge/asm/test.cpp`
AST-merge harness importing the asm function TU and then calling the imported functions. Expected-no-diagnostics means the main contract is that inline asm nodes survive PCH import/merge well enough for sema and codegen preparation.

## `sources/llvm-project/clang/test/ASTMerge/attr/Inputs/FormatAttr.cpp`
Tiny attribute input declaring `foo` with GNU `__format__(__scanf__, 1, 2)`. It exists solely to exercise attribute import.

## `sources/llvm-project/clang/test/ASTMerge/attr/testFormatAttr.cpp`
Merge harness for the format-attribute input; it just runs `-ast-dump`. No FileCheck means the goal is a smoke test that format attributes do not create unsupported AST nodes or import failures.

## `sources/llvm-project/clang/test/ASTMerge/choose-expr/Inputs/choose.c`
Input TU with `_Static_assert` on `__builtin_choose_expr` in both true and false modes. It provides a compact constant-expression AST for merge/import validation.

## `sources/llvm-project/clang/test/ASTMerge/choose-expr/test.c`
Harness that PCH-emits and AST-merges the `__builtin_choose_expr` input expecting no diagnostics. This is sema/serialization coverage for a GNU builtin constant-expression form.

## `sources/llvm-project/clang/test/ASTMerge/class-template-partial-spec/Inputs/class-template-partial-spec1.cpp`
Rich partial-specialization source defining `TwoOptionTemplate`, `IntTemplateSpec`, namespace-nested `Parent`, `Child1`, and nested-class-template definitions in `Outer<X>::Inner0`. It deliberately seeds concrete variables whose instantiated types matter across merges, including consistent and inconsistent specializations, value-based NTTP behavior, and nested namespace references.

## `sources/llvm-project/clang/test/ASTMerge/class-template-partial-spec/Inputs/class-template-partial-spec2.cpp`
Companion TU with mostly matching templates but strategic divergences: different instantiated variable types (`X1`, `X4`, `Y3`), incompatible field type in `IntTemplateSpec<I, void*>`, and extra instantiations. It is the “destination” side for ODR and partial-specialization matching diagnostics.

## `sources/llvm-project/clang/test/ASTMerge/class-template-partial-spec/test.cpp`
Merge harness plus `static_assert`s proving that compatible imported partial specializations remain usable while FileCheck expects precise incompatibility warnings. Study focus is how AST merge diagnoses mismatched instantiated-variable declarations separately from mismatched template definitions.

## `sources/llvm-project/clang/test/ASTMerge/class-template/Inputs/class-template1.cpp`
Input TU for template-parameter-kind and specialization merge tests. It defines `X0` primary/specialized templates, forward declarations with type, non-type, and template-template parameters, and extern variables of instantiated template-pointer types.

## `sources/llvm-project/clang/test/ASTMerge/class-template/Inputs/class-template2.cpp`
Companion TU that intentionally changes parameter kinds/types (`int` vs `long`, typename vs template-template), extern variable instantiations, and a specialization field type (`X0<wchar_t>::member`). This is structured to trigger ODR/import diagnostics at both template signature and specialization-definition layers.

## `sources/llvm-project/clang/test/ASTMerge/class-template/test.cpp`
Merge harness asserting usable imported behavior (`getValue`) while FileCheck expects six warnings for template parameter incompatibilities, extern variable type mismatches, and specialization field divergence. It is a concentrated spec for AST merge’s class-template ODR diagnostics.

## `sources/llvm-project/clang/test/ASTMerge/class/Inputs/class1.cpp`
Input TU with simple structs/classes, enum `E`, constructors/destructor declarations in `C`, and friend declarations in `F1`/`F2`/`F3`. The source is designed to supply base-layout, enum-member, and friend-list information for cross-TU comparison.

## `sources/llvm-project/clang/test/ASTMerge/class/Inputs/class2.cpp`
Companion TU with mismatched `B::y` type, different `foo` return/type signature, extra enum enumerator, and missing friends in `F2`/`F3`. These differences drive ODR warning paths for records, enums, and friend declarations.

## `sources/llvm-project/clang/test/ASTMerge/class/test.cpp`
Merge harness expecting four warnings: `B` layout mismatch, enum `E` mismatch, and two friend-set mismatches. It also runs a `-Wno-odr -Werror` line, so a study note is that warning suppression is part of the contract, not just detection.

## `sources/llvm-project/clang/test/ASTMerge/class2/Inputs/class3.cpp`
Input TU for import of methods using `this`, temporary materialization, friend access, `static_assert`, and injected-class-name typedefs (`typedef class C2::C2 InjType`). This exercises semantic richness of imported class definitions, not just plain layout.

## `sources/llvm-project/clang/test/ASTMerge/class2/test.cpp`
Harness that imports `class3.cpp` and defines friend `C3` accessing private member `C2::x`. Expected-no-diagnostics means the merge must preserve friend relationships and private access semantics across TUs.

## `sources/llvm-project/clang/test/ASTMerge/codegen-body/Inputs/body1.c`
Input TU declaring `f` and defining `main` that calls it. This side provides a call site needing an imported body.

## `sources/llvm-project/clang/test/ASTMerge/codegen-body/Inputs/body2.c`
Companion TU defining inline `always_inline` `f`. It supplies the body/attributes expected to merge into the declaration-only TU.

## `sources/llvm-project/clang/test/ASTMerge/codegen-body/test.c`
Object-emission merge harness for the two body inputs. It verifies that imported function bodies remain codegen-usable, which is a stronger condition than syntax-only merge.

## `sources/llvm-project/clang/test/ASTMerge/codegen-exprs/Inputs/exprs1.c`
Simple enum constant-expression input covering char literal, parens, shifts, enum references, `sizeof`, and unsigned cast from `-1`. It exists to verify that expression trees used in enum initializers serialize/import faithfully.

## `sources/llvm-project/clang/test/ASTMerge/codegen-exprs/Inputs/exprs2.c`
Byte-for-byte matching companion to the first codegen-exprs input. Using identical definitions isolates merge stability from ODR mismatch handling.

## `sources/llvm-project/clang/test/ASTMerge/codegen-exprs/test.c`
Syntax-only merge harness for the matching enum-expression inputs. Its role is smoke-testing import of codegen-relevant constant expressions with no diagnostics.

## `sources/llvm-project/clang/test/ASTMerge/cxx-rewritten-binary-operator/Inputs/rbo.cpp`
Input TU defining a C++20 spaceship-enabled `A` and `foo(A,A)` using rewritten `<`. This is aimed at AST import support for rewritten binary operator nodes generated from `<=>`.

## `sources/llvm-project/clang/test/ASTMerge/cxx-rewritten-binary-operator/Inputs/std-compare.h`
Local miniature `<compare>` substitute defining `partial_ordering`, `weak_ordering`, `strong_ordering`, comparison friend operators, and conversions. It removes libc++ dependency while still generating the AST forms needed for rewritten-binary-operator tests; risk is that changes here alter many dependent synthesized operator nodes.

## `sources/llvm-project/clang/test/ASTMerge/cxx-rewritten-binary-operator/test.cpp`
Merge harness importing the rewritten-operator TU and checking only that no `unsupported AST node` appears. It is a targeted importer smoke test for newer C++20 comparison AST shapes.

## `sources/llvm-project/clang/test/ASTMerge/enum/Inputs/enum1.c`
Input TU defining matching and intentionally mismatching enums, plus a typedef’d anonymous enum. It seeds divergences in enumerator names, values, presence/absence, and later external variable declarations.

## `sources/llvm-project/clang/test/ASTMerge/enum/Inputs/enum2.c`
Companion TU with alternate definitions for `E2`–`E5` and a matching anonymous `E6`. Together with the first input it exercises enum ODR comparison and variable type compatibility diagnostics.

## `sources/llvm-project/clang/test/ASTMerge/enum/Inputs/enum3.c`
C23-specific input using fixed underlying enum types (`: int`, `: long`) and one enum without an explicit type. It exists to test merge semantics for underlying-type metadata.

## `sources/llvm-project/clang/test/ASTMerge/enum/Inputs/enum4.c`
Companion C23 input with opposite missing/fixed underlying types and an incompatible `: short`. This is the divergence source for underlying-type mismatch warnings.

## `sources/llvm-project/clang/test/ASTMerge/enum/test.c`
Merge harness for classic enum mismatches, expecting eight warnings across type-definition and external-variable incompatibilities. It documents that AST merge reports both the structural enum mismatch and each downstream conflicting variable declaration.

## `sources/llvm-project/clang/test/ASTMerge/enum/test2.c`
C23 underlying-type merge harness expecting three warnings. The important symbols are the notes distinguishing “missing fixed underlying type” from “declared with incompatible fixed underlying types”; this is about new standard metadata, not enumerator sets.

## `sources/llvm-project/clang/test/ASTMerge/exprs-cpp/Inputs/exprs3.cpp`
Large C++ expression-import corpus: literals, strings, booleans, floats, `nullptr`, designated init, throw/new/delete, casts, `dynamic_cast`, `offsetof`, default args, template type parms, expression traits, array traits, constexpr lambdas, and lambda-in-template member code. It is a broad source of AST node diversity for merge/import rather than a focused semantic test.

## `sources/llvm-project/clang/test/ASTMerge/exprs-cpp/test.cpp`
Harness that imports `exprs3.cpp` and exercises the imported declarations via `static_assert`s and calls. Expected-no-diagnostics means the key role is end-to-end usability of imported expression-heavy definitions.

## `sources/llvm-project/clang/test/ASTMerge/exprs/Inputs/exprs1.c`
C version of the enum-expression corpus used for plain expression import. The constants cover several constant-expression node kinds with no intended mismatches.

## `sources/llvm-project/clang/test/ASTMerge/exprs/Inputs/exprs2.c`
Matching companion TU to `exprs1.c`. It exists to verify benign merge of identical C expression AST.

## `sources/llvm-project/clang/test/ASTMerge/exprs/test.c`
Syntax-only merge harness for the matching C expression inputs. This is straightforward importer smoke coverage for enum initializer expressions.

## `sources/llvm-project/clang/test/ASTMerge/function-cpp/Inputs/function-1.cpp`
Input TU defining a constexpr function template `add` and an explicit specialization for `int`. This is meant to test template-function import and overload/specialization behavior.

## `sources/llvm-project/clang/test/ASTMerge/function-cpp/test.cpp`
Merge harness currently marked `XFAIL`; it expects `add(1,2)==5` from the specialization and documents missing support for templated function overload import. The study note is explicit: function-template specialization import is incomplete.

## `sources/llvm-project/clang/test/ASTMerge/function/Inputs/function1.c`
Input TU with several function declarations covering old-style/modern prototypes and an attributed function. It supplies baseline signatures for merge comparison.

## `sources/llvm-project/clang/test/ASTMerge/function/Inputs/function2.c`
Companion TU that changes parameter types, prototype forms, linkage (`static`), and uses a typedef alias. It is set up so only certain declarations should be diagnosed as incompatible.

## `sources/llvm-project/clang/test/ASTMerge/function/test.c`
Merge harness checking two specific warnings (`f1`, `f3`) and matching them both in FileCheck output and `-verify` annotations. This documents AST merge’s function-signature compatibility rules, including that some differences are tolerated while others are not.

## `sources/llvm-project/clang/test/ASTMerge/generic-selection-expr/Inputs/generic-type.c`
C11 input using `_Generic` over types rather than variables inside `_Static_assert`. It exercises serialization/import of generic-selection expressions in type form.

## `sources/llvm-project/clang/test/ASTMerge/generic-selection-expr/Inputs/generic.c`
C11 input using `_Generic` on actual expressions/variables. It complements the prior file by covering expression-driven generic selection.

## `sources/llvm-project/clang/test/ASTMerge/generic-selection-expr/Inputs/generic.cpp`
C++03 input embedding `_Generic` in a template, which is unusual but supported in Clang as an extension. Its role is importer coverage for dependent generic-selection AST.

## `sources/llvm-project/clang/test/ASTMerge/generic-selection-expr/test-type.c`
Harness for importing the type-based `_Generic` input with expected-no-diagnostics. It is a simple parser/AST importer smoke test.

## `sources/llvm-project/clang/test/ASTMerge/generic-selection-expr/test.c`
Harness for importing the expression-based `_Generic` input. No diagnostics are expected; the contract is successful constant-expression preservation.

## `sources/llvm-project/clang/test/ASTMerge/generic-selection-expr/test.cpp`
C++ harness for importing the templated `_Generic` input. This validates cross-language importer handling of extension AST nodes in a dependent context.

## `sources/llvm-project/clang/test/ASTMerge/inheritance/Inputs/inheritance-base.cpp`
Input TU defining base class `A` with a user-defined constructor. It supplies inheritance metadata and constructor availability for the merge consumer.

## `sources/llvm-project/clang/test/ASTMerge/inheritance/test.cpp`
Harness that imports `A` and defines derived `B` forwarding to `A(_a)`. Expected-no-diagnostics means imported base constructors and inheritance relations must remain semantically usable.

## `sources/llvm-project/clang/test/ASTMerge/init-ctors/Inputs/init-ctors-classes.cpp`
Input TU defining `A_base` and derived `A` with base/member/anonymous-field/array initializers. It is specifically about constructor-initializer AST richness: base init, field init, anonymous struct member init, and brace-init arrays.

## `sources/llvm-project/clang/test/ASTMerge/init-ctors/test.cpp`
Harness importing the initializer-heavy classes and constructing `A a(0)` inside `B::method_1`. This validates that imported ctor-init structures survive sufficiently for semantic use.

## `sources/llvm-project/clang/test/ASTMerge/injected-class-name-decl/Inputs/inject1.cpp`
Primary template declaration `template<class X> class C { static X x; };` used to test injected-class-name handling. The key symbol is the static data member declared via the injected class name context.

## `sources/llvm-project/clang/test/ASTMerge/injected-class-name-decl/Inputs/inject2.cpp`
Out-of-class definition `template<class X> X C<X>::x;` relying on the imported injected-class-name declaration. This is the consumer side of the merge test.

## `sources/llvm-project/clang/test/ASTMerge/injected-class-name-decl/test.cpp`
Object-emission merge harness for the injected-class-name inputs. Expected-no-diagnostics means the importer correctly reconstructs the class context needed for out-of-class member definitions.

## `sources/llvm-project/clang/test/ASTMerge/macro/Inputs/macro1.h`
Header defining `VoidRef` and a prototype using `_Nullable` annotations. It is notable because nullability plus macro/include context often affects source-location and type-import edge cases.

## `sources/llvm-project/clang/test/ASTMerge/namespace/Inputs/namespace1.cpp`
Input TU with mergeable namespace declarations, a conflicting namespace variable type, a namespace alias, and a template base class used later for unresolved `using` imports. It provides several namespace-scoped entities whose identities must survive merging.

## `sources/llvm-project/clang/test/ASTMerge/namespace/Inputs/namespace2.cpp`
Companion TU expanding namespaces, adding inline namespaces, aliases, `using` declarations, `using namespace`, and a derived template that names members from an imported dependent base. This is a concentrated namespace/import stress file.

## `sources/llvm-project/clang/test/ASTMerge/namespace/test.cpp`
Harness that verifies imported namespace alias usability (`TestAliasName::z`, `ContainsInline::z`) and successful instantiation of a dependent-base `using` scenario, while expecting one warning for conflicting `N3::z` types. Study note: it tests both semantic name lookup and ODR diagnostics together.

## `sources/llvm-project/clang/test/ASTMerge/std-initializer-list/Inputs/il.cpp`
Minimal definition of `std::initializer_list` and a global `IL = {1,2,3,4}`. It exists to generate initializer-list AST/import state without relying on the standard library.

## `sources/llvm-project/clang/test/ASTMerge/std-initializer-list/test.cpp`
Merge harness checking only that no `unsupported AST node` occurs after importing the initializer-list TU. This is a narrow importer smoke test for `InitListExpr`/`CXXStdInitializerListExpr`-related structures.

## `sources/llvm-project/clang/test/ASTMerge/struct/Inputs/struct1.c`
Large C struct/union mismatch corpus covering typedef aliases, field-type mismatches, tag-kind changes, missing/extra fields, bit-field width/bitfield-vs-field mismatches, incomplete types, nested named/unnamed aggregates, and deep anonymous subrecords. It is the “source” side of extensive ODR diagnostics for C record merging.

## `sources/llvm-project/clang/test/ASTMerge/struct/Inputs/struct2.c`
Companion TU with matching and intentionally divergent definitions corresponding to `struct1.c`. The differences are chosen to test field-level comparison, nested anonymous type identity, and variable incompatibility diagnostics built atop structural mismatches.

## `sources/llvm-project/clang/test/ASTMerge/struct/test.c`
Merge harness expecting 20 warnings across record definitions and external variables. It is one of the strongest specs for AST merge record comparison, especially for anonymous nested aggregates where path-sensitive note text includes synthesized unnamed-type locations.

## `sources/llvm-project/clang/test/ASTMerge/typedef/Inputs/typedef1.c`
Simple typedef input declaring `Typedef1`, `Typedef2`, and globals `x1`, `x2`. It provides the baseline type aliases.

## `sources/llvm-project/clang/test/ASTMerge/typedef/Inputs/typedef2.c`
Companion typedef input changing `Typedef2` from `int` to `double` while keeping names the same. This isolates typedef-alias incompatibility effects on external variables.

## `sources/llvm-project/clang/test/ASTMerge/typedef/test.c`
Merge harness expecting a single warning for `x2`’s incompatible aliased type. The important point is that the diagnostic speaks through typedef spelling and resolved aka type.

## `sources/llvm-project/clang/test/ASTMerge/unnamed_fields/Inputs/il.cpp`
Input TU creating a lambda that captures `X`, `Y`, and `Z`; the closure type will contain unnamed fields for captures. It exists to test import of anonymous capture fields and their synthesized layout.

## `sources/llvm-project/clang/test/ASTMerge/unnamed_fields/test.cpp`
Harness ensuring imported lambda-capture fields do not spuriously trigger incompatible unnamed-field warnings (`bool` vs `int`). This is a negative regression test for closure-field matching.

## `sources/llvm-project/clang/test/ASTMerge/var-cpp/Inputs/var1.cpp`
C++17 variable-template corpus defining `my_pi`, a specialization for `char`, member variable templates in `Wrapper`, a partial specialization for pointer types, and an explicit specialization for `Wrapper<float>::my_const<const char*>`. It covers importer handling of variable templates at namespace and class scope.

## `sources/llvm-project/clang/test/ASTMerge/var-cpp/test.cpp`
Harness importing the variable-template definitions and asserting values/specializations. Expected-no-diagnostics means the imported variable-template instantiations must remain semantically evaluable.

## `sources/llvm-project/clang/test/ASTMerge/var/Inputs/var1.c`
Input TU with pointer globals, an included header-provided `double x2`, and arrays with fixed and incomplete bounds. It forms the first half of variable-type/bound compatibility testing.

## `sources/llvm-project/clang/test/ASTMerge/var/Inputs/var1.h`
Included declaration of `double x2`. Its main role is to ensure diagnostics can point through include stacks when merge finds an incompatible variable type.

## `sources/llvm-project/clang/test/ASTMerge/var/Inputs/var2.c`
Companion TU changing `x1`, `x2`, and some array bounds/completeness. It drives external-variable mismatch diagnostics including array-type incompatibility.

## `sources/llvm-project/clang/test/ASTMerge/var/test.c`
Merge harness expecting three warnings for pointer-type mismatch, included-header mismatch, and array bound mismatch, with include-stack-aware notes. This is a compact spec for variable compatibility diagnostics across merged TUs.

## `sources/llvm-project/clang/test/ASTSYCL/ast-dump-sycl-kernel-call-stmt.cpp`
Comprehensive AST-dump regression for synthesized `SYCLKernelCallStmt` / `UnresolvedSYCLKernelCallStmt` bodies created by `[[clang::sycl_kernel_entry_point(... )]]`. It checks host/device modes, PCH serialization, templated and explicit specializations/instantiations, argument forwarding, outlined function generation, mangled kernel-name string literals, member `sycl_kernel_launch`, and incomplete parameter-type handling; this is a core frontend contract for SYCL kernel-entry lowering.

## `sources/llvm-project/clang/test/ASTSYCL/ast-dump-sycl-kernel-entry-point.cpp`
Companion AST test focused on the attribute itself rather than the synthesized call statement. It validates `SYCLKernelEntryPointAttr` on plain functions, aliases, templates, explicit instantiations, repeated declarations, and explicit specializations, while also documenting current incorrect attribute inheritance via FIXME blocks.

## `sources/llvm-project/clang/test/ASTSYCL/ast-print-sycl-kernel-call.cpp`
AST-print regression ensuring the synthetic SYCL machinery is not printed as implementation noise. The printed source should show a normal template member with `kernel();` and a concrete specialization call site; this guards pretty-printer behavior for attributed SYCL entry points.

## `sources/llvm-project/clang/test/Analysis/ArrayBound/assumption-reporting.c`
Static analyzer note-quality test for `security.ArrayBound`. It checks how optimistic in-bounds assumptions are surfaced only when relevant to a later report, covering plain arrays, pointer-to-middle, signed/unsigned bounds, different element views (`char*`, `int*`), heap extents, and cross-checker triggering; study focus is diagnostic phrasing and interesting-symbol tracking rather than just bug presence.

## `sources/llvm-project/clang/test/Analysis/ArrayBound/assumptions.c`
Range-inference test for the analyzer’s optimistic assumptions after potentially in-bounds subscripts. `clang_analyzer_value` is used to confirm constrained ranges across signed/unsigned integer kinds and static vs malloc-backed extents; this is about symbolic range math correctness inside the checker.

## `sources/llvm-project/clang/test/Analysis/ArrayBound/brief-tests.c`
Broad bug-presence regression suite for `security.ArrayBound` with minimal note checking. It spans constant and symbolic indices, strings, pointer arithmetic, multidimensional arrays, symbolic regions, signed-to-unsigned corner cases, partial-struct overlays, and VLA limitations; several `FIXME` comments document known false negatives or modeling gaps.

## `sources/llvm-project/clang/test/Analysis/ArrayBound/cplusplus.cpp`
C++-specific ArrayBound coverage using `new[]`, multidimensional `new`, references, and after-the-end reference formation. It validates that C++ allocation regions and reference semantics feed the same bound checker correctly, with one study note that path splitting after reference creation can hide a would-be warning.

## `sources/llvm-project/clang/test/Analysis/ArrayBound/verbose-tests.c`
Detailed diagnostic-text suite for ArrayBound, checking exact wording for underflow/overflow, byte-offset vs element-index reporting, taint-aware diagnostics, after-the-end pointer formation, scalar-as-single-element treatment, struct-field arrays, converted element types, heap/alloca regions, and symbolic extents. This file is the best visible spec for how the checker explains memory-region identity and access position to users.

## `sources/llvm-project/clang/test/Analysis/ArrayDelete.cpp`
Analyzer regression for `cplusplus.ArrayDelete`, tracking dynamic type information through upcasts/downcasts before `delete[]`. The key contract is warning only when an array of derived objects is deleted through a base-class pointer type that does not match the allocated array element type, with note trails on each cast step.

## `sources/llvm-project/clang/test/Analysis/CFContainers-invalid.c`
No-crash analyzer regression for the CoreFoundation container pointer-sized-values checker when CF APIs are declared with unexpected signatures. It purposely gives underspecified `CFArrayCreate`/`CFDictionaryCreate`/`CFSetCreate` declarations; the value is robustness against malformed API models, not semantic checking.

## `sources/llvm-project/clang/test/Analysis/CFNumber.c`
Analyzer test for `osx.coreFoundation.CFNumber` plus retain-count tracking. It checks width-mismatch diagnostics in both `CFNumberCreate` and `CFNumberGetValue`, plus ownership behavior influenced by `cf_returns_retained` / `cf_returns_not_retained`; this is about API-model correctness for CoreFoundation numeric boxing.

## `sources/llvm-project/clang/test/Analysis/CGColorSpace.c`
Retain-count analyzer regression for `CGColorSpaceCreateDeviceRGB`, `Retain`, and `Release`. It checks a leak in `f` and balanced retain/release in `fb`; the main integration role is CoreGraphics ownership modeling.

## `sources/llvm-project/clang/test/Analysis/CheckThatArraySubsciptNodeIsNotCollected.cpp`
Regression for analyzer exploded-graph node reclamation accidentally dropping array-subscript-origin notes. The loop with global `index` forces graph growth so the final null-dereference report must still retain origin notes from `array[index] = foo()`; this is infrastructure coverage for path-note preservation.

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/assignment-to-refptr.cpp`
WebKit checker no-warning test ensuring assignment into a `RefPtr` loop variable counts as safe ownership. `removeDetachedChildren` repeatedly assigns `child = child->nextSibling()`; the checker must recognize `RefPtr` as making the call argument safe.

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/binding-to-refptr.cpp`
WebKit `UncountedCallArgsChecker` test for structured bindings involving `RefPtr` and `WeakPtr`. The pair/tuple protocol lets `auto [a,b]` unpack ownership-bearing values; warnings are expected only on calls through unpacked `WeakPtr` bindings, so the risk area is ownership classification after decomposition.

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/call-args-checked-const-member.cpp`
WebKit `UncheckedCallArgsChecker` regression covering const/non-const `CheckedPtr`, `CheckedRef`, and `std::unique_ptr` members, including helper methods that lazily initialize const members via `const_cast`. The test distinguishes safe patterns (`ensureObj3`, `ensureObj6`) from unsafe ones (`m_obj2`, `badEnsureObj4`), so its value is in modeling whether returned references/pointers remain checked or become potentially unchecked after control flow.
