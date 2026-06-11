## `sources/llvm-project/clang/test/Index/comment-to-html-xml-conversion.cpp`
Purpose: exhaustive libclang comment-conversion regression covering `FullCommentAsHTML`, `FullCommentAsXML`, and `CommentAST` for Doxygen-style commands, raw HTML, entities, malformed HTML, many declaration kinds, inheritance fallback, `\todo`, and exception tags, with direct-source and PCH paths both exercised. Dependencies/integration: `%clang_cc1`, `c-index-test`, `FileCheck`, and `comment-xml-schema.rng`; this is the main behavior map for external comment serialization, and it is intentionally brittle to line numbers, USRs, escaping, command alias semantics, and XML element ordering.

## `sources/llvm-project/clang/test/Index/comment-with-preamble.c`
Purpose: regression that reparsing with a preamble does not truncate a raw doc comment before `Foo`. Key points: `//!` comment text includes UTF-8 punctuation, and checks `RawComment`, `RawCommentRange`, and `BriefComment` through `c-index-test -test-load-source-reparse`, so it specifically guards comment retention across preamble/editing flows.

## `sources/llvm-project/clang/test/Index/comment-xml-schema.c`
Purpose: schema-validation harness for comment XML samples using `xmllint` and the Relax NG schema in `bindings/xml/comment-xml-schema.rng`. Integration/risk: it verifies both valid and invalid fixture sets under `Inputs/CommentXML`, so schema changes or serializer changes must stay aligned with these fixtures or this file will flag contract drift immediately.

## `sources/llvm-project/clang/test/Index/compile_commands.json`
Purpose: compilation database fixture with one unique file entry, one duplicate-file/multi-command case, and a negative lookup case. Integration/risk: it drives `c-index-test -compilation-db` lookup semantics, so path matching, command preservation, duplicate result ordering, and missing-file diagnostics are the relevant study points.

## `sources/llvm-project/clang/test/Index/complete-access-checks-crash.cpp`
Purpose: tiny crash regression for code completion on `Derived().` where only a protected base member exists. The check is not just correctness but stability: `bar()` must appear marked `(inaccessible)` instead of crashing during access filtering.

## `sources/llvm-project/clang/test/Index/complete-access-checks.cpp`
Purpose: broad access-control completion test for members, base classes, `using` declarations, private/protected inheritance, and implicit vs explicit member access. Integration/risk: it exercises libclang’s accessibility labeling in completion results, so regressions usually show up as wrong visibility, missing inherited members, or bad treatment of `using P::member` and private-base exposure.

## `sources/llvm-project/clang/test/Index/complete-and-plugins.c`
Purpose: verifies code completion still works when a Clang plugin is loaded via `-load` and `-add-plugin`. Dependency/integration: it requires `plugins, examples` and the `PrintFunctionNames` plugin, and the key risk is plugin side effects corrupting completion output or traversal order.

## `sources/llvm-project/clang/test/Index/complete-arrow-dot.cpp`
Purpose: tests member completion recovery for mistyped `.` vs `->`, with and without exposing fix-it annotations via `CINDEXTEST_COMPLETION_INCLUDE_FIXITS`. Study note: context classification intentionally differs (`Dot member access`, `Arrow member access`, or `Unknown`), so this file is about recovery metadata as much as the candidate list.

## `sources/llvm-project/clang/test/Index/complete-at-EOF.c`
Purpose: verifies completion works at physical EOF and immediately after the preamble in editing/caching mode. Integration: it uses an input file under `Inputs/complete-at-EOF.c` and checks that preamble handling does not suppress macro or typedef completions at boundary positions.

## `sources/llvm-project/clang/test/Index/complete-cached-globals.cpp`
Purpose: regression for cached-global completion so namespace-imported names `SomeClass` and `SomeFunction` appear unqualified. Risk/study: it compares normal and editing+caching flows and specifically guards against leaking `SomeNamespace::` qualification into cached completion results.

## `sources/llvm-project/clang/test/Index/complete-call.cpp`
Purpose: very large overload-completion matrix for free functions, member functions, templates, defaulted template parameters, variadics, and current-parameter placement across many cursor positions. Integration/risk: this is a core study file for how `c-index-test` formats `OverloadCandidate` signatures and tracks argument position, and it is highly line/column sensitive.

