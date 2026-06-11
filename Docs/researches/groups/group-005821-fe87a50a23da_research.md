## `sources/llvm-project/clang/test/ExtractAPI/class_template_spec.cpp`
Lit regression for `-extract-api` on a primary class template plus full specialization. It verifies two SGF symbols with stable C++ USRs (`c:@ST>1#T@Foo`, `c:@S@Foo>#I`), template/generic fragments, and no relationship edges; dependency chain is `split-file` + `%clang_cc1` + `sed` generator normalization + `diff`. Risk/study note: line/column offsets, `formatVersion`, and exact `precise` encodings make the test brittle but valuable for specialization serialization.

## `sources/llvm-project/clang/test/ExtractAPI/concept.cpp`
Checks C++20 concept extraction, gated by `-std=c++20`, for `template<typename T> concept Foo = true;`. Important assertions are concept kind `c++.concept`, precise ID `c:@CT@Foo`, generic parameter emission in `swiftGenerics`, and declaration fragments that omit the initializer expression; integrated via normalized JSON diff. Risk: this only covers declaration-form serialization, not constrained uses or complex concept expressions.

## `sources/llvm-project/clang/test/ExtractAPI/constructor_destructor.cpp`
Validates that constructors and destructors are emitted as member symbols under a class, with private default access for class members. Important symbols are `c:@S@Foo`, `c:@S@Foo@F@Foo#`, and `c:@S@Foo@F@~Foo#`, plus `memberOf` relationships and method-kind display names `Constructor`/`Destructor`. Study note: Clang models both with `c++.method` identifiers and a synthetic `void` return in `functionSignature`, which is an API-format choice worth remembering.

## `sources/llvm-project/clang/test/ExtractAPI/conversions.cpp`
Regression for conversion operators inside a class, including `explicit operator double()`. It checks operator spelling in `declarationFragments`, return-type emission (`int`, `double`), private access by default, and `memberOf` edges from both conversion methods to `Foo`; dependencies are the standard lit split/normalize/diff flow. Risk: subheading/title choices (`operator int`, `double`) are presentation-sensitive and easy to regress.

## `sources/llvm-project/clang/test/ExtractAPI/emit-symbol-graph/multi_file.c`
Tests `-emit-symbol-graph` across two translation units and a shared header, producing one `.symbols.json` per source file under `--symbol-graph-dir`. `main.c.symbols.json` must include header-declared `testfunc`/`testfunc2` plus local `main`, while `test.c.symbols.json` includes only the header declarations; the module name comes from `--product-name=multifile_test`. Risk/study note: this is about file-partitioning behavior, not AST ownership of definitions, so line locations intentionally point back to `test.h`.

## `sources/llvm-project/clang/test/ExtractAPI/emit-symbol-graph/single_file.c`
Minimal `-emit-symbol-graph` smoke test for a single C source file. It verifies module metadata from `--product-name=basicfile`, one `main` function symbol, normalized generator text, and absence of warnings/errors. Study note: useful baseline for distinguishing per-file emission behavior from the more complex multifile case.

## `sources/llvm-project/clang/test/ExtractAPI/enum.c`
Comprehensive C enum extraction test covering named enums, fixed underlying type syntax, anonymous enums, enumerator doc comments, and `memberOf` relationships. Key expectations are `Vehicle` serialized as `unsigned int`, `Direction` as `unsigned char`, anonymous enumerators getting standalone path components, and trailing `///<` docs attaching to `Train`; the unavailable `enum` bodies themselves are reduced to declaration summaries in JSON. Risk: anonymous-enum USRs (`c:@Ea@...`) and comment ranges are implementation-specific and can shift with parser/doc handling changes.

## `sources/llvm-project/clang/test/ExtractAPI/field_template.cpp`
Checks extraction of a templated static data member inside a class. It expects `Foo` plus a private `Template Property` symbol `Bar` with precise ID `c:@S@Foo@Bar`, template parameter `T` recorded in `swiftGenerics`, and a `memberOf` edge to `Foo`. Study note: the property symbol is not a function template, so this distinguishes field-template handling from method/global template handling.

