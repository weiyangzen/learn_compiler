## `sources/llvm-project/clang/test/AST/ast-dump-stmt.c`
Purpose: exercises C statement/expression AST dumping in textual mode, both directly and through PCH serialization. Important coverage includes `DeclStmt`, GNU `?:` via `BinaryConditionalOperator`/`OpaqueValueExpr`, unary overflow flags, `_Generic`, labels/gotos including `AddrLabelExpr` and `IndirectGotoStmt`, `switch`/`if`/loops/jumps, and GNU statement expressions. Dependencies/integration: `%clang_cc1 -std=gnu11 -ast-dump` / `-ast-dump-all`, `FileCheck`, and `sed` normalization of deserialization noise; risk is high brittleness to dump formatting, source locations, and known whitespace quirks called out by `FIXME`.

## `sources/llvm-project/clang/test/AST/ast-dump-stmt.cpp`
Purpose: covers C++ statement/expression dump behavior that does not exist in C, again with direct and serialized AST paths. Key symbols are using-decl references, `CXXTryStmt`/`CXXCatchStmt`, `CXXNewExpr`/`CXXDeleteExpr`, dependent allocation/member expressions, union init lists, C++17/20/23 statement features (`if`/`switch` initializers, `if constexpr`, `if consteval`), and range-for desugaring into implicit `__range1`/`__begin1`/`__end1`. Integration role: regression guard for AST pretty-dumping of semantic desugarings; risk is sensitivity to implicit node layout and standard-mode evolution.

## `sources/llvm-project/clang/test/AST/ast-dump-template-decls-json.cpp`
Purpose: validates JSON AST emission for a broad matrix of template declarations, specializations, defaults, packs, template-template params, nested member templates, deduction guides, and class/var template metadata. Important symbols are templates `a` through `i`, class templates `R/S/T/U/V/W`, member template `V<Ty>::f`, and the explicit deduction guide `W(int)->W<1>`; the file also checks implicit builtin typedef scaffolding that appears in the translation unit. Dependencies/integration: `%clang_cc1 -ast-dump=json` plus exhaustive `FileCheck` on generated offsets/structure; risk is extreme churn sensitivity because offsets, implicit decl ordering, and dumper schema changes all affect the expected JSON.

## `sources/llvm-project/clang/test/AST/ast-dump-template-decls.cpp`
Purpose: textual counterpart to the previous JSON test, checking how template declarations and specializations print in the classic AST dump. It covers function/class templates, partial and explicit specializations, default template arguments, member templates, alias-template specialization substitution (`PR55886`, `PR56099`, `subst_default_argument`), and var templates including partial specializations (`D146733`). Study note: this file is good for learning Clang’s textual naming for `TemplateArgument`, `SubstTemplateTypeParmType`, and var-template specialization nodes; risk is brittleness to dump wording and a few explicitly documented bugs/FIXMEs.

## `sources/llvm-project/clang/test/AST/ast-dump-template-json-win32-mangler-crash.cpp`
Purpose: a narrow crash regression for JSON dumping on Win32 mangling paths. Important symbols are partial specialization `A<int T::*>` and its `static constexpr` members; the only assertion is that JSON output must not contain `"mangledName"`. Integration role: protects the dumper from asking the Win32 mangler for unsupported names in this template pattern; risk is low breadth but high value as a targeted crash sentinel.

## `sources/llvm-project/clang/test/AST/ast-dump-template-name.cpp`
Purpose: verifies AST dump handling of template names in qualified, dependent, and substituted contexts for alias templates. Key symbols are alias `N`, `qualified::TestQualified`, `dependent::B::TestDependent`, and `subst::TestSubst`, which force `TemplateArgument template`, dependent `NestedNameSpecifier`, and substitution metadata to appear. Study note: useful for understanding how Clang preserves sugar around template names; risk is tied to subtle `TemplateName` dump formatting.