## `sources/llvm-project/clang/test/Index/complete-constructor-params.cpp`
Purpose: constructor-call overload completion for class templates, copy constructors, and deleted copy construction through containing members (`Foo` inside `Bar`). Risk: it checks both normal constructor signatures and the absence of an invalid synthesized copy-ctor candidate under C++11, so it guards semantic filtering rather than just candidate printing.

## `sources/llvm-project/clang/test/Index/complete-ctor-inits.cpp`
Purpose: constructor-initializer-list completion test covering base initializers, virtual bases, fields already initialized, and a malformed colon in a non-constructor template member. Study note: it verifies candidate suppression after prior initializers and includes a target-specific case (`i386-apple-darwin`) for layout-dependent behavior.

## `sources/llvm-project/clang/test/Index/complete-cxx-inline-methods.cpp`
Purpose: completion inside inline class methods, out-of-line definitions, and constructor initializer lists for nested types and bases. Integration/risk: it checks correct container/context reporting for `Vec`, initializer suggestions for `MyCls`/members, and template-base ctor-init completion for `X<int>`.

## `sources/llvm-project/clang/test/Index/complete-declarators.cpp`
Purpose: declarator-context completion around friend declarations and qualified names, where Clang exposes several `NotImplemented` keyword completions like `const`, `volatile`, and `operator`. Study note: this file documents incomplete declarator support and the expected namespace/type visibility at different positions rather than full semantic completion.

## `sources/llvm-project/clang/test/Index/complete-documentation-templates.cpp`
Purpose: verifies brief comments propagate into completion results for function templates, implicit template instantiations, members, nested types, and partial specializations. Risk/study: it also records current gaps with `FIXME` checks for typedef comment propagation, making it a useful boundary file for documentation inheritance behavior.

## `sources/llvm-project/clang/test/Index/complete-documentation.cpp`
Purpose: smaller doc-comment completion test for free functions, classes, namespaces, methods, fields, and `\brief` handling across declarations and out-of-line definitions. Integration: it depends on `CINDEXTEST_COMPLETION_BRIEF_COMMENTS=1` and mainly guards that completion candidates carry the expected short-form text.

## `sources/llvm-project/clang/test/Index/complete-enums.c`
Purpose: C enum completion regression that also checks deprecated-attribute propagation. The important behavior is scoped by completion position: after `case` only enum constants should appear, each marked `(deprecated)` because the enum type itself is deprecated.

## `sources/llvm-project/clang/test/Index/complete-enums.cpp`
Purpose: C++11 scoped-enum completion test for `Color::` with case-label filtering. Risk/study: it ensures already-used labels can be excluded where appropriate and that printed completions preserve the `Color::` qualifier.

## `sources/llvm-project/clang/test/Index/complete-exprs.c`
Purpose: expression-context completion test spanning unavailable functions, deprecated variables, sentinel-aware function-call patterns, typedef casts, and pattern vs non-pattern output. Integration/risk: this is a representative C expression completion file for keyword availability, attribute propagation, and special formatting like `, NULL` for sentinel APIs.

## `sources/llvm-project/clang/test/Index/complete-exprs.cpp`
Purpose: C++ expression completion coverage for constructors, templates, `alignof`/`noexcept`/`nullptr`, const member bodies, and lookup inside nested class scope. Study note: it contrasts statement-start vs expression positions and documents that constructors appear as value completions only where syntactically valid.

## `sources/llvm-project/clang/test/Index/complete-functor-call.cpp`
Purpose: overload-completion test for `operator()` on a templated functor, including templated returns and nested calls like `(*S<void *>()(S<int>()))(...)`. Risk: it stresses overload selection display in call syntax rather than member syntax, including current-parameter placement and variadic-like template cases.

## `sources/llvm-project/clang/test/Index/complete-hiding.c`
Purpose: lookup-hiding regression for local variables/types shadowing globals and structs during completion. Study note: it verifies value and tag namespaces are handled separately, so local `StructA`/`ValueA` suppress outer matches while unrelated globals or struct tags remain visible where valid.

