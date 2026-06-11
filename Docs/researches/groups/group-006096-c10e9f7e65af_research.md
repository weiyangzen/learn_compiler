## `sources/llvm-project/clang/test/SemaTemplate/temp_arg_template_p0522.cpp`
Purpose: `-verify` regression for template-template argument matching after P0522/C++20. Key symbols are matcher shells such as `Ti`, `TPi`, `tT0`, `TInt`, and namespaces covering integer params, packs, dependent non-type params, `auto`/`decltype(auto)`, and specific GH regressions; integration is pure Sema via `%clang_cc1 -std=c++20`. Risks/study: backward-compat pack matching, conversion/narrowing diagnostics for non-type parameters, and multiple `FIXME` comments marking unsettled behavior.

## `sources/llvm-project/clang/test/SemaTemplate/temp_arg_type.cpp`
Purpose: validates `[temp.arg.type]` rules for type template arguments, local/unnamed types, function types, and C++17 `noexcept(B)` deduction. Important symbols are `A`, `Array`, and the `deduce_noexcept` namespace; dependencies are language-mode-specific `-verify` runs. Risks/study: pre-C++11/17 compatibility warnings, defect-resolution behavior around `noexcept`, and explicit-instantiation ambiguity.

## `sources/llvm-project/clang/test/SemaTemplate/temp_class_order.cpp`
Purpose: checks partial-specialization ordering and ambiguity resolution for class templates. `X1` encodes increasingly specialized pointer forms; `X2` creates overlapping partials to force ambiguity notes. Integration role is a narrow Sema regression for specialization ordering; study the array-size assertions and the ambiguous `X2<int*, int*>` case.

## `sources/llvm-project/clang/test/SemaTemplate/temp_class_spec.cpp`
Purpose: broad partial-specialization coverage using trait-like templates (`is_pointer`, `is_const`, `remove_extent`, etc.) plus invalid/redefinition cases. Important symbols are many primary/partial templates and the later `A`/`A0`/`Foo` error cases; integration is compile-time validation through array extents and expected diagnostics. Risks/study: non-deduced contexts, substitution into specialization argument lists, and crash-regression sections that ensure invalid code does not break AST/layout code.

## `sources/llvm-project/clang/test/SemaTemplate/temp_class_spec_blocks.cpp`
Purpose: block-pointer analogue of function-type partial-specialization traits, enabled by `-fblocks`. Key symbols are `is_unary_block` and `is_unary_block_with_same_return_type_as_argument_type`; integration is simple positive coverage with `expected-no-diagnostics`. Study note: it ensures block syntax participates in template partial matching like function pointers.

## `sources/llvm-project/clang/test/SemaTemplate/temp_class_spec_neg.cpp`
Purpose: negative tests for invalid partial specializations under `[temp.class.spec]`. Symbols include namespace-qualified specialization `N::M::A<T*>`, arithmetic non-deducible patterns (`A<I+5, I*2>`), default arguments on partials, and unusable/non-deducible specializations. Risks/study: this file is about rejecting illegal forms, especially “does not specialize”, “cannot be deduced”, and namespace-placement rules.

## `sources/llvm-project/clang/test/SemaTemplate/temp_explicit.cpp`
Purpose: verifies explicit instantiation syntax, duplicate detection, namespace-placement rules, and that instantiations force member/template definitions. Key coverage areas are `X0`..`X9`, member-class instantiations in `N2`, and invalid explicit specialization syntax. Risks/study: interaction with prior declarations/specializations, when explicit instantiation has “no effect”, and pre-C++11 warning-vs-error differences.

## `sources/llvm-project/clang/test/SemaTemplate/temp_explicit_cxx0x.cpp`
Purpose: C++11-specific reduced regression for explicit-instantiation placement. Symbols are `N1::X0`, `N1::Inner::X1`, and global `X2`; integration is verifying modern-mode errors for out-of-namespace explicit instantiations. Study note: this is the compact follow-up to legacy-warning behavior tested in `temp_explicit.cpp`.

## `sources/llvm-project/clang/test/SemaTemplate/temp_func_order.cpp`
Purpose: exercises function-template partial ordering through overload resolution. Symbols `f0`..`f6`, template `A`, and conversion operators in `CrazyFun` create cases where pointer/reference patterns or template arguments make one overload more specialized or ambiguous. Risks/study: ambiguous mixed-pointer cases (`f3`, `f5`) and class-template conversion selection.

## `sources/llvm-project/clang/test/SemaTemplate/template-args-deduction-aggregates.cpp`
Purpose: regression for aggregate template-argument deduction in C++20 with inherited bases and packs. `B : S<Args...>, Args...` plus `B b{S<T, U>{}}` is the whole signal. Integration role is tiny but specific: ensure no-diagnostic deduction through aggregate initialization.

## `sources/llvm-project/clang/test/SemaTemplate/template-class-traits.cpp`
Purpose: checks `__is_polymorphic` on a class template inheriting a virtual base-like type. Important symbols are `HasVirt` and `InheritPolymorph<T>`; integration is a single compile-time array assertion. Study note: this is builtin trait coverage rather than user-visible template semantics.

## `sources/llvm-project/clang/test/SemaTemplate/template-decl-fail.cpp`
Purpose: negative parsing/Sema tests for illegal template declarations on `typedef`, `enum`, and malformed function syntax. Important points are the forbidden `template<typename T> typedef`, templated enum attempt, and odd `enum e0 f0(...)` declaration. Integration role is parser+Sema error coverage; risks are mainly diagnostic quality.

## `sources/llvm-project/clang/test/SemaTemplate/template-friend-definition-in-template.cpp`
Purpose: validates friend function-template definitions inside class templates and later use/explicit instantiation. Symbols are `foo1`, `foo2`, and templates `A`/`B` whose friend definitions return the enclosing non-type parameter `A1`. Study note: checks both ADL-usable injected friends and explicit instantiation of the friend template.

## `sources/llvm-project/clang/test/SemaTemplate/template-id-expr.cpp`
Purpose: large regression suite for template-id expressions and the `template` disambiguator in dependent/non-dependent contexts. Key symbols are `isa`, `X0`, `Y0`/`Y1`/`Y2`, alias template `D`, and several PR namespaces about non-function templates. Risks/study: distinguishes real template-ids from lookalikes, enforces “use `template`” only where needed, and stress-tests diagnostics when a dependent name instantiates to the wrong entity kind.

## `sources/llvm-project/clang/test/SemaTemplate/template-id-printing.cpp`
Purpose: AST-printing test ensuring template-id syntax is preserved correctly in printed output across expression node kinds. It covers qualified `DeclRefExpr`, `MemberExpr`, unresolved lookups, and dependent-scope forms. Integration role is printer stability, not semantic correctness; FileCheck anchors exact textual forms like `template foo<int>`.