## `sources/llvm-project/clang/test/ExtractAPI/function_noexcepts.cpp`
Verifies that free-function `noexcept`, `noexcept(true)`, and `noexcept(false)` spellings are preserved in declaration fragments. Important symbols are `getFoo`, `getBar`, and `getFooBar`, each still typed as ordinary `c++.func` entries with unchanged precise IDs. Risk: the test checks rendering, not semantic lowering of exception specifications.

## `sources/llvm-project/clang/test/ExtractAPI/global_func_template.cpp`
Covers global function templates with both `void` and dependent return types. It checks function template display names, precise IDs (`c:@FT@...`), parameter fragment serialization, and `swiftGenerics` emission for `Foo` and `Fizz`; run path is normalized JSON diff. Study note: dependent types appear as `c:t0.0`, which is the key ABI-ish encoding to recognize in template symbol graphs.

## `sources/llvm-project/clang/test/ExtractAPI/global_func_template_spec.cpp`
Regression for a full specialization of a global function template. It expects the primary template as a `Function Template` plus `template<> void Foo<int>(int)` as `Function Template Specialization` with precise ID `c:@F@Foo<#I>#I#`; no explicit relationship edge is asserted between them. Risk: specialization naming/path reuse means UI-level disambiguation depends heavily on precise IDs.

## `sources/llvm-project/clang/test/ExtractAPI/global_record.c`
Tests top-level C symbol extraction with a global variable, documented function, and an unavailable variable that must be omitted. Important checks are `num`, `add`, preservation of doc-comment lines and parameter declarations, module naming from `--product-name=GlobalRecord`, and absence of `unavailable` in output. Study note: this is both an API-surface filter test and a documentation serialization test.

## `sources/llvm-project/clang/test/ExtractAPI/global_record_multifile.c`
Same semantic coverage as `global_record.c`, but sourced from three headers passed together to `%clang -extract-api`. It ensures symbols from known inputs are merged into one graph, with `num` from `input1.h`, `add` and its docs from `input2.h`, and the unavailable declaration in `input3.h` still suppressed. Risk: file ordering and source-location expectations are part of the contract here.

## `sources/llvm-project/clang/test/ExtractAPI/global_var_template.cpp`
Checks emission of a global variable template declared with an initializer, while expecting the SGF declaration summary to drop the initializer text. Key assertions are kind `Global Variable Template`, precise ID `c:@Foo`, dependent type `c:t0.0`, and one generic parameter in `swiftGenerics`. Study note: useful for understanding that symbol graphs serialize API shape, not template initializer expressions.

## `sources/llvm-project/clang/test/ExtractAPI/global_var_template_partial_spec.cpp`
Regression for variable template partial specialization. It expects a primary template `Foo<X, Y>` plus partial specialization `Foo<int, Z>` with precise ID `c:@VP>1#T@Foo>#I#t0.0` and specialization-specific `swiftGenerics` containing only `Z`. Risk: this area is easy to break because dependent/non-dependent template arguments mix in both declaration text and USR formation.

## `sources/llvm-project/clang/test/ExtractAPI/global_var_template_spec.cpp`
Covers full specialization of a global variable template. It verifies the primary symbol and a second symbol of kind `Global Variable Template Specialization` for `Foo<int>` with precise ID `c:@Foo>#I`, again omitting initializer text from the rendered declaration. Study note: compare this with the partial-specialization test to see how Clang differentiates `c:@Foo>#I` vs `c:@VP...`.

## `sources/llvm-project/clang/test/ExtractAPI/ignored-symbols-multifile.c`
Tests `--extract-api-ignores` with multiple ignore-list files. The visible contract is simple: ignored macros and typedefs from all three lists must not appear in emitted output, while `NonIgnored` must survive; integration is `%clang_cc1 -extract-api ... -o - | FileCheck`. Risk: parsing of multiple comma-separated ignore files and whitespace handling is the behavior under test, not symbol graph structure.

## `sources/llvm-project/clang/test/ExtractAPI/ignored-symbols.c`
Single ignore-list variant of the previous test. It checks that named macros and typedef `Ignored` are filtered, trailing whitespace in the ignore file is tolerated, and `NonIgnored` remains visible. Study note: this is effectively configuration-file parsing coverage for ExtractAPI’s ignore mechanism.