## `sources/llvm-project/clang/test/Index/complete-in-stringify.c`
Purpose: ensures completion inside macro stringification contexts falls back to `Natural language` rather than code symbols. Integration: both direct `#x` and concatenated `"2"#x MORE` cases are covered, guarding tokenizer/preprocessor context classification.

## `sources/llvm-project/clang/test/Index/complete-lambdas.cpp`
Purpose: C++11 lambda-capture completion test for capture lists under both C++ and Objective-C++ parsing. Risk/study: it documents which names are capturable at each cursor position (`local`, `this`, parameters) and that ObjC predefined typedefs (`id`, `Class`) can appear when using `-x objective-c++`.

## `sources/llvm-project/clang/test/Index/complete-macro-args.c`
Purpose: member completion inside macro arguments, including nested macros, malformed invocations, variadics, and EOF edge cases. Key behavior: ordinary macro-argument positions still resolve `p->` context correctly, but unfinished variadic expansions at EOF degrade to `Unknown` completion context.

## `sources/llvm-project/clang/test/Index/complete-macros.c`
Purpose: macro-completion test for defined/undefined macros, included-header macros, expression-context ranking, and variadic macro signature formatting. Integration/risk: it contrasts non-editing and editing+caching behavior and confirms internal guard macros from headers are not surfaced as user completions.

## `sources/llvm-project/clang/test/Index/complete-macros.h`
Purpose: simple header fixture supplying `in_header` and `MACRO_IN_HEADER` under a conventional guard. Its integration role is purely as included preamble content for macro/header completion tests.

## `sources/llvm-project/clang/test/Index/complete-memfunc-cvquals.cpp`
Purpose: completion filtering by member-function cv-qualification across object, pointer, smart-pointer, and implicit-`this` access. Study note: it is the main regression file for showing `const`/`volatile` qualifiers in completion text and suppressing methods that cannot bind to the receiver’s qualifiers.

## `sources/llvm-project/clang/test/Index/complete-optional-params.cpp`
Purpose: overload formatting for default arguments, variadics, constructors, and forward-declared class types used in defaults. Integration: it checks `Optional {...}` nesting in completion output, so this file is mainly about signature rendering rather than overload resolution.

## `sources/llvm-project/clang/test/Index/complete-pch-skip.cpp`
Purpose: regression for `CINDEXTEST_COMPLETION_SKIP_PREAMBLE=1` when a PCH-like preamble is supplied with `-include`. Risk/study: it verifies namespace-scope results and macros from the preamble can be skipped while member results from preamble-defined types still work, and also ensures skip-preamble does not break no-preamble local lookup.

## `sources/llvm-project/clang/test/Index/complete-pointer-and-reference-to-functions.cpp`
Purpose: overload-completion formatting for calls through function references/pointers returned from templates, including variadic signatures. The important output is bare call syntax rather than named functions, so this is a focused check on callable-type completion rendering.

## `sources/llvm-project/clang/test/Index/complete-preamble.cpp`
Purpose: timing/order regression for preamble creation during editing-based completion. Integration: `LIBCLANG_TIMING=1` plus `CINDEXTEST_CREATE_PREAMBLE_ON_FIRST_PARSE` checks whether parsing, precompiling preamble, and reparsing happen in the expected order while still exposing `std::wibble`.

## `sources/llvm-project/clang/test/Index/complete-preamble.h`
Purpose: header fixture defining `std::wibble` while wrapped in diagnostic push/pop pragmas and an empty reopened `std` namespace. It feeds preamble-related tests and also ensures pragmas do not interfere with preamble symbol availability.

## `sources/llvm-project/clang/test/Index/complete-qualified-cached.cpp`
Purpose: cached and uncached completion regression for qualified-name contexts at start-of-line versus after `Class::`. Study note: it specifically guards lookup-state transitions so unrelated namespace names remain visible only before the qualifier is established.

## `sources/llvm-project/clang/test/Index/complete-qualified.cpp`
Purpose: simple qualified completion test inside `Foo::` where `Foo` contains a templated member `C<Foo, class Bar> c`. Integration: it checks that class members and synthesized special members/destructor are surfaced in qualified context.