## `sources/llvm-project/clang/test/SemaTemplate/trailing-return-short-circuit.cpp`
Purpose: verifies constrained-template short-circuiting in `requires` clauses, including equivalent behavior on a normal declaration and a trailing-return-style declaration. Symbols are `Foo`, `TrailingReturn`, `HasValue`, and `HasValueLarge`; expected notes pin which sub-constraint failed. Study note: the core risk is eagerly instantiating `T::value` when `sizeof(T) > 2` should already satisfy the disjunction.

## `sources/llvm-project/clang/test/SemaTemplate/type_pack_element.cpp`
Purpose: AST-dump and semantic test for builtin alias template `__type_pack_element` in C++23. `test1`..`test4` and partial specializations `B`/`C`/`D`/`E` validate both dependent/non-dependent AST representation and matching behavior. Risks/study: dependent pack expansion printing, specialization matching with builtin alias sugar, and ambiguity boundaries.

## `sources/llvm-project/clang/test/SemaTemplate/typename-specifier-2.cpp`
Purpose: checks `typename` with dependent nested templates and layered typedef extraction. Symbols are `bind_metafun`, `add_pointer`, and `extract_type_type`; integration is mainly positive use plus one pointer-type mismatch diagnostic. Study note: this file is a compact example of `MetaFun::template apply<T>` and chained `typename` resolution.

## `sources/llvm-project/clang/test/SemaTemplate/typename-specifier-3.cpp`
Purpose: regression coverage for `typename` in expression-like contexts, missing `template`, and pre-/post-C++17 parsing differences. Important areas are `a<T>::b`, invalid `typename T::a`, PR12884 dependent nested template names, and alias-preservation diagnostics in `preserve_keyword`. Risks/study: this file is about parser disambiguation, extension warnings, and keeping `typename` text stable in diagnostics.

## `sources/llvm-project/clang/test/SemaTemplate/typename-specifier-4.cpp`
Purpose: more dependent `typename`/`template` coverage around metafunction composition, redeclarations, ambiguous inherited types, and dependent using-declarations. Symbols include `metafun_apply2`, `swap_and_apply2`, `X0::Inner`, PR6268’s out-of-line dependent member definition, and `rdar8740998`/`rdar9068589`. Risks/study: ambiguous base lookup, dependent using declarations that resolve to values, and correct placement of both `typename` and `template`.

## `sources/llvm-project/clang/test/SemaTemplate/typename-specifier.cpp`
Purpose: primary regression file for `typename` semantics in and out of templates, including missing-`typename` diagnostics and MSVC-extension behavior. It uses local `N::A/B/C`, dependent wrappers `X`, `Y`, `D`..`H`, and namespaces that distinguish type-vs-expression parsing. Risks/study: this is diagnostic-heavy; good places to study are omitted `typename` in template arguments, base-dependent names, and expression ambiguity like `T::type_or_int * x`.

## `sources/llvm-project/clang/test/SemaTemplate/typo-dependent-name.cpp`
Purpose: typo-correction regression around dependent names that syntactically resemble template-ids. `X` shows a dependent `inner` name that cannot be typo-corrected eagerly; `Y` shows a non-existent member that can be corrected to `Inner`. Study note: the main risk is over-eager typo correction changing parse meaning in dependent contexts.

## `sources/llvm-project/clang/test/SemaTemplate/typo-template-name.cpp`
Purpose: typo-correction tests when a non-template is followed by template arguments. It covers namespace lookup, member lookup, local variables shadowing templates, and contexts where no correction should be suggested. Integration role is user-facing diagnostic quality for template-name mistakes; risks are false-positive corrections, especially on member expressions.

## `sources/llvm-project/clang/test/SemaTemplate/typo-variadic.cpp`
Purpose: tiny regression ensuring typo recovery does not mis-handle variadic-looking `s...` at global scope. There are no supporting symbols beyond the ill-formed expression `m(s...)`. Study note: this is parser/diagnostic hardening, not template semantics proper.

## `sources/llvm-project/clang/test/SemaTemplate/undeclared-template.cpp`
Purpose: checks diagnostics when an undeclared template name appears in variable and function template declarations. `notdefined<T::any>` is used in contexts where Clang currently diagnoses differently, and the comments call out missing disambiguation improvements. Risks/study: current behavior is intentionally imperfect; the file documents those parser limitations.

## `sources/llvm-project/clang/test/SemaTemplate/undefined-template.cpp`
Purpose: warning coverage for required instantiations of declared-but-undefined template entities under `-Wundefined-func-template`. `C1` and nested `C2` expose static vars, functions, members, member templates, and extern-template declarations to show when warnings are suppressed versus emitted. Risks/study: explicit-instantiation declarations as suppression mechanism, nested-template cases, and the `system_header` include path that should not spuriously warn.

## `sources/llvm-project/clang/test/SemaTemplate/unresolved-construct.cpp`
Purpose: regression that unresolved dependent constructs around move assignment and function templates should parse and type-check without diagnostics. Symbols are movable class `A` and template `f(T)` assigning `a = f(t)`. Integration role is preventing crashes/misparses in dependent return-expression handling.

## `sources/llvm-project/clang/test/SemaTemplate/unused-variables.cpp`
Purpose: ensures `-Wunused` warnings in templates fire only for instantiated unused locals with destructor behavior respected. `f` and `g` create used/unused pairs, and only `g<X0, X1>` is explicitly instantiated. Study note: this is a template-instantiation gating check for warnings.

## `sources/llvm-project/clang/test/SemaTemplate/using-decl.cpp`
Purpose: positive regression for `using` declarations inside templated/generic contexts in C++20. It covers a generic lambda importing an enum constant and `using enum` inside a template. Integration role is syntactic/semantic acceptance of modern `using` features under instantiation.

## `sources/llvm-project/clang/test/SemaTemplate/value-dependent-bitfield-cond.cpp`
Purpose: confirms a value-dependent bit-field can still be used in a boolean condition without premature diagnostics. `A<b>::c` is the key symbol. Study note: this is a very small dependency-sensitive expression test.

## `sources/llvm-project/clang/test/SemaTemplate/value-dependent-null-pointer-constant.cpp`
Purpose: checks C++98 vs C++11 handling of value-dependent integers as null pointer constants in conditionals/comparisons. `X0<T, N>` exercises ternary and equality cases; later snippets cover `__builtin_choose_expr` and invalid `static_cast` through template substitution. Risks/study: standard-version differences are the main point.

## `sources/llvm-project/clang/test/SemaTemplate/virtual-member-functions.cpp`
Purpose: broad regression suite for template instantiation triggered by virtual functions, ctors/dtors, vtable emission, deleted/inaccessible destructors, and incomplete types across Itanium/MS ABIs. Symbols include `PR5557`, `Base`/`Derived`, `HasOutOfLineKey`, `PR7114`, and `avoid_using_vtable`/`vtable_uses_incomplete`. Risks/study: implicit key-function/vtable emission can instantiate unexpected code paths, especially destructors and incomplete member types.