## `sources/llvm-project/clang/test/AST/ast-dump-templates-pattern.cpp`
Purpose: tests template “pattern” identity and redeclaration/instantiation linkage across class, function, variable, and nested class templates, including PCH roundtrips. Important symbols are namespaces `TestClassRedecl`, `TestFunctionRedecl`, `TestVariableRedecl`, and `TestNestedClassRedecl`, with checks on `prev`, `instantiated_from`, specialization reuse, and `ExplicitInstantiationDecl`. Risks/study notes: this is primarily about graph consistency rather than syntax; it also documents a known bogus self-reference for variable templates.

## `sources/llvm-project/clang/test/AST/ast-dump-templates.cpp`
Purpose: mixed AST-print, AST-dump, and JSON coverage for template instantiation rendering, unresolved lookups, deduction guides, auto NTTP printing, strict pack match, structural NTTP values, dependent member pointers, partial specializations with NTTPs, dependent alias specializations, and abbreviated function templates. Important symbols include `foo`/`bar`, `test2` unresolved `func`, deduction guide `A(T)->A<int>`, var template `C<Key>`, namespaces `test7`, `test8`, `TestMemberPointerPartialSpec`, `TestDependentMemberPointer`, `TestPartialSpecNTTP`, `GH153540`, `AliasDependentTemplateSpecializationType`, and `TestAbbreviatedTemplateDecls`. Integration role: broad end-to-end regression net for both textual and JSON dumpers; risk is large maintenance surface because it spans many orthogonal template subsystems and several known JSON/text asymmetries.

## `sources/llvm-project/clang/test/AST/ast-dump-temporaries-json.cpp`
Purpose: validates JSON AST structure for temporary lifetime and cleanup nodes. Key coverage is `ExprWithCleanups`, `MaterializeTemporaryExpr`, `CXXBindTemporaryExpr`, extending temporary lifetime through references, and full-expression temporaries from implicit conversions in `BindTemp` and `MaterializeTemp`. Study note: this file is especially useful for understanding the layering of casts and temporaries in Clang’s expression tree; risk is high sensitivity to cleanup-placement and constructor/destructor modeling.

## `sources/llvm-project/clang/test/AST/ast-dump-traits.cpp`
Purpose: regression tests for dumping type traits, array traits, expression traits, and unary expr-or-type traits in the textual AST. Important symbols are `TypeTraitExpr`, `ArrayTypeTraitExpr`, `ExpressionTraitExpr`, and `UnaryExprOrTypeTraitExpr` produced by `__is_enum`, `__is_same`, `__is_constructible`, `__array_rank`, `__is_lvalue_expr`, `sizeof`, `alignof`, and `__alignof`. Integration role: ensures trait nodes remain distinct and typed correctly across serialization; risk is modest and mostly formatting-related.

## `sources/llvm-project/clang/test/AST/ast-dump-type-callingconv.cpp`
Purpose: checks that AST dumps preserve AArch64-specific calling-convention/type attributes on function declarations. Important symbols are `foo1`, `foo2`, and `foo3` with `device_kernel`, `aarch64_vector_pcs`, and `aarch64_sve_pcs`. Dependencies/integration: target triple is `aarch64`, so the test is ABI-oriented; risk is limited to attribute spelling or function type-printing changes.

## `sources/llvm-project/clang/test/AST/ast-dump-types-errors-json.cpp`
Purpose: validates JSON dumping of types that contain semantic recovery state after an error. The central symbol is `TestContainsErrors = int[sizeof(undef())]`, which should produce `DependentSizedArrayType` with `containsErrors: true`, a `RecoveryExpr`, and an `UnresolvedLookupExpr` with empty `lookups`. Study note: this is a direct test of error-tolerant AST fidelity rather than successful compilation; risk is dependence on recovery-expression structure.

## `sources/llvm-project/clang/test/AST/ast-dump-types-errors.cpp`
Purpose: minimal textual counterpart to the previous JSON error-path test. It only checks that the type aliases through a bad `sizeof(undef())` produce a `DependentSizedArrayType ... contains-errors dependent` node. Integration role: lightweight guard that textual dumping still surfaces error-carrying type state.