## `sources/llvm-project/clang/test/Index/complete-stmt.c`
Purpose: statement-context completion test, including optional snippet-style `else`/`else if` patterns when `CINDEXTEST_CODE_COMPLETE_PATTERNS=1` is enabled. Study note: it also captures the generic statement-start symbol set (`typedef`, parameter, basic type keywords), so it is useful for control-flow snippet behavior.

## `sources/llvm-project/clang/test/Index/complete-super.cpp`
Purpose: completion around explicit base calls like `A::foo` and `A::bar`, plus access-specifier/inheritance keyword suggestions inside class definitions. Risk/study: it checks placeholder reuse from overriding method parameters and keyword-pattern formatting for `private:`, `protected:`, and `public:`.

## `sources/llvm-project/clang/test/Index/complete-tabs.c`
Purpose: regression that tab indentation does not break line/column mapping for member completion. It is a minimal coordinate-handling test: only `x` and `y` should appear after `p->`.

## `sources/llvm-project/clang/test/Index/complete-template-friends-defined.cpp`
Purpose: completion visibility regression for templates involved in friend declarations. Integration: it verifies that friend-template declarations do not hide or corrupt normal class-template completion results in the surrounding namespace.

## `sources/llvm-project/clang/test/Index/complete-template-keywords.cpp`
Purpose: one-token test for completing the `template` keyword, with and without pattern output. Study note: it documents that pattern mode expands the token into `template<...>` shape rather than a plain identifier completion.

## `sources/llvm-project/clang/test/Index/complete-templates.cpp`
Purpose: minimal template-name completion at block scope for a class template and function template. Its role is baseline coverage that template entities appear as top-level completions with appropriate angle-bracket or parameter placeholders.

## `sources/llvm-project/clang/test/Index/complete-unterminated.c`
Purpose: robustness regression for completion in files containing inactive preprocessor regions, comments, strings, chars, and macro expansions, all under `-pedantic`. Risk: the checks mostly assert absence of parser “unterminated” errors, so this file targets recovery/stability more than semantic result richness.

## `sources/llvm-project/clang/test/Index/complete-with-annotations.cpp`
Purpose: completion output must preserve `annotate` attributes attached to fields, access specifiers, and members. Study note: it shows how annotations from the access section propagate onto enclosed members, which is ABI-irrelevant but important for tooling metadata fidelity.

## `sources/llvm-project/clang/test/Index/copy-assignment-operator.cpp`
Purpose: type-printing regression for recognizing which `operator=` overloads count as copy-assignment operators, including template class cases. Integration/risk: it relies on `c-index-test -test-print-type` annotations like `(copy-assignment operator)`, so semantic classification rules are the main contract here.

## `sources/llvm-project/clang/test/Index/coroutines.cpp`
Purpose: source-load regression for coroutine AST exposure under C++20 using `std-coroutine.h` and a custom `std::coroutine_traits<void>` specialization. Study note: it only checks `UnexposedStmt` ranges around `co_return`, so it is guarding cursor stability for coroutine syntax rather than rich semantic naming.

## `sources/llvm-project/clang/test/Index/crash-preamble-classes.cpp`
Purpose: crash regression for repeated reparsing with an included header that supplies class context (`crash-preamble-classes.h`). Integration: editing mode with `-test-load-source-reparse 5 local` is the key path, so the file mainly protects preamble/class deserialization stability.

## `sources/llvm-project/clang/test/Index/crash-recovery-code-complete.c`
Purpose: verifies libclang crash recovery during code completion on a remapped crashing file, including cleanup of the temporary preamble file. Risk/study: it depends on `crash-recovery`, `can-remove-opened-file`, and expects a controlled “Unable to perform code completion!” failure instead of process termination or leaked artifacts.

## `sources/llvm-project/clang/test/Index/crash-recovery-reparse.c`
Purpose: analogous crash-recovery test for translation-unit reparse rather than completion, again with remapped input and preamble-file cleanup. The contract is a graceful “Unable to reparse translation unit” diagnostic under crash-recovery mode.