## `sources/llvm-project/clang/test/SemaTemplate/warn-thread-safety-analysis.cpp`
Purpose: verifies thread-safety attributes propagate through instantiated member templates. `A::bar<T>` requires both mutexes and calls `foo`; `f()` checks warnings after unlocking one or both mutexes. Integration role is analysis+template interaction, not core Sema.

## `sources/llvm-project/clang/test/TableGen/DiagnosticBase.inc`
Purpose: local test fixture mimicking Clang’s diagnostic TableGen base definitions. It defines the core schema: severities, diagnostic classes/groups/categories, SFINAE responses, text substitutions, and the `Diagnostic`/`Error`/`Warning`/`Note` inheritance tree. Integration role is foundational for nearby TableGen backend tests; risks/study are in default fields such as `Deferrable`, `ShowInSystemHeader`, and SFINAE policy.

## `sources/llvm-project/clang/test/TableGen/DiagnosticDocs.inc`
Purpose: fixture supplying `GlobalDocumentation` content for generated diagnostic docs. The record mainly contains reStructuredText/HTML/CSS boilerplate and section headings consumed by `-gen-diag-docs`. Study note: it is documentation template data, not executable logic.

## `sources/llvm-project/clang/test/TableGen/HLSLAttribute-errors.td`
Purpose: negative TableGen test for HLSL attribute spelling validation. It defines `HLSLSV_FAKE` with `HLSLAnnotation<"SV_Fake">` and expects the backend to reject uppercase usage. Integration role is schema validation of attribute metadata from `clang/Basic/Attr.td`.

## `sources/llvm-project/clang/test/TableGen/attrs-parser-string-switches.td`
Purpose: backend test for generated parser string-switch helpers over attributes sharing spellings but differing in syntax or argument kinds. It defines many synthetic attrs (`TestUnEval*`, `TestIdent*`, `TestString*`, target-specific `test_targspec`, etc.) and checks emitted switch cases/macros. Risks/study: same spelling across GNU/CXX11/pragma/declspec forms, target-specific branching, and argument-position metadata.

## `sources/llvm-project/clang/test/TableGen/builtin-docs.td`
Purpose: tests `-gen-builtin-docs` output ordering, formatting, categories, target-feature rendering, and argument-name validation. It defines documentation categories, standalone and inline `Documentation` records, several synthetic builtins, and an error path for mismatched `ArgNames`. Integration role is documentation-generation regression for builtin metadata.

## `sources/llvm-project/clang/test/TableGen/deferred-diag.td`
Purpose: verifies `Deferrable`/`NonDeferrable` propagation into generated diagnostic defs. Using `DiagnosticBase.inc`, it defines default, explicit, and `let`-scoped variants and checks emitted `DIAG(...)` flags. Study note: useful for understanding how declarative flags map to backend booleans.

## `sources/llvm-project/clang/test/TableGen/emit-diag-docs.td`
Purpose: checks rich diagnostic-text rendering in generated docs, including `%diff`, `%ordinal`, `%plural`, `%q`, `%s`, `%select`, and nested `%sub`. Symbols are synthetic substitutions (`MyKinds`, `MySubNested`) and warnings under `MyGroup`. Integration role is backend formatting fidelity, not compiler diagnostics themselves.

## `sources/llvm-project/clang/test/TableGen/hlsl-intrinsics.td`
Purpose: extensive backend test for HLSL intrinsic header emission, covering alias and inline generators. It defines numbered synthetic `HLSLBuiltin` records exercising overload expansion, vectors/matrices, `VaryingElemType`, `VaryingShape`, 16-bit availability macros/guards, inline bodies, detail functions, docs, and sorting. Risks/study: availability rules for half/int16 types and shape/type sorting are the main backend semantics here.

## `sources/llvm-project/clang/test/TableGen/lit.local.cfg`
Purpose: marks `.td` as test suffixes for the TableGen test directory. It is a tiny lit config hook with no other logic. Integration role is enabling lit discovery for these schema/backend tests.

## `sources/llvm-project/clang/test/TableGen/redefined-group.td`
Purpose: negative test for duplicate diagnostic-group definition detection. It mixes named, unnamed, and implicitly created `DiagGroup<"...">` references and checks exact duplicate notes. Study note: this file documents how implicit `InGroup<DiagGroup<...>>` creation participates in conflict reporting.

## `sources/llvm-project/clang/test/TableGen/select-enum-errors.td`
Purpose: negative coverage for `%enum_select` parser rules in diagnostic text. It tests duplicate enum names, duplicate enumerators, and malformed modifiers under `ERROR1`..`ERROR4`. Integration role is backend parser hardening for enum-style substitutions.

## `sources/llvm-project/clang/test/TableGen/select-enum.td`
Purpose: positive test for `%enum_select` enum emission. The synthetic `Diag` and `Missing*` cases verify that enum namespaces/items are generated with the right numeric positions and that missing labels are tolerated. Study note: this is the happy-path counterpart to `select-enum-errors.td`.

## `sources/llvm-project/clang/test/TableGen/target-builtins-prototype-parser.td`
Purpose: validates TableGen parsing of target builtin prototype strings, including `_ExtVector`, `_Vector`, qualifiers, address spaces, references, varargs, and error diagnostics. Each anonymous `Builtin` yields a checked encoded prototype string; `ERROR_*` blocks assert parser failures. Risks/study: this is ABI-relevant because the parsed prototype drives builtin signature encoding.

## `sources/llvm-project/clang/test/TableGen/text-substitution.td`
Purpose: checks `%sub{...}` rewriting and nested substitution index remapping in diagnostic text. `sub_test_rewrite`, `yes_no`, and `says_yes` are fed through `-gen-clang-diags-defs` with FileCheck on the rewritten format string. Integration role is correctness of backend placeholder renumbering.

## `sources/llvm-project/clang/test/TableGen/wording-errors.td`
Purpose: style-lint test for diagnostic wording rules. It intentionally triggers backend errors for diagnostics starting with capitalized words or ending with punctuation, while showing accepted edge cases like question marks and language names. Study note: this enforces editorial policy at TableGen time.

## `sources/llvm-project/clang/test/Templight/templight-deduced-func.cpp`
Purpose: verifies Templight trace events for deduced function template calls. `foo(T)` and `gvar = foo(0)` are used to check `DeducedTemplateArgumentSubstitution` and `TemplateInstantiation` begin/end entries. Integration role is instrumentation trace stability.

## `sources/llvm-project/clang/test/Templight/templight-default-arg-inst.cpp`
Purpose: checks Templight events for default template argument instantiation/checking on a class template. `A<T, U=T>` and `A<int> a` should emit default-arg events plus instantiation and memoization records. Study note: this separates “checking” from “instantiation” in the trace.