## `sources/llvm-project/clang/test/AST/ast-dump-types-json.cpp`
Purpose: exercises JSON dumping for a representative spread of type nodes and sugar: elaborated/qualified record types, macro-qualified calling convention types, member function/data pointers, printed qualifiers in function prototypes, and `UsingShadowDecl` plumbing. Important symbols are `TestElaboratedType1/2`, `CDECL`, `TestMacroQualifiedType`, `TestMemberFunctionPointerType`, `TestMemberDataPointerType`, `TestQualTypePrinting`, and `TestNamespaceWithUsingShadowType`. Risks/study notes: good reference for JSON type nesting order; brittle to dumper schema changes and source offsets.

## `sources/llvm-project/clang/test/AST/ast-dump-udl-consteval.cpp`
Purpose: verifies AST dumping of user-defined literals backed by a `consteval` operator and their folding into `ConstantExpr`. Important symbols are `operator""_u32` and `udl`, which should show `BinaryOperator` over two `ConstantExpr` nodes each wrapping `UserDefinedLiteral`. Integration role: guards the boundary between literal parsing, immediate function semantics, and AST dump presentation.

## `sources/llvm-project/clang/test/AST/ast-dump-undeduced-expr.cpp`
Purpose: crash/regression test for malformed placeholder deduction in a class static data member. The key symbol is invalid `static constexpr auto Bar = ;`, and the only required AST property is that `VarDecl` survives and is marked `invalid` with type `const auto`. Study note: this is an error-recovery sentinel, not a semantic feature test.

## `sources/llvm-project/clang/test/AST/ast-dump-undeserialized.cpp`
Purpose: ensures chained-PCH AST dumping reports the translation unit as containing `<undeserialized declarations>`. There are no substantive source symbols; the file self-includes via `-chain-include` to force lazy deserialization state. Integration role: very narrow serialization-status regression guard.

## `sources/llvm-project/clang/test/AST/ast-dump-using-enum.cpp`
Purpose: checks C++20 `using enum` AST dumping, including introduced shadow declarations, both directly and through PCH. Important symbols are `Bob::Foo`, `UsingEnumDecl` for `using enum Bob::Foo;`, and implicit `UsingShadowDecl` nodes for `Foo_a` and `Foo_b`. Risk is small but this test is important because `using enum` introduces a distinct declaration kind plus synthesized shadows.

## `sources/llvm-project/clang/test/AST/ast-dump-using-template.cpp`
Purpose: validates how `using`-introduced template names appear inside `TemplateSpecializationType`, template arguments, and deduced template specializations. Key symbols are `ns::S`, `ns::S2`, alias `A`, alias `B = X<S>`, and decltype aliases `C`/`D`; the checks specifically look for `UsingShadowDecl` behind qualified template names. Study note: this is about preserving template-name sugar rather than specialization semantics.

## `sources/llvm-project/clang/test/AST/ast-dump-using.cpp`
Purpose: tests ordinary `using` declarations and their reuse in types and variable template references. Important symbols are `using a::S`, reused `UsingType` nodes in typedefs `f`/`e`, `using a::x`, and the `DeclRefExpr` to `x<int>` through a `UsingShadow`. Integration role: regression coverage for sharing and referencing `UsingType`/`UsingShadowDecl` objects in the AST.

## `sources/llvm-project/clang/test/AST/ast-dump-wasm-attr-export.c`
Purpose: ensures WebAssembly export attributes survive redeclaration and are visible in AST dumps, with serialization coverage. Important symbols are `red`, `orange`, and `yellow`, each carrying `WebAssemblyExportNameAttr` plus implicit `UsedAttr`; later redeclarations must show inherited forms. This is ABI/binary-tooling relevant because export names affect emitted symbol linkage for Wasm.

## `sources/llvm-project/clang/test/AST/ast-dump-wasm-attr-import.c`
Purpose: same shape as the export test, but for Wasm imports. Important symbols are `red`, `orange`, `yellow`, attributes `WebAssemblyImportNameAttr` and `WebAssemblyImportModuleAttr`, and the call site `calls()` that marks the decls used; redeclarations must inherit import metadata. Integration role: protects import ABI annotation propagation across redecls and serialization.