## `sources/llvm-project/clang/test/ExtractAPI/known_files_only.c`
Ensures `-extract-api` emits only symbols from explicitly provided files, not from included headers. `input1.h` includes `input2.h`, but `FileCheck` asserts `input2.h` never appears in output, so macros, globals, functions, and structs from the included file are intentionally excluded. Risk: behavior is source-selection policy, not semantic reachability; changes here affect API boundary definition.

## `sources/llvm-project/clang/test/ExtractAPI/language.c`
Cross-language serialization test for C, Objective-C, and Objective-C++ headers containing equivalent single globals. It verifies that only `interfaceLanguage` and symbol-kind namespaces change (`c.var`, `objective-c.var`, `objective-c++.var`) while metadata/module/platform remain structurally consistent; output is normalized and diffed separately per language mode. Study note: useful reference for language-tag propagation in SGF.

## `sources/llvm-project/clang/test/ExtractAPI/macro_doc_comments.c`
Focused regression for macro documentation attachment. It uses `--emit-sgf-symbol-labels-for-testing` and `FileCheck` to prove doc comments attach to ordinary macros, block comments, function-like macros, and trailing `///<` comments, while plain `//` comments and undocumented macros do not produce a `docComment` key. Risk: comment classification around macros is parser-sensitive and historically easy to regress.

## `sources/llvm-project/clang/test/ExtractAPI/macro_undefined.c`
Tests macro-related API extraction when a macro generates function declarations and is later undefined, including `#undef` of an unknown macro. Expected output contains generated functions `foo` and `bar` plus macro `HELLO`, but no crash or stale symbol from `FUNC_GEN`; Objective-C language mode affects symbol kind prefixes. Study note: this is both a preprocessor-lifetime and resilience test.