## `sources/llvm-project/clang/test/Templight/templight-default-func-arg.cpp`
Purpose: validates Templight tracing for a default function argument on a function template call with explicit template args. `foo<int>()` should emit explicit substitution, deduced substitution, instantiation, default-function-argument instantiation, then another instantiation pass. Integration role is event sequencing fidelity.

## `sources/llvm-project/clang/test/Templight/templight-default-template-arg.cpp`
Purpose: Templight coverage for class templates with a default type parameter. `A<> a` checks `DefaultTemplateArgumentChecking`, `TemplateInstantiation`, and repeated `Memoization` events. Study note: similar to the previous class-template default-arg test but without a dependent second parameter.

## `sources/llvm-project/clang/test/Templight/templight-empty-entries-fix.cpp`
Purpose: regression suite against empty/poorly named Templight trace entries. It covers lambdas, unnamed template parameters, default template/function arguments, unnamed structs, and template-template parameters via functions `a`, `d`, `foo`, and helper `b`/`C`. Risks/study: the file is about event naming quality and point-of-instantiation locations in complex/anonymous cases.

## `sources/llvm-project/clang/test/Templight/templight-exception-spec-func.cpp`
Purpose: verifies Templight emits `ExceptionSpecInstantiation` for `noexcept(B)` on a function template. `f<false>()` should generate substitution, template instantiation, exception-spec instantiation, and a second instantiation sequence. Integration role is tracing of exception-spec-specific work.

## `sources/llvm-project/clang/test/Templight/templight-explicit-template-arg.cpp`
Purpose: basic Templight check for explicit function template arguments. `f<int>()` should trigger explicit and deduced substitution plus paired instantiation events. This is the minimal baseline case for template-call tracing.

## `sources/llvm-project/clang/test/Templight/templight-memoization.cpp`
Purpose: confirms a second use of the same class template specialization is reported as `Memoization` after an initial `TemplateInstantiation`. `foo<int> x` then `foo<int> y` are the whole signal. Study note: good minimal example of cache-hit tracing.

## `sources/llvm-project/clang/test/Templight/templight-nested-memoization.cpp`
Purpose: nested-instantiation trace for recursive template `fib<N>` with memoization on repeated subproblems. `fib<4> x` checks recursive `TemplateInstantiation` and later `Memoization` entries for `fib<3>`, `fib<2>`, `fib<1>`, and `fib<0>`. Integration role is stress-testing nested event ordering.

## `sources/llvm-project/clang/test/Templight/templight-nested-template-instantiation.cpp`
Purpose: similar to the previous file but focused on nested base-class instantiations rather than value recursion. `foo<N> : foo<N-1>` and `foo<2> x` verify begin/end nesting and memoization of the base specialization `foo<0>`. Study note: this is inheritance-driven template instantiation tracing.

## `sources/llvm-project/clang/test/Templight/templight-one-instantiation.cpp`
Purpose: one-shot baseline Templight test for a single class template instantiation. `foo<int> x` should emit exactly one begin/end `TemplateInstantiation` pair. Integration role is sanity-checking the trace backend.

## `sources/llvm-project/clang/test/Templight/templight-prior-template-arg.cpp`
Purpose: checks Templight events for template-template parameter substitution and partial-ordering work. `B<A> b` should emit `PriorTemplateArgumentSubstitution`, `PartialOrderingTTP`, normal instantiation, and memoization. Study note: this file specifically covers template-template argument handling rather than type/non-type arguments.

## `sources/llvm-project/clang/test/Tooling/Inputs/clang-diff-basic-src.cpp`
Purpose: source-side fixture for `clang-diff-basic.cpp`. It contains a namespace, literals, typedefs, arithmetic trees, a class/method, and standalone functions arranged so AST matching can compare against a modified destination file. Integration role is test data, not logic.

## `sources/llvm-project/clang/test/Tooling/Inputs/fixed-header.h`
Purpose: minimal fixed-compilation-database include fixture defining `SECRET_SYMBOL`. It is consumed by `fixed-database.cpp` to confirm include-path resolution. No internal risks; it is deliberately tiny.

## `sources/llvm-project/clang/test/Tooling/Inputs/pch-fail.h`
Purpose: empty header used by tooling PCH/stat-cache regression tests. Its emptiness is meaningful: it gives an unrelated include target after a PCH is loaded. Integration role is purely as a file-system/input fixture.

## `sources/llvm-project/clang/test/Tooling/Inputs/pch.cpp`
Purpose: empty source fixture used alongside tooling PCH tests. It is one of the translation units used to exercise stat-cache behavior after loading a PCH. No symbols or logic.

## `sources/llvm-project/clang/test/Tooling/Inputs/pch.h`
Purpose: empty header fixture from which a PCH can be built in tooling tests. Integration role is just to produce a harmless PCH artifact. No visible logic.

## `sources/llvm-project/clang/test/Tooling/argument-parsing-error-no-abort.cpp`
Purpose: verifies `clang-check` reports an unknown command-line option cleanly instead of aborting. The source body is irrelevant beyond being valid C++. Integration role is CLI error-path coverage.

## `sources/llvm-project/clang/test/Tooling/auto-detect-from-source-parent-of-cwd.cpp`
Purpose: tests compile database autodetection when the source is below the current directory and `PWD` uses a symlinked/alternate path. The invalid token ensures compilation reaches a real diagnostic, and FileCheck verifies the resolved file path. Risks/study: path canonicalization versus logical `PWD`.

## `sources/llvm-project/clang/test/Tooling/auto-detect-from-source-parent.cpp`
Purpose: verifies `clang-check` can find `compile_commands.json` from a source file’s parent hierarchy. The deliberate `invalid;` ensures the tool actually compiles with the discovered command. Integration role is compilation-database discovery coverage.

## `sources/llvm-project/clang/test/Tooling/auto-detect-from-source.cpp`
Purpose: tests command inference from the exact source file and then from a sibling file copied under another name. The macro `SECRET` becomes `XYZZY` only if the compile command is discovered or inferred correctly. Study note: this is about source-driven command lookup, not parsing.

## `sources/llvm-project/clang/test/Tooling/clang-check-analyze-save-temps.cpp`
Purpose: ensures `clang-check -analyze` strips/neutralizes output-generation options like `-save-temps` and redundant `-fsyntax-only` so analyzer execution still happens. The null dereference produces an expected analyzer warning. Risks/study: tooling must sanitize frontend-driver flags before analyzer invocation.

## `sources/llvm-project/clang/test/Tooling/clang-check-analyzer.cpp`
Purpose: confirms `clang-check -analyze` works with assorted driver flags like `-flto` and `-no-integrated-as`. The only semantic content is a null dereference in `a(int*)`. Integration role is analyzer-driver compatibility.

## `sources/llvm-project/clang/test/Tooling/clang-check-args.cpp`
Purpose: basic failure-path check that `clang-check` forwards compilation errors from source/args. `invalid;` is used to produce a stable parse error. No deeper dependencies.