## `sources/llvm-project/clang/test/AST/ast-dump-wchar.cpp`
Purpose: checks AST dump spelling of UTF and wide string literals, especially escape normalization and code point casing. Important symbols are arrays `c8`, `c16`, `c32`, and `wc`, covering `u8`, `u`, `U`, and `L` string forms plus octal, hex, Unicode, and null escapes. Risk is formatting-sensitive because the dump canonicalizes escape rendering.

## `sources/llvm-project/clang/test/AST/ast-nttp-template-tree-compares.cpp`
Purpose: semantic diagnostics test for class-type non-type template parameters and tree comparison of template arguments. Important symbols are `metre`, `second`, `divided_units`, and `quantity`; the expected-error/notes ensure `quantity<divided_units<...>{}>` is not convertible to `quantity<metre{}>`. Integration role: this is not an AST dump test but a front-end comparison/diagnostic regression for structural NTTP identity.

## `sources/llvm-project/clang/test/AST/ast-print-attr-knr.c`
Purpose: verifies AST pretty-printing of attributes on K&R-style C function definitions under `-std=c89 -fms-extensions`. Important symbols are `knr` and `knr2`, testing both parameter and function attributes and their printed placement. Study note: this is a printer-layout regression for legacy syntax that Clang still accepts.

## `sources/llvm-project/clang/test/AST/ast-print-attr.c`
Purpose: broad AST-print regression for attribute spelling/preservation in Objective-C++ mode. Important symbols include type aliases `A/B/C`, asm labels on `fun_asm`/`var_asm`, enum attribute `ns_error_domain`, ownership attributes on `fun_returns`/`fun_holds`, and a local `unused` variable. Risks/study notes: the file records known printer bugs for `cdecl` spelling/parentheses, so it doubles as executable documentation of current imperfections.

## `sources/llvm-project/clang/test/AST/ast-print-bool.c`
Purpose: checks that AST printing preserves the correct source-level spelling of `bool` versus `_Bool` across C/C++ modes and after diagnostics. Important configuration is the macro-controlled `DEF_BOOL_CBOOL` / `DEF_BOOL_INT` modes and optional `DIAG` warning path; symbols are just globals `i` and `j` plus `fn()`. Integration role: guards printing-policy state so a diagnostic does not permanently change `_Bool` rendering.

## `sources/llvm-project/clang/test/AST/ast-print-builtin-counted-by-ref.c`
Purpose: verifies AST-print support for the Linux-oriented `__builtin_counted_by_ref` builtin and `counted_by` flexible-array attribute. Important symbols are `fam_struct`, `array[] __attribute__((counted_by(count)))`, and `test1`, whose `_Generic` expression should print with the builtin intact. This is ABI/layout adjacent because `counted_by` annotates flexible array metadata.

## `sources/llvm-project/clang/test/AST/ast-print-cconv-preserve.cpp`
Purpose: ensures AST-print preserves `preserve_none`, `preserve_all`, and `preserve_most` calling-convention attributes on function pointer declarations. Important symbols are pointer vars `none`, `all`, and `most`, and the expected output checks attribute placement/parenthesization. Risk is purely printer formatting but it matters for ABI-visible types.

## `sources/llvm-project/clang/test/AST/ast-print-char-literal.cpp`
Purpose: tests AST-print spelling of character literals across UTF/wide prefixes and hex escapes, including template non-type arguments. Important symbols are `c` through `j`, template `h`, and call `h<u8'2'>()`. Study note: useful for confirming lowercase escape canonicalization (`'\xff'`) and preservation of `u8` prefix in NTTP printing.

## `sources/llvm-project/clang/test/AST/ast-print-cxx2c-delete-with-message.cpp`
Purpose: validates pretty-printing of C++26-style deleted functions with messages. Important symbols are `S::a`, templated `S::b`, and free function `c`, each printed as `= delete("...")`. Integration role: printer regression for a new core language feature, including PCH roundtrip.

## `sources/llvm-project/clang/test/AST/ast-print-defer-ts.c`
Purpose: checks AST-print support for C23 `_Defer` syntax when `-fdefer-ts` is enabled. Important coverage includes single-statement, nested, braced, declaration-containing, and `if`-statement defer bodies in `f()`. Risk is syntax-printer churn as this is a TS/experimental feature.