## `sources/llvm-project/clang/test/Index/crash-recovery.c`
Purpose: baseline parse-crash recovery test using `#pragma clang __debug crash`. Integration/risk: it distinguishes normal crash-recovery behavior from `LIBCLANG_DISABLE_CRASH_RECOVERY=1`, so this file documents the expected user-visible failure mode boundary.

## `sources/llvm-project/clang/test/Index/create-libclang-completion-reproducer.c`
Purpose: verifies libclang emits a completion reproducer bundle when `CINDEXTEST_INVOCATION_EMISSION_PATH` is set. Study note: it checks reproducer metadata (`libclang.operation: complete`, invocation args, captured files) and that the temporary invocation file is removed after `%clang -cc1gen-reproducer` consumes it.

## `sources/llvm-project/clang/test/Index/create-libclang-parsing-reproducer.c`
Purpose: parse-side analog of the reproducer emission test, including a remapped-file variant. Integration: `#pragma clang __debug parser_crash` forces failure, and the important contract is metadata tagging the operation as `parse` plus proper cleanup of the emission directory.

## `sources/llvm-project/clang/test/Index/create-tu-fail.c`
Purpose: regression for loading a stale/incompatible PCH after the source file contents change. Risk/study: it expects a clean “Unable to load translation unit” instead of a crash, so this is a desynchronization/failure-path stability test.

## `sources/llvm-project/clang/test/Index/ctor-init-source-loc.cpp`
Purpose: checks source-location attribution for references appearing in constructor initializer types across dependent names, nested templates, namespaces, and typedef-like member chains. This is a precise cursor/source-range test for `TypeRef`, `TemplateRef`, and `NamespaceRef` extents in complex dependent initializer syntax.

## `sources/llvm-project/clang/test/Index/cursor-ref-names.cpp`
Purpose: verifies reference-name extraction for ordinary member calls, operator syntax, explicit `operator[]` spellings, qualified template base references, and function-template refs. Study note: the important output is `SingleRefName`/`RefName` segmentation, which is subtle for operators and qualified names.

## `sources/llvm-project/clang/test/Index/cxx-operator-overload.cpp`
Purpose: currently-disabled historical test for indexing overloaded `+` operator references and declarations through a serialized AST. Since only `RUNx` lines exist, its practical role is documentation of intended operator-reference behavior rather than active coverage.

## `sources/llvm-project/clang/test/Index/cxx11-lambdas.cpp`
Purpose: source-load and local-symbol indexing test for C++11 lambda captures and parameters. Integration/risk: it checks lambda AST nodes, capture references, typedef references, and local symbol USRs under `CINDEXTEST_INDEXLOCALSYMBOLS=1`, making it a primary indexing contract for lambda-local entities.

## `sources/llvm-project/clang/test/Index/cxx14-lambdas.cpp`
Purpose: C++14 generalized lambda capture regression for AST loading and local-symbol indexing (`ptr = &localA`, `copy = localB`). Study note: compared with the C++11 file, the key difference is that captured names become declared lambda-scope variables with their own USRs and references.

## `sources/llvm-project/clang/test/Index/cxx17-if-with-initializer.cpp`
Purpose: AST exposure test for `if` statements with an initializer in C++17. Integration: it checks the `IfStmt`, inner `DeclStmt`, `VarDecl`, and subsequent `DeclRefExpr`, so it documents how libclang surfaces the split initializer/condition structure.

## `sources/llvm-project/clang/test/Index/cxx17-structured-binding.cpp`
Purpose: AST regression for structured bindings in C++17. Risk/study: libclang reports these with `UnexposedDecl`/`UnexposedExpr` rather than richer dedicated cursor kinds, so this file captures current limitations and the exact shape clients must tolerate.

## `sources/llvm-project/clang/test/Index/cxx17-switch-with-initializer.cpp`
Purpose: AST exposure test for `switch` with an initializer, mirroring the `if`-initializer case. The study value is in the exact child structure: `SwitchStmt`, embedded `DeclStmt`, initializing expression, and condition reference.

## `sources/llvm-project/clang/test/Index/deletion.cpp`
Purpose: type-printing regression for deleted methods and constructors. Integration/risk: it checks `(unavailable)` and `(deleted)` flags plus constructor classification (`default constructor`, `converting constructor`), so semantic flags on cursors are the main contract.