## `sources/llvm-project/clang/test/Tooling/clang-check-ast-dump.cpp`
Purpose: end-to-end output test for `clang-check` AST dump, filtered dump, AST print, AST list, attribute dump, and traversal after a previously problematic node. `test_namespace::TheClass` and the template-template parameter class `Z` are the main fixtures. Risks/study: output formatting stability and filter behavior.

## `sources/llvm-project/clang/test/Tooling/clang-check-autodetect-dir.cpp`
Purpose: verifies `-p` can point at an unrelated subdirectory and still allow compile database autodetection relative to it. The invalid source forces a compile error once the command is found. Integration role is path-resolution coverage.

## `sources/llvm-project/clang/test/Tooling/clang-check-builtin-headers.cpp`
Purpose: checks that tooling can still find Clang builtin headers even if `argv[0]` in the compile database points to a nonexistent compiler path. The `#include <stddef.h>` must succeed before the final forced parse error. Risks/study: toolchain/resource-dir discovery independent of the original compiler binary.

## `sources/llvm-project/clang/test/Tooling/clang-check-chdir.cpp`
Purpose: ensures paths in a compilation database are resolved relative to the database’s declared `directory`. The include of `"clang-check-test.h"` must succeed only if `clang-check` changes to that directory semantics before compilation. Integration role is compile-command working-directory fidelity.

## `sources/llvm-project/clang/test/Tooling/clang-check-extra-arg.cpp`
Purpose: validates `-extra-arg` and `-extra-arg-before` forwarding while ensuring stripped job-control flags do not trigger “argument unused” noise. It also regression-tests `-gsplit-dwarf`. Study note: tool argument surgery must preserve warnings but suppress spurious driver diagnostics.

## `sources/llvm-project/clang/test/Tooling/clang-check-fixit.cpp`
Purpose: verifies `clang-check -fixit` applies a parser-generated fix-it both with direct command-line compilation and via compilation databases, using absolute and relative paths. The missing semicolon on `typedef int T` is the intentional fix target. Integration role is rewrite plumbing and path handling.

## `sources/llvm-project/clang/test/Tooling/clang-check-mac-libcxx-abspath.cpp`
Purpose: macOS-specific regression that libTooling can locate libc++ next to the compiler when the compile command uses an absolute compiler path. The mock `<mock_vector>` include is the probe. Risks/study: compiler-install-dir emulation for Darwin header lookup.

## `sources/llvm-project/clang/test/Tooling/clang-check-mac-libcxx-fixed-compilation-db.cpp`
Purpose: same mock-libc++ regression, but via fixed compilation database / explicit tool invocation rather than JSON compile commands. `-ccc-install-dir` is passed to stabilize executable discovery on some BSDs. Integration role is header-search behavior under tooling entrypoints.

## `sources/llvm-project/clang/test/Tooling/clang-check-mac-libcxx-relpath.cpp`
Purpose: same libc++ adjacency test as above, but with a relative compiler path in the compilation database. The source is only `#include <mock_vector>` and `vector v;`. Study note: it isolates path resolution from absolute path handling.

## `sources/llvm-project/clang/test/Tooling/clang-check-pwd.cpp`
Purpose: regression for logical `PWD` preservation with symlinks during diagnostics. The compile database is real-path based, but FileCheck expects the error path to use the symlinked `.foobar` path. Risks/study: user-facing path rendering versus canonical filesystem paths.

## `sources/llvm-project/clang/test/Tooling/clang-check-rel-path.cpp`
Purpose: confirms `clang-check` can use a compilation database whose `file` entry is relative to its `directory`. The source intentionally fails parsing to prove the command was found. Integration role is relative-path DB handling.

## `sources/llvm-project/clang/test/Tooling/clang-check-set-analyzer-output-path.cpp`
Purpose: tests that `-analyzer-output-path` overrides compile-command `-o` flags and produces a plist at the requested path. The source uses a guaranteed division-by-zero warning to generate analyzer output. Risks/study: tooling must strip or ignore existing output flags from the database.

## `sources/llvm-project/clang/test/Tooling/clang-check-strip-o.cpp`
Purpose: verifies `clang-check` strips `-o foo`/`-ofoo` and similar job options from a compile command before invoking Clang. The `-extra-arg=-v` output is checked to ensure those flags are absent. Integration role is driver-argument sanitation.

## `sources/llvm-project/clang/test/Tooling/clang-check-syntax-tree-dump.cpp`
Purpose: checks `clang-check -syntax-tree-dump` output on a trivial declaration. `int abc;` is enough to anchor the expected syntax tree nodes. Study note: this is separate from AST dump/print and targets the newer syntax-tree facility.

## `sources/llvm-project/clang/test/Tooling/clang-check.cpp`
Purpose: baseline compile-database execution test for `clang-check`. The database points at the copied source and the forced `invalid;` diagnostic proves the tool compiled the file. No deeper semantics.

## `sources/llvm-project/clang/test/Tooling/clang-diff-ast.cpp`
Purpose: output-format regression for `clang-diff -ast-dump`. The file contains a wide range of AST constructs: namespace/function/auto/literals/calls/inheritance/ctors/macros and a self-include guarded by `GUARD`. Integration role is textual AST-dump stability and exclusion of nodes from included files.

## `sources/llvm-project/clang/test/Tooling/clang-diff-basic.cpp`
Purpose: match/update/move/delete regression for `clang-diff` against `Inputs/clang-diff-basic-src.cpp`. The destination file intentionally renames namespaces/functions/vars and edits literals/control flow so FileCheck can assert mapping behavior. Risks/study: canonical type matching, node moves, and update detection.

## `sources/llvm-project/clang/test/Tooling/clang-diff-bottomup.cpp`
Purpose: tests bottom-up AST matching with optimal matching disabled (`-s=0`). The `DEST` branch comments compute Jaccard similarity to explain why `f1` matches as a unit but `f2` does not. Integration role is algorithmic regression for heuristic subtree matching.

## `sources/llvm-project/clang/test/Tooling/clang-diff-json.cpp`
Purpose: verifies JSON AST dump output, including node kinds, offsets, child arrays, and string escaping. `class A`, `char nl`, and `char s[]` cover fields, character literals, and escaped bytes. Study note: this is formatter/serialization stability, not matching.

## `sources/llvm-project/clang/test/Tooling/clang-diff-opt.cpp`
Purpose: checks `clang-diff`’s optimal tree-edit matching on small enough subtrees and fallback behavior once subtree size exceeds `-s=10`. `f1`, `f2`, and `f3` progressively cross the size threshold. Risks/study: good reference for where optimal matching is intentionally skipped.

## `sources/llvm-project/clang/test/Tooling/clang-diff-topdown.cpp`
Purpose: validates the top-down identical-subtree matching phase only (`-stop-diff-after=topdown`). It also checks qualified lookup/membership matching in namespaces and classes. Integration role is isolating the first stage of the diff algorithm and its greedy behavior.