## `sources/llvm-project/clang/test/ExtractAPI/macros.c`
Detailed shape test for macro symbol serialization. It checks object-like macros, function-like macros, multi-parameter macros, C99 variadics, and GNU variadics, verifying exact `declarationFragments`, parameter rendering, labels, locations, and Objective-C macro kind identifiers. Risk: fragment spelling for variadic syntaxes (`", ...)"`, `"...)")` is highly presentation-specific.

## `sources/llvm-project/clang/test/ExtractAPI/metadata_and_module.c`
Pure metadata smoke test for ExtractAPI output. `FileCheck` only asserts presence and structure of `metadata.formatVersion`, `metadata.generator`, and `module.platform` fields plus `--product-name=module`; there are no symbols. Study note: this is a contract guard for top-level JSON schema stability.

## `sources/llvm-project/clang/test/ExtractAPI/method_template.cpp`
Checks extraction of a class method template. Important pieces are class symbol `Foo`, member template symbol `Bar` with kind `Method Template`, dependent parameter type `c:t0.0`, `swiftGenerics`, and `memberOf` relationship. Risk: private default access is part of the observable contract here and can regress if access filtering changes.

## `sources/llvm-project/clang/test/ExtractAPI/method_template_spec.cpp`
Extends the previous case with an in-class explicit specialization. It expects both the primary method template and specialized `Bar<int>` as a `Method Template Specialization`, each with separate precise IDs and `memberOf` relationships to `Foo`. Study note: this distinguishes template-member specialization serialization from ordinary overloaded methods.

## `sources/llvm-project/clang/test/ExtractAPI/methods.cpp`
Broad method-shape regression using inline `FileCheck` against labeled SGF output. It exercises private/public/protected access, instance/static/virtual methods, `constexpr`, `const`, `noexcept`, and correct `memberOf` relationships, while checking method-kind identifiers like `c++.method` vs `c++.type.method`. Risk: because it checks many formatting details inline, it is dense but brittle.

## `sources/llvm-project/clang/test/ExtractAPI/multiple_inheritance.cpp`
Verifies multiple inheritance relationship emission. Symbols are `Fizz`, `Foo`, `Bar`, `FooBar`, with `inheritsFrom` edges `Foo->Fizz`, `Bar->Fizz`, and `FooBar` inheriting from both `Foo` and `Bar`; declaration fragments intentionally summarize declarations without bases. Study note: relationship edges, not declaration text, carry inheritance topology.

## `sources/llvm-project/clang/test/ExtractAPI/namespace.cpp`
Simple namespace membership test. It checks that namespace `Foo` is emitted as `c++.namespace`, class `Bar` gets path `Foo/Bar`, and a `memberOf` relationship points from `c:@N@Foo@S@Bar` to `c:@N@Foo`. Risk: minimal, but it anchors path-component behavior for nested scopes.

## `sources/llvm-project/clang/test/ExtractAPI/nested_namespaces.cpp`
Covers namespace-in-namespace extraction. It expects two namespace symbols and one `memberOf` edge from `Foo::Bar` to `Foo`, with path components `["Foo"]` and `["Foo","Bar"]`. Study note: this is the namespace analogue of the class-in-namespace test.

## `sources/llvm-project/clang/test/ExtractAPI/non_type_template.cpp`
Stress test for C++ template parameter rendering in SGF. It covers non-type template parameters with defaults, partial specialization on a non-type value, deeply nested template-template parameter packs, defaulted template-template parameters referencing `Foo`, instantiated global variable `var`, and an in-template typedef using `Foo<T>`; all checks are via `FileCheck` on `declarationFragments` and precise IDs. Risk: very high brittleness, but it is a strong reference for Clang’s template USR/declaration fragment encoding.

## `sources/llvm-project/clang/test/ExtractAPI/operator_overload.cpp`
Regression for overloaded operator methods. It validates that `int operator+(int x);` is emitted as an instance method with precise ID `c:@S@Foo@F@operator+#I#`, correct parameter and return fragments, and `memberOf` relationship to `Foo`. Study note: operator spelling is treated as the symbol title/path component directly.

## `sources/llvm-project/clang/test/ExtractAPI/platform-serialization.c`
Checks target-triple to platform metadata lowering for `arm64-apple-ios17.1-macabi`. Important assertions are `environment: "macabi"`, `operatingSystem.name: "ios"`, and normalized minimum version `14.0.0`, all emitted under `platform`. Risk: this pins Clang’s platform canonicalization rules, which may change if target normalization changes.

## `sources/llvm-project/clang/test/ExtractAPI/pointers.c`
Tests pointer rendering in function parameters and return types. It verifies `*` and `**` placement in `declarationFragments` and `functionSignature`, across `foo`, `bar`, `baz`, and `qux`, using `%clang -extract-api` and JSON diff. Study note: return-pointer types are split into a type fragment plus trailing text fragments, which is easy to forget.

## `sources/llvm-project/clang/test/ExtractAPI/simple_inheritance.cpp`
Minimal inheritance regression for one derived class. It checks two class symbols and one `inheritsFrom` edge `Bar -> Foo`, with no extra relationship noise. Study note: this is the base comparison point for the multiple-inheritance variant.

## `sources/llvm-project/clang/test/ExtractAPI/struct.c`
C struct extraction test with field membership and doc comments. It verifies `Color` as `c.struct`, `Red/Green/Blue/Alpha` as instance properties, top-level and field-level docs, and `memberOf` edges for each field. Risk: doc-comment attachment to the immediately following field (`Alpha`) is part of the visible contract.

## `sources/llvm-project/clang/test/ExtractAPI/type-alias.cpp`
Single C++ `using` alias regression. It checks `using MyAlias = int;` is serialized with kind `c++.typealias`, identifier `c:@MYALIAS`, and expected declaration fragments/title/path. Study note: this complements the C/ObjC `typedef` tests by exercising the C++ alias-declaration path.

## `sources/llvm-project/clang/test/ExtractAPI/typedef.c`
Rich typedef test in Objective-C header mode. It covers plain aliases (`MyInt`), pointer-to-incomplete-struct aliases (`BarPtr`) with preserved alias use in later function signatures, and block-pointer typedef `CustomType` reused as a parameter type; key fields are alias `type` encodings and replacement of raw underlying syntax with alias identifiers where appropriate. Risk: block syntax and alias-preservation behavior are both easy places for formatting regressions.

## `sources/llvm-project/clang/test/ExtractAPI/typedef_anonymous_record.c`
Tests anonymous struct/enum typedefs in both C and C++ header modes. It expects the typedefed anonymous record itself to become the named structure/enumeration symbol (`c:@SA@MyStruct`, `c:@EA@MyEnum`), later typedef chains to reference those symbols, and enum cases to attach via `memberOf`. Study note: this is about symbol ownership/name selection when the source has no tag name.

## `sources/llvm-project/clang/test/ExtractAPI/typedef_chain.c`
Checks transitive typedef chains under Objective-C header mode with JSON diff. It verifies alias `type` fields point to the immediately previous alias (`MyIntInt -> MyInt`, `MyIntIntInt -> MyIntInt`) rather than collapsing straight to `int`, preserving the public typedef chain. Risk: consumers depending on alias layering would break if Clang canonicalized too aggressively.

## `sources/llvm-project/clang/test/ExtractAPI/typedef_struct_enum.c`
Covers typedefed named struct/enum declarations plus a separate typedef of a forward-declared struct. It asserts that `typedef struct Test {} Test;` and `typedef enum Test2 {...} Test2;` are emitted as structure/enumeration symbols rather than plain aliases, while `TypedefedFoo` remains a `Type Alias` to `c:@S@Foo`. Study note: the test clarifies where Clang collapses typedef+definition into one primary record symbol.

## `sources/llvm-project/clang/test/ExtractAPI/typedef_underscore.c`
Variant of anonymous/named typedefed struct using an underscored tag `_MyStruct` and public typedef name `MyStruct`. It checks the primary symbol precise ID tracks the tag (`c:@S@_MyStruct`) but navigator/title/path components prefer the public typedef name. Risk: name-selection rules for tagged typedefs are subtle and visible to API consumers.

## `sources/llvm-project/clang/test/ExtractAPI/underscored.c`
Filter test for underscored/internal-looking symbols. It expects `_HiddenGlobal`, `_HiddenRecord`, its member, and `_HIDDEN_MACRO` to be omitted, while exposed counterparts remain in output. Study note: this documents ExtractAPI’s default public-surface heuristic for leading underscores.

## `sources/llvm-project/clang/test/ExtractAPI/union.c`
Union extraction analogue to the struct test. It checks union symbol `Union`, instance properties `a` and `b`, doc comments on both the union and fields, and `memberOf` relationships. Risk: field docs on unions share the same attachment path as struct fields, so this guards that code path too.

## `sources/llvm-project/clang/test/FixIt/Inputs/nullability-objc.h`
Input header used by nullability fix-it tests for Objective-C pointer spellings. It enumerates several pointer forms (`id<Protocol>`, class pointers, parameterized class pointers) and encodes expected warning notes plus exact `_Nullable`/`_Nonnull` insertion columns via `CHECK`; integration role is as reusable fixture data, not a standalone run target. Risk: spacing-sensitive insert locations are brittle across parser/tokenization changes.

## `sources/llvm-project/clang/test/FixIt/Inputs/nullability.h`
Companion input fixture for C nullability fix-its. It covers array parameters with empty, sized, and `*` bounds plus a macro-generated pointer case that intentionally must not get fix-its on either macro definition or expansion. Study note: this file mostly documents the policy boundary for safe automatic edits.

## `sources/llvm-project/clang/test/FixIt/attr-format.c`
Small parseable-fixit regression for `format` attribute arguments. It intentionally supplies wrong indices to `strftime` and `printf` format attributes and checks exact numeric replacement edits (`1 -> 0`, `10 -> 2`). Risk: attribute-argument diagnostics and fix-it source ranges are highly exacting but important for tooling.

## `sources/llvm-project/clang/test/FixIt/dereference-addressof.c`
Exercises fix-it suggestions for pointer/integer and pointer/value mismatches in calls and assignments. Important cases are “take the address with `&`”, “dereference with `*`”, and “remove `&`/`*`” across parameters and assignments; the workflow copies the file, applies `-fixit`, then recompiles pedantically. Study note: this is a behavioral validation of edit applicability, not parseable-fixit text.

## `sources/llvm-project/clang/test/FixIt/fixit-availability.c`
Checks automatic insertion of an `if (__builtin_available(...))` guard around a call to a newer macOS API. It verifies the two inserted text edits around `function();` and also asserts no inappropriate fix-it is suggested for a struct field typed as a new API. Risk: multiline insertion formatting is part of the contract.

## `sources/llvm-project/clang/test/FixIt/fixit-bool.cpp`
Minimal regression for `-Wint-in-bool-context` fix-its under C++26. It expects `bool t1 = x << x;` to receive edits wrapping the shift in parentheses and comparing `!= 0`. Study note: the diagnostic is about preserving truthiness semantics, not changing the underlying shift.

## `sources/llvm-project/clang/test/FixIt/fixit-c++11.cpp`
Large C++11-era diagnostic recovery/fix-it suite spanning explicit conversions, alias-declaration syntax, missing semicolons, scoped-enum elaboration, lambda captures, literal operators, misplaced ellipses, malformed template-template parameters, missing semicolons after declarations, `constexpr` data members, deprecated `register`, and qualifier placement after virtual specifiers. Integration is `-verify`, then copy/apply `-fixit`, then rebuild cleanly. Risk/study note: it is broad rather than deep, so it guards many parser recovery paths with intentionally eclectic examples.

## `sources/llvm-project/clang/test/FixIt/fixit-c++17.cpp`
Regression suite for fold-expression fix-its in C++17. Each bad fold expression expects insertion of parentheses around the non-pack operand expression so the resulting fold becomes syntactically valid. Study note: this is a narrowly scoped parser-correction test for one new grammar feature.

## `sources/llvm-project/clang/test/FixIt/fixit-c++2a-tls.cpp`
Tests `constinit` mismatch recovery for `thread_local` definitions in C++20 mode. The fix-it must add `constinit` to the initializing declaration so it matches the prior `extern thread_local constinit int a;`; the run applies edits and checks the rewritten source text. Risk: order of specifiers in the replacement string is part of the expected output.

## `sources/llvm-project/clang/test/FixIt/fixit-c++2a.cpp`
C++20 fix-it coverage for pack init-capture syntax and several `constinit` mismatch scenarios, including macro-mediated spellings like `ABSL_CONST_INIT` and `MY_CONST_INIT`. It verifies both removal of illegal constrained pack syntax forms and insertion/removal of the right spelling for `constinit`-equivalent annotations. Study note: the macro cases are particularly important because the preferred fix is not always the literal keyword.

## `sources/llvm-project/clang/test/FixIt/fixit-c90.c`
Very small C90 fix-it regression. It relies on copying the file, applying fix-its, and recompiling with `-Werror -pedantic`; the only construct shown is a trailing comma in an enum, with comments explaining Clang treats it as a warning-level syntax issue here. Study note: this is legacy-language cleanup coverage.

## `sources/llvm-project/clang/test/FixIt/fixit-const-var-init.cpp`
Parseable-fixit test for missing initializers on `const` and `constexpr` variables, including templates, partial/full specializations, and a `const` function pointer. It checks exact inserted defaults (`= 0`, `= 0.0`, `= nullptr`) at the declaration site. Risk: because it spans several declaration forms, it is a concise reference for Clang’s default initializer heuristics.

## `sources/llvm-project/clang/test/FixIt/fixit-constrained-structured-binding.cpp`
Regression for invalid constrained `auto` on structured bindings in C++20. It expects the fix-it to delete the concept-constrained prefix (`UnaryC`, `BinaryC<int>`, `BinaryC<T>`) while leaving the structured binding intact. Study note: this is a syntactic restriction test rather than concept semantics.

## `sources/llvm-project/clang/test/FixIt/fixit-cxx-init-order.cpp`
Behavioral fix-it test for constructor initializer reordering. It uses `-Wreorder-ctor` / `-fixit-recompile` to ensure initializer lists are rewritten to match field/base declaration order in both a class and a derived class. Risk: multiple coordinated edits are required, so this test is important even without parseable fix-it checks.

## `sources/llvm-project/clang/test/FixIt/fixit-cxx0x-attributes.cpp`
Checks relocation fix-its for misplaced standard attributes on enum declarations. Each case expects deletion of leading `[[nodiscard]]` and reinsertion at the correct grammar position, including spelled variants with comments and qualified names like `NS::E5`. Study note: this is a precise source-range movement test for attribute parsing/recovery.