## `sources/llvm-project/clang/test/Index/error-on-deserialized.c`
Purpose: verifies the `-Xclang -error-on-deserialized-decl=...` path through libclang when a declaration comes from deserialized preamble/PCH state. Integration: it writes a PCH for `targeted-top.h`, then expects an error mentioning `NestedVar1`, guarding diagnostic surfacing for deserialized entities.

## `sources/llvm-project/clang/test/Index/evaluate-cursor.cpp`
Purpose: cursor-evaluation test for literals, macro expansions, large integer constants, `alignof`, `sizeof`, constexpr expressions, builtin macros, and non-evaluable constructs like VLAs. Study note: it mixes `-evaluate-cursor-at` and `-get-macro-info-cursor-at`, so it is the best visible map of libclang constant-evaluation capabilities and limits.

## `sources/llvm-project/clang/test/Index/explicit-constructor.cpp`
Purpose: type-printing regression for C++20 `explicit(bool)` constructors versus ordinary converting constructors. Risk/study: it ensures only the `explicit`-true forms receive the `(explicit)` tag, which matters for semantic tooling that distinguishes implicit conversion viability.

## `sources/llvm-project/clang/test/Index/explicit-conversion-function.cpp`
Purpose: analogous regression for conversion operators under C++20 `explicit(bool)`. Integration: it checks `CXXConversion` cursors are flagged `(explicit)` only for explicit forms, preserving semantic parity with the constructor test.

## `sources/llvm-project/clang/test/Index/extract-api-cursor-cpp.cpp`
Purpose: SGF single-symbol extraction test for a type alias, a class field, and a nested forward-declared struct. Study note: it validates generated symbol metadata such as `parentContexts`, `declarationFragments`, precise identifiers, and `pathComponents`, so it is more API-extraction oriented than classic indexing.

## `sources/llvm-project/clang/test/Index/file-includes.c`
Purpose: inclusion-graph query test for the main file and an included header, with and without editing mode and preincluded PCH. Integration/risk: `-file-includes-in` must report exact include directives and ranges, so this file documents how libclang surfaces preprocessing include relationships.

## `sources/llvm-project/clang/test/Index/file-macro-refs.c`
Purpose: macro reference query regression for `-file-refs-at`. It verifies that querying an expansion returns both the macro definition and all expansion sites, with macro-specific cursor labeling.

## `sources/llvm-project/clang/test/Index/file-refs.c`
Purpose: C reference-query test for enum constants, globals, parameters, struct fields, typedefs, and redeclared functions. Study note: it is a compact map of how `-file-refs-at` reports declaration/definition/reference tuples and source ranges for several cursor kinds.

## `sources/llvm-project/clang/test/Index/file-refs.cpp`
Purpose: C++ reference-query coverage for namespaces, classes, constructors, overloaded functions, template type parameters, typedefs, and constructor calls through aliases. Risk/study: it highlights distinctions between `TypeRef`, `CallExpr`, `NamespaceRef`, and typedef-mediated construction, which are easy places for tooling regressions.

## `sources/llvm-project/clang/test/Index/fix-its.c`
Purpose: diagnostic/fix-it propagation test through a macro-wrapped `printf` format mismatch. Integration: the key contract is that libclang preserves the warning and replacement range (`"%lu"`) even when the call is inside `MACRO(...)`.

## `sources/llvm-project/clang/test/Index/fixit-sys-header.h`
Purpose: system-header fixture marked with `#pragma clang system_header` containing a function with an argument type mismatch candidate. Its integration role is to suppress user-facing fix-its in downstream diagnostics when the candidate declaration comes from system headers.

## `sources/llvm-project/clang/test/Index/fixit-sysheader-test.cpp`
Purpose: compares overload diagnostics/fix-it emission for calls into a system header versus a user header. Study note: both calls get the same viability message, but only the user-header case produces two fix-its, which is the behavior boundary under test.

## `sources/llvm-project/clang/test/Index/fixit-user-header.h`
Purpose: user-header counterpart to `fixit-sys-header.h`, providing the same function signature without `system_header` suppression. It exists solely so downstream tests can prove fix-its are emitted for user code but not for system-header declarations.