## `sources/llvm-project/clang/test/Tooling/clang-extdef-mapping-no-args.cpp`
Purpose: CLI error-path check that `clang-extdef-mapping` reports missing positional arguments. The source is irrelevant. Integration role is tool frontend robustness.

## `sources/llvm-project/clang/test/Tooling/clang-extdef-mapping.cpp`
Purpose: verifies `clang-extdef-mapping` emits an external definition USR/location mapping for an `extern "C"` function. `foo()` is the only symbol. Study note: this is index/USR output coverage.

## `sources/llvm-project/clang/test/Tooling/clang-linker-wrapper-spirv.cpp`
Purpose: checks OpenMP SPIR-V device-image packaging by compiling a trivial program and inspecting offloading metadata with `llvm-objdump --offloading`. The source itself is just `main`. Integration role is linker-wrapper packaging, which is ABI/toolchain relevant.

## `sources/llvm-project/clang/test/Tooling/fixed-database.cpp`
Purpose: tests fixed compilation database (`compile_flags.txt`) handling, especially relative `-I`, macro definitions, and fallback failure when flags are removed. `klazz F{}` and inclusion of `fixed-header.h` are the probes. Risks/study: fixed-db flags are relative to the flags file directory, not the source directory.

## `sources/llvm-project/clang/test/Tooling/lit.local.cfg`
Purpose: lit config gate for Tooling tests. It disables the suite if the static analyzer is unavailable and conditionally exposes SPIR-V tools as features/substitutions. Integration role is environment-driven test availability.

## `sources/llvm-project/clang/test/Tooling/ms-asm-clang-extdef-mapping.c`
Purpose: verifies `clang-extdef-mapping` works on MS-style inline assembly when given a compatible x86 Darwin target and `-fasm-blocks`. `Break()` is the only symbol. Integration role is tool compatibility with MS asm parsing.

## `sources/llvm-project/clang/test/Tooling/ms-asm-no-target.cpp`
Purpose: regression that `clang-check` initializes the right target so MS-style inline asm is accepted when targeting x86_64 Apple Darwin. The source only defines `Break()` with `__asm { int 3 }`. Study note: this is target-initialization plumbing, not codegen.

## `sources/llvm-project/clang/test/Tooling/multi-jobs.cpp`
Purpose: ensures repeated multi-job flags like `-no-integrated-as` are stripped consistently, not just overwritten by accident. The source forces a parse error after tool invocation. Integration role is robust compile-command sanitization.

## `sources/llvm-project/clang/test/Tooling/pch.cpp`
Purpose: tooling regression for stat-cache lifetime when loading a PCH and then processing another translation unit with an unrelated include. It builds a PCH from `Inputs/pch.h`, runs `clang-check -ast-dump`, and checks output is non-empty. Risks/study: file-manager/cache state across multiple TUs.

## `sources/llvm-project/clang/test/Tooling/serialize-diagnostics.cpp`
Purpose: verifies `clang-check` still surfaces warning diagnostics when `--serialize-diagnostics /dev/null` is used. The source is valid C++ and only the unknown warning option matters. Integration role is diagnostic serialization path coverage.

## `sources/llvm-project/clang/test/Unit/lit.cfg.py`
Purpose: main lit config for Clang unit tests. It sets up the `GoogleTest` format, execution roots, environment propagation (temp dirs and sanitizer vars), shared-library path injection per platform, and disables default Clang configs. Risks/study: `find_shlibpath_var()` references `sys.platform` without importing `sys` locally, so it depends on surrounding lit config state.

## `sources/llvm-project/clang/test/Unit/lit.site.cfg.py.in`
Purpose: generated site config template that fills LLVM/Clang build paths and then loads `test/Unit/lit.cfg.py`. It is pure configuration glue between CMake substitutions and lit runtime. Integration role is build-tree-specific test bootstrap.

## `sources/llvm-project/clang/test/VFS/Inputs/Bar.framework/Headers/A.h`
Purpose: placeholder framework header for VFS/framework tests. It contains only a comment and serves as named content for include/module-map scenarios. No logic.

## `sources/llvm-project/clang/test/VFS/Inputs/Bar.framework/Headers/B.h`
Purpose: second placeholder framework header used with VFS overlay tests. It is only an identifiable file target. No symbols.

## `sources/llvm-project/clang/test/VFS/Inputs/Bar.framework/Headers/C.h`
Purpose: third placeholder framework header for VFS overlay tests. Like `A.h`/`B.h`, it is just fixture content. No logic.

## `sources/llvm-project/clang/test/VFS/Inputs/Broken.framework/Headers/Error.h`
Purpose: intentionally invalid framework header that should never be included through module building. The `#error` line makes accidental inclusion obvious. Integration role is negative fixture for VFS/module tests.

## `sources/llvm-project/clang/test/VFS/Inputs/Broken.framework/VFSHeaders/A.h`
Purpose: overlay-provided replacement header for the broken framework. It gives a harmless header path where the real framework would be problematic. Study note: used to prove the VFS remap, not the physical framework headers, are consulted.

## `sources/llvm-project/clang/test/VFS/Inputs/Foo.framework/Headers/Foo.h`
Purpose: empty framework header fixture used by overlay tests. Its emptiness makes presence/lookup the only behavior under test. No symbols.

## `sources/llvm-project/clang/test/VFS/Inputs/Foo.h`
Purpose: empty non-framework header fixture referenced through overlays. Integration role is just file existence. No logic.

## `sources/llvm-project/clang/test/VFS/Inputs/Incomplete.h`
Purpose: umbrella/incomplete framework fixture explicitly not including its VFS or real companion headers. The comment documents the intended omission. Study note: useful for module umbrella completeness tests.

## `sources/llvm-project/clang/test/VFS/Inputs/IncompleteVFS.h`
Purpose: placeholder VFS-only header paired with `Incomplete.h`. It exists so overlay/module completeness can distinguish real vs virtual contents. No logic.

## `sources/llvm-project/clang/test/VFS/Inputs/MissingVFS/a.h`
Purpose: minimal header content used in missing-file or remap tests. The declaration is commented out, so the file contributes only identifiable text. Integration role is fixture-level.

## `sources/llvm-project/clang/test/VFS/Inputs/MissingVFS/vfsoverlay.yaml`
Purpose: simple overlay mapping `INPUT_DIR/a.h` to `OUT_DIR/a.h`. It tests a single file remap via `external-contents`. Study note: small reference shape for file overlays.

## `sources/llvm-project/clang/test/VFS/Inputs/Nonmodular/A.h`
Purpose: placeholder header for non-modular framework-overlay tests. It is included by the umbrella header through `<Nonmodular/A.h>`. No logic beyond file identity.