## `sources/llvm-project/clang/test/AST/ast-print-enum-decl.c`
Purpose: extensive printer regression for enum declarations with attributes in different positions, declaration groups, and fixed underlying types. Important symbols are repeatedly redeclared `enum T`, grouped enum declarators, `DeclGroupAtFileScope`, `DeclGroupInMemberList`, and `fixedEnum : int`; diagnostics around `deprecated` are part of the test contract. Study note: this file documents a known limitation where some attributes are ignored unless placed on the first declaration or definition.

## `sources/llvm-project/clang/test/AST/ast-print-explicit-instantiation.cpp`
Purpose: verifies AST-print of explicit instantiation declarations/definitions for class, function, variable, nested, member, and defaulted template cases. Important symbols span `ns::S`, `ns::foo`, `ns::var`, `X<T>::Inner`, `Outer<T>` members/templates/statics, `A<T>::B<U>::g<V>`, namespace `GH197797`, and defaulted templates `Defaulted`/`defaulted_var`. Integration role: good reference for how Clang prints explicit instantiation syntax in many contexts; risk is medium because many name-qualification rules are covered.

## `sources/llvm-project/clang/test/AST/ast-print-fp-pragmas.c`
Purpose: checks that AST-print preserves floating-point environment pragmas in the right lexical positions. Important symbols are `func_1` through `func_4`, covering `#pragma STDC FENV_ACCESS`, `#pragma STDC FENV_ROUND`, and `#pragma clang fp exceptions(maytrap)` across nested scopes. Integration role: printer regression for pragma-carrying statement metadata that affects codegen semantics.

## `sources/llvm-project/clang/test/AST/ast-print-int128.cpp`
Purpose: tests printing of `__int128_t` / `__uint128_t` as NTTP types inside overload resolution context. Important symbols are two overloads of `f` and alias `T = decltype(f<0>())`; the expected output is that `f<0>` prints without target-dependent confusion. This is ABI/type-system relevant because 128-bit integer spelling differs across targets.

## `sources/llvm-project/clang/test/AST/ast-print-labeled-break-continue.c`
Purpose: verifies printer support for C2y labeled `break` and `continue`. Important symbols are labels `a` and `c` inside nested `while`/`for` loops in `TestLabeledBreakContinue()`, and the check is mostly about indentation and label placement. Integration role: regression coverage for very new control-flow syntax.

## `sources/llvm-project/clang/test/AST/ast-print-method-decl.cpp`
Purpose: exercises AST-printing of constructors, delegating constructors, templated constructors, abbreviated constructors, member initializers, deleted/defaulted methods, alias attributes, and suppression of implicit initializers. Important symbols are `DelegatingCtor1/2/3`, `CurlyCtorInit`, `DefMethodsWithoutBody`, and `ImplicitCtorInit2`; several `FIXME`s mark current printer over-eagerness around implicit specializations, casts, and `this`. Study note: this file is mainly about printer quality around method declarations rather than semantic correctness.

## `sources/llvm-project/clang/test/AST/ast-print-no-sanitize.cpp`
Purpose: verifies normalization of `no_sanitize_memory` spellings in AST print. Important symbols are `should_not_crash_1` and `should_not_crash_2`, expected to print as GNU/C++11 attribute spellings of `no_sanitize("memory")`. Integration role: tiny printer regression preventing crashes and ensuring consistent attribute canonicalization.

## `sources/llvm-project/clang/test/AST/ast-print-openacc-atomic-construct.cpp`
Purpose: checks AST-print output for OpenACC atomic constructs and optional `if` clauses. Important symbols are `foo` and `foo2`, covering `read`, `write`, `update`, default atomic, `capture`, and braced capture forms. Risk/study note: printer spacing appears slightly inconsistent in some expected lines (`pragma` vs `#pragma`), so this doubles as documentation of current output quirks.

## `sources/llvm-project/clang/test/AST/ast-print-openacc-cache-construct.cpp`
Purpose: validates printing of OpenACC `cache` directives, including `readonly:` modifiers and array-section syntax. Important symbols are loop-local `Array` and the two `#pragma acc cache(...)` forms inside `foo()`. Integration role: narrow printer regression for OpenACC directive syntax normalization.