## `sources/llvm-project/clang/test/VFS/Inputs/Nonmodular/nonmodular-headers.yaml`
Purpose: overlay description that builds a virtual framework header/module layout for `Nonmodular.framework`. It maps `umbrella.h`, `A.h`, and a generated `module.modulemap`; integration role is enabling module import tests over VFS. Risks/study: `case-sensitive: false` and framework-style directory layout matter here.

## `sources/llvm-project/clang/test/VFS/Inputs/Nonmodular/test.c`
Purpose: source fixture for the non-modular framework module test. It only includes `"umbrella.h"` and expects no diagnostics. Integration role is to validate the overlay/module configuration, not parsing.

## `sources/llvm-project/clang/test/VFS/Inputs/Nonmodular/umbrella.h`
Purpose: umbrella header for the `Nonmodular` framework fixture. It guards itself and includes `<Nonmodular/A.h>`, making module/overlay include resolution the central behavior. Study note: this is the include chain root in the nonmodular test.

## `sources/llvm-project/clang/test/VFS/Inputs/actual_header.h`
Purpose: real header content used behind multiple VFS overlays. It defines `void bar(void);`, which downstream virtual includes call. Integration role is canonical underlying content for remapped virtual headers.

## `sources/llvm-project/clang/test/VFS/Inputs/actual_module.map`
Purpose: module map fixture defining modules `not_real` and `import_some_frame`. It is used through overlays to test module discovery on virtual files. Study note: the map intentionally references headers by the virtual names.

## `sources/llvm-project/clang/test/VFS/Inputs/actual_module2.map`
Purpose: alternate module map fixture defining `not_real` plus an explicit submodule `from_second_vfs`. It supports multi-overlay/modulemap stacking tests. Integration role is distinguishing contributions from the second overlay.

## `sources/llvm-project/clang/test/VFS/Inputs/bar-headers.yaml`
Purpose: overlay that synthesizes `Bar.framework` headers and a module map under `VDIR`. It maps three headers plus `Modules/module.modulemap`; integration role is framework/module VFS coverage. Risks/study: it uses JSON-like syntax with a trailing comma, relying on LLVM’s permissive parser.

## `sources/llvm-project/clang/test/VFS/Inputs/external-names.h`
Purpose: header fixture for `use-external-names` tests. It stores `__FILE__` into `*c` and intentionally creates a `const char **` from `char **` to force a diagnostic. Study note: this lets tests check both textual file names and diagnostic/debug-info path reporting.

## `sources/llvm-project/clang/test/VFS/Inputs/import_some_frame.h`
Purpose: virtual header that imports two framework public headers. It is used to validate framework include resolution through overlays/module maps. No other logic.

## `sources/llvm-project/clang/test/VFS/Inputs/include_real.h`
Purpose: virtual header that includes `"real.h"`. It is used to check that a virtual include can reach a real filesystem header. Integration role is mixed real/virtual include behavior.

## `sources/llvm-project/clang/test/VFS/Inputs/invalid-key.yaml`
Purpose: intentionally malformed overlay YAML with a bad key location/indentation and a tab character. It is consumed by parse-error tests. Study note: comments explicitly warn not to normalize whitespace.

## `sources/llvm-project/clang/test/VFS/Inputs/invalid-top-level-key.yaml`
Purpose: another intentionally malformed YAML file, this time with an invalid top-level key indentation. It exists solely to trigger parser failures. No valid overlay semantics.

## `sources/llvm-project/clang/test/VFS/Inputs/invalid-yaml.yaml`
Purpose: syntactically invalid JSON-like overlay (`]` instead of `}`/EOF). It is used to ensure VFS overlay parsing reports generic invalid-file errors. No semantics beyond failure.

## `sources/llvm-project/clang/test/VFS/Inputs/missing-key.yaml`
Purpose: structurally incomplete overlay missing the mandatory `type` key for a root entry. Parse-error tests use it to verify missing-key diagnostics. Integration role is schema validation.

## `sources/llvm-project/clang/test/VFS/Inputs/public_header.h`
Purpose: framework umbrella-like public header that imports another framework header and an includer-relative header, then declares `from_framework()`. It is the main header for `SomeFramework` module tests. Study note: mixed framework-style and relative includes are intentional.

## `sources/llvm-project/clang/test/VFS/Inputs/public_header2.h`
Purpose: placeholder secondary framework public header. It serves as an include target in `public_header.h` and `import_some_frame.h`. No logic.

## `sources/llvm-project/clang/test/VFS/Inputs/public_header3.h`
Purpose: placeholder includer-relative framework header. It exists to verify relative inclusion inside a framework header reached via VFS. No symbols.

## `sources/llvm-project/clang/test/VFS/Inputs/redirect-and-fallthrough.yaml`
Purpose: intentionally invalid overlay specifying both `redirecting-with` and legacy `fallthrough`. Parse-error tests use it to verify mutual-exclusion diagnostics. Study note: it documents migration from old to new redirect semantics.

## `sources/llvm-project/clang/test/VFS/Inputs/root-relative-overlay.yaml`
Purpose: overlay fixture for root-relative path resolution. It combines `overlay-relative`, `root-relative`, and a single file mapping to `actual_header.h`. Integration role is testing how relative `external-contents` paths are interpreted.

## `sources/llvm-project/clang/test/VFS/Inputs/some_frame_module.map`
Purpose: framework module map for `SomeFramework` with umbrella header `public_header.h` and `module * { export * }`. It supports module import tests through overlays. No executable logic.

## `sources/llvm-project/clang/test/VFS/Inputs/unknown-key.yaml`
Purpose: schema-negative overlay with an unsupported top-level key. It is used by parse-error tests to ensure unknown-key reporting. No valid semantics.

## `sources/llvm-project/clang/test/VFS/Inputs/unknown-redirect.yaml`
Purpose: schema-negative overlay with invalid `redirecting-with: none`. Parse-error tests expect “expected valid redirect kind”. Integration role is redirect-mode validation.

## `sources/llvm-project/clang/test/VFS/Inputs/unknown-value.yaml`
Purpose: schema-negative overlay using a non-boolean `case-sensitive` value (`"Maybe?"`). It checks value-type validation. No valid overlay behavior.

## `sources/llvm-project/clang/test/VFS/Inputs/use-external-names.yaml`
Purpose: parameterized overlay for toggling `use-external-names`. It maps a virtual header path to `external-names.h`, allowing tests to compare virtual versus underlying path reporting in preprocessing, diagnostics, debug info, and dependency files. Study note: the flag is the main variable, not the mapping itself.

## `sources/llvm-project/clang/test/VFS/Inputs/vfsoverlay-directory-relative.yaml`
Purpose: directory-remap overlay using `overlay-relative: true`, so `external-contents` is interpreted relative to the overlay file location. It also enables fallthrough. Integration role is relative directory remap semantics.

## `sources/llvm-project/clang/test/VFS/Inputs/vfsoverlay-directory.yaml`
Purpose: basic directory-remap overlay with fallthrough enabled. It maps `OUT_DIR` to `INPUT_DIR` for tests that stack or remove files to probe fallback behavior. Study note: this is the absolute-path counterpart to the previous file.

## `sources/llvm-project/clang/test/VFS/Inputs/vfsoverlay-root-relative.yaml`
Purpose: overlay fixture mapping a virtual file `virtual/virtual_header.h` to relative `actual_header.h` with `overlay-relative: true`. It is consumed by the root-relative VFS test. Integration role is file-level relative mapping.

## `sources/llvm-project/clang/test/VFS/Inputs/vfsoverlay.yaml`
Purpose: main composite VFS overlay fixture for many include/framework/module tests. It maps virtual headers, a module map, a framework tree, `Foo.framework` shorthand path, and an incomplete framework module layout. Risks/study: mixed nested directories, file-path entries containing slashes, and use as a base overlay in many tests.

## `sources/llvm-project/clang/test/VFS/Inputs/vfsoverlay2.yaml`
Purpose: secondary overlay that contributes only an alternate `module.modulemap`. It is used to test stacked overlays and module-map replacement/extension behavior. No additional logic.

## `sources/llvm-project/clang/test/VFS/Inputs/vfsroot.yaml`
Purpose: full virtual filesystem root fixture that remaps source files, direct/indirect include roots, a broken framework replacement, and a module cache path. It disables fallthrough and external names, so only declared virtual paths should exist. Risks/study: this is the highest-level VFS test fixture; it defines the root filesystem semantics for `vfsroot-*` tests.

## `sources/llvm-project/clang/test/VFS/broken-vfs-module-dep.c`
Purpose: negative test that module dependency scanning reports an error when given an invalid VFS overlay. The source is otherwise irrelevant. Integration role is module-dependency-dir + overlay parse failure behavior.

## `sources/llvm-project/clang/test/VFS/directory.c`
Purpose: exercises directory remapping and multi-overlay fallback with nested includes. The generated test directories `Underlying`, `Middle`, and `Overlay` plus includes of `B.h`/`C.h` let FileCheck prove which layer supplied each header. Risks/study: good reference for fallthrough order across stacked overlays.

## `sources/llvm-project/clang/test/VFS/external-names-multi-overlay.c`
Purpose: verifies that when multiple overlays are active, file names reported by preprocessing still use the external underlying path when appropriate. The split-file fixture creates directories `A` and `B`, with a directory-remap overlay from `A` to `B`. Integration role is multi-overlay path-reporting correctness.

## `sources/llvm-project/clang/test/VFS/external-names.c`
Purpose: end-to-end check of `use-external-names` effects on `__FILE__`, diagnostics, debug info, and dependency files. It includes `external-names.h` once or twice, and paired RUN lines compare true/false overlay settings. Risks/study: this file is the main behavioral spec for user-visible path naming under VFS.

## `sources/llvm-project/clang/test/VFS/fallback.c`
Purpose: tests `redirecting-with: fallback` directory remaps where one tree is preferred but missing files fall back to another. The split-file layout creates `UseFirst` and `Base` variants of `B.h`/`C.h`, and FileCheck confirms which source each include resolves from. Study note: unlike fallthrough, the virtual directory always names the preferred tree.

## `sources/llvm-project/clang/test/VFS/implicit-include.c`
Purpose: verifies `-include not_real.h` works when the included header is provided only through a VFS overlay. `foo()` then calls `bar()` from the remapped header. Integration role is implicit include path resolution under overlays.

## `sources/llvm-project/clang/test/VFS/include-mixed-real-and-virtual.c`
Purpose: ensures a translation unit can include both a virtual overlay header (`not_real.h`) and a real filesystem header (`real.h`) in one compile. `foo()` calls both `bar()` and `baz()`. Integration role is mixed-source header lookup correctness.

## `sources/llvm-project/clang/test/VFS/include-real-from-virtual.c`
Purpose: checks that a virtual header (`include_real.h`) can itself include a real filesystem header. `foo()` calls `baz()` declared in the real header. Study note: this is the virtual-to-real include direction.

## `sources/llvm-project/clang/test/VFS/include-virtual-from-real.c`
Purpose: reciprocal test showing a real filesystem header can include a virtual header provided by overlay. The temporary `include_not_real.h` includes `"not_real.h"`, and `foo()` calls `bar()`. Integration role is real-to-virtual include direction.

## `sources/llvm-project/clang/test/VFS/include.c`
Purpose: simplest VFS include success test. It overlays `not_real.h`, includes it, and calls `bar()`. Study note: baseline before the mixed/indirect include variants.

## `sources/llvm-project/clang/test/VFS/parse-errors.c`
Purpose: aggregates negative tests for overlay parsing/schema validation using the malformed/invalid input files. Each RUN line targets a specific failure mode: syntax error, missing key, unknown key/value, invalid redirect kind, mutually exclusive keys, and malformed indentation. Integration role is error-message coverage for the VFS parser.

## `sources/llvm-project/clang/test/VFS/relative-path-errors.c`
Purpose: checks that diagnostics still reference the user-facing relative source path when compiling from a temporary directory, with and without an overlay mapping the source file. The bogus token `foobarbaz` forces the error. Study note: this is about diagnostic path preservation, not overlay semantics.

## `sources/llvm-project/clang/test/VFS/relative-path.c`
Purpose: positive regression for relative-path overlays and root-relative overlays. It first uses the general `vfsoverlay.yaml`, then two variants of `root-relative-overlay.yaml`, always including `not_real.h` and calling `bar()`. Integration role is path resolution for relative overlay files and relative `external-contents`.

## `sources/llvm-project/clang/test/VFS/test_nonmodular.c`
Purpose: verifies that a framework module assembled through VFS can include its umbrella header without `-Wnon-modular-include-in-framework-module` diagnostics. The real work is in the generated module map and overlay; the source is just the driver entrypoint. Study note: this is a module+VFS integration test.

## `sources/llvm-project/clang/test/VFS/vfsoverlay-relative-root.c`
Purpose: minimal positive test for `vfsoverlay-root-relative.yaml`. It includes `virtual_header.h`, which only exists through the overlay. Integration role is confirming root-relative virtual lookup.

## `sources/llvm-project/clang/test/VFS/vfsroot-include.c`
Purpose: checks that when compiling from a VFS root, the main source file itself and included headers are resolved through the VFS, and undeclared real files remain inaccessible because fallthrough is disabled. `#include "not_real.h"` should succeed, while `"actual_header.h"` should fail. Risks/study: good example of VFS as the whole filesystem view, not just an include overlay.

## `sources/llvm-project/clang/test/VFS/vfsroot-with-overlay.c`
Purpose: combines a VFS root with a second overlay loaded from inside that VFS root. Including `not_real.h` and calling `bar()` proves nested overlay discovery works. Integration role is stacked virtual filesystems where the overlay file itself is virtual.
