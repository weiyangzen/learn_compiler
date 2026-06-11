## `sources/llvm-project/clang/test/Index/Core/index-source.cpp`
Purpose: exhaustive `c-index-test core -print-source-symbols` regression for C++ source indexing, using `FileCheck` plus `-include-locals` to verify symbol kinds, USRs, mangled names, relations, and containment. Important coverage includes constructors/destructors, inheritance, typedef/using aliases, primary/partial/full template specializations, pseudo-override matching in specializations, default arguments/template defaults, namespace aliases, structured bindings, deduction guides, `static_assert`, `__builtin_offsetof`, and C++17 syntax; risk is very high line/column sensitivity and broad coupling to Clang indexer behavior, so even small syntax/comment edits can invalidate many checks.

## `sources/llvm-project/clang/test/Index/Core/no-templated-canonical-decl.cpp`
Purpose: targeted regression that a template with a template-template parameter (`template <template <typename> class A> class B`) indexes with the expected canonical declaration rather than a malformed templated canonical decl. Dependency/integration: driven by `c-index-test core -print-source-symbols -include-locals`; risk is narrow but sensitive to USR/canonicalization logic for higher-order templates.

## `sources/llvm-project/clang/test/Index/Inputs/CommentXML/invalid-function-01.xml`
Negative CommentXML fixture: a `<Function>` with an empty `<Parameters>` block, used to ensure the XML/schema validator rejects missing parameter entries. Integration is as parser/schema input; study note: parameter lists appear structurally present but semantically incomplete.

## `sources/llvm-project/clang/test/Index/Inputs/CommentXML/invalid-function-02.xml`
Negative fixture for CommentXML parameter validation: `<Parameters>` contains an empty `<Parameter>` node. Risk under test is accepting placeholder parameter elements without required name/term/discussion content.

## `sources/llvm-project/clang/test/Index/Inputs/CommentXML/invalid-function-03.xml`
Negative fixture: legacy-style `<Parameter>` uses an empty `<Term>` with a valid `<Definition>`, checking that blank parameter names are rejected. Integration role is schema/parser hardening around required text content, not just element presence.

## `sources/llvm-project/clang/test/Index/Inputs/CommentXML/invalid-function-04.xml`
Negative CommentXML case where `<Term>` contains only whitespace, exercising trimming/blank-content rejection rather than simple missing-node rejection. Risk area is whitespace normalization in XML comment parsing.

## `sources/llvm-project/clang/test/Index/Inputs/CommentXML/invalid-function-05.xml`
Negative fixture with a parameter that has only `<Term>x1</Term>` and no definition/discussion. It checks that partially specified legacy parameter docs are invalid.

## `sources/llvm-project/clang/test/Index/Inputs/CommentXML/invalid-function-06.xml`
Negative fixture for inline markup validation: `<monospaced>` is present but empty inside an abstract paragraph. This guards against accepting structurally valid but content-empty inline comment nodes.

## `sources/llvm-project/clang/test/Index/Inputs/CommentXML/invalid-function-07.xml`
Negative function-comment fixture using modern parameter form with `<Index>-1</Index>`, checking that parameter indices must be non-negative. Integration role is numeric field validation for generated/parsed comment XML.

## `sources/llvm-project/clang/test/Index/Inputs/CommentXML/invalid-function-08.xml`
Negative parameter-direction fixture where `isExplicit="aaa"` is non-boolean text. This tests strict attribute parsing for `<Direction>` metadata.

## `sources/llvm-project/clang/test/Index/Inputs/CommentXML/invalid-function-09.xml`
Negative parameter-direction fixture where the `<Direction>` body is `aaa` instead of an allowed direction token like `in`/`out`/`in,out`. Study note: content enums are validated separately from the `isExplicit` attribute.

## `sources/llvm-project/clang/test/Index/Inputs/CommentXML/invalid-function-10.xml`
Negative template-parameter fixture: `<TemplateParameters>` contains a `<Parameter>` with only a name and no index/discussion. It exercises stricter requirements for template parameter documentation nodes.

## `sources/llvm-project/clang/test/Index/Inputs/CommentXML/invalid-function-11.xml`
Negative template-parameter fixture where `<Index>` is non-numeric text (`aaa`). This is a schema/parser numeric coercion guard.

## `sources/llvm-project/clang/test/Index/Inputs/CommentXML/invalid-function-12.xml`
Negative fixture for top-level function attributes: `templateKind="aaa"` is an unsupported enum value on `<Function>`. Integration role is validating comment XML attribute vocabularies.

## `sources/llvm-project/clang/test/Index/Inputs/CommentXML/invalid-function-13.xml`
Negative parameter fixture combining `<IsVarArg />` with a named parameter, which is structurally inconsistent for variadic marker semantics. Risk under test is accepting impossible parameter encodings.

## `sources/llvm-project/clang/test/Index/Inputs/CommentXML/invalid-para-kind-01.xml`
Negative paragraph-kind fixture: `<Para kind="">` uses an empty kind attribute. This checks that paragraph classification cannot be blank when specified.

## `sources/llvm-project/clang/test/Index/Inputs/CommentXML/invalid-para-kind-02.xml`
Negative paragraph-kind fixture with unsupported `kind="zzz"`. Integration role is validating the allowed documentation paragraph taxonomy.

## `sources/llvm-project/clang/test/Index/Inputs/CommentXML/valid-availability-attr-01.xml`
Positive CommentXML availability fixture for a function with `IntroducedInVersion`, `DeprecatedInVersion`, `RemovedAfterVersion`, and `DeprecationSummary`. It defines the expected XML shape for platform availability metadata with major.minor versions.

## `sources/llvm-project/clang/test/Index/Inputs/CommentXML/valid-availability-attr-02.xml`
Positive availability fixture matching the previous shape but using patch versions (`8.0.1`, etc.), ensuring version parsing preserves full dotted components. Risk area is overly strict version-format handling.

## `sources/llvm-project/clang/test/Index/Inputs/CommentXML/valid-class-01.xml`
Positive minimal `<Class>` comment XML fixture with name and abstract. It serves as a baseline for class comment serialization/validation.

## `sources/llvm-project/clang/test/Index/Inputs/CommentXML/valid-class-02.xml`
Positive class fixture with `templateKind="template"`, defining the valid encoding for primary template class comments. Integration role is mapping AST template-kind state into XML attributes.

## `sources/llvm-project/clang/test/Index/Inputs/CommentXML/valid-class-03.xml`
Positive class fixture with `templateKind="specialization"`, representing full template specialization comments. Study note: this distinguishes specialization from primary templates at the XML layer.

## `sources/llvm-project/clang/test/Index/Inputs/CommentXML/valid-class-04.xml`
Positive class fixture with `templateKind="partialSpecialization"`, covering the third class template-kind form used by the serializer/parser.

## `sources/llvm-project/clang/test/Index/Inputs/CommentXML/valid-deprecated-attr.xml`
Positive function comment fixture with a plain `<Deprecated>` text node. It defines the non-availability-attribute form for deprecation messaging.

## `sources/llvm-project/clang/test/Index/Inputs/CommentXML/valid-enum-01.xml`
Positive minimal `<Enum>` comment XML fixture. Integration role is baseline validation for enum documentation objects.

## `sources/llvm-project/clang/test/Index/Inputs/CommentXML/valid-function-01.xml`
Positive minimal `<Function>` fixture with only name and abstract. This is the simplest valid function-comment XML shape.

## `sources/llvm-project/clang/test/Index/Inputs/CommentXML/valid-function-02.xml`
Positive inline-markup fixture covering `<bold>`, `<monospaced>`, `<emphasized>`, and `<rawHTML>` with both malformed and non-malformed flags. It exercises rich-text serialization/parsing rules and escaping behavior.

## `sources/llvm-project/clang/test/Index/Inputs/CommentXML/valid-function-03.xml`
Positive parameter-doc fixture using a named parameter, implicit direction (`isExplicit="0"`), and discussion text without an explicit index. Study note: this shows index is optional in some parameter encodings.

## `sources/llvm-project/clang/test/Index/Inputs/CommentXML/valid-function-04.xml`
Positive parameter-doc fixture similar to the previous file but with `<Index>0</Index>`, covering indexed parameter comments. Integration role is ensuring positional metadata and direction metadata coexist.

## `sources/llvm-project/clang/test/Index/Inputs/CommentXML/valid-function-05.xml`
Positive function fixture with a `<Discussion>` section containing one paragraph. This is the baseline for non-abstract extended discussion content.

## `sources/llvm-project/clang/test/Index/Inputs/CommentXML/valid-function-06.xml`
Positive function fixture with `<ResultDiscussion>`, defining XML for return-value documentation. Risk area is distinguishing result discussion from general discussion.

## `sources/llvm-project/clang/test/Index/Inputs/CommentXML/valid-function-07.xml`
Comprehensive positive function-comment fixture covering ordered/unordered/vararg parameters, explicit and implicit directions, exceptions, result discussion, discussion paragraphs, and verbatim blocks. It is a dense schema reference for most function documentation features.

## `sources/llvm-project/clang/test/Index/Inputs/CommentXML/valid-function-08.xml`
Positive template-parameter documentation fixture with indexed and unindexed template parameters plus discussions. Integration role is validating the separate `<TemplateParameters>` channel from runtime parameters.

## `sources/llvm-project/clang/test/Index/Inputs/CommentXML/valid-function-09.xml`
Positive function fixture with `templateKind="template"`, representing primary function templates at the XML layer.

## `sources/llvm-project/clang/test/Index/Inputs/CommentXML/valid-function-10.xml`
Positive function fixture with `templateKind="specialization"`, covering specialized function template comment XML.

## `sources/llvm-project/clang/test/Index/Inputs/CommentXML/valid-inline-command-01.xml`
Positive namespace comment fixture containing an inline `<anchor id="aaa">`, used to validate inline-command support in abstract paragraphs. Risk under test is preserving empty/non-rendering inline nodes.

## `sources/llvm-project/clang/test/Index/Inputs/CommentXML/valid-namespace-01.xml`
Positive minimal `<Namespace>` comment XML fixture. It is baseline coverage for namespace documentation serialization.

## `sources/llvm-project/clang/test/Index/Inputs/CommentXML/valid-other-01.xml`
Positive minimal `<Other>` documentation fixture, likely covering declarations not mapped to a more specific top-level XML tag. Study note: this shows the schema supports a generic fallback entity type.

## `sources/llvm-project/clang/test/Index/Inputs/CommentXML/valid-para-kind-01.xml`
Positive paragraph-kind matrix enumerating accepted `kind` values like `attention`, `author`, `bug`, `note`, `remark`, `todo`, `warning`, etc. Integration role is a vocabulary reference for paragraph classification.

## `sources/llvm-project/clang/test/Index/Inputs/CommentXML/valid-typedef-01.xml`
Positive minimal `<Typedef>` comment XML fixture. It provides baseline validation for typedef documentation objects.

## `sources/llvm-project/clang/test/Index/Inputs/CommentXML/valid-typedef-02.xml`
Comprehensive typedef-comment fixture combining template parameters, function-style parameters, result discussion, and general discussion under `<Typedef>`. This shows the schema allows rich callable-like docs on typedef entities.

## `sources/llvm-project/clang/test/Index/Inputs/CommentXML/valid-unavailable-attr.xml`
Positive function-comment fixture combining `<Deprecated>` text with `<Unavailable/>`. It covers coexisting deprecation and hard unavailability markers.

## `sources/llvm-project/clang/test/Index/Inputs/CommentXML/valid-variable-01.xml`
Positive minimal `<Variable>` documentation fixture. It is baseline schema coverage for variable comments.

## `sources/llvm-project/clang/test/Index/Inputs/Frameworks/DocCommentsA.framework/Headers/DocCommentsA.h`
Framework header fixture with two documented functions and a dependency on `<DocCommentsC/DocCommentsC.h>`. Integration role is cross-framework doc-comment indexing/import testing; risk is framework include resolution rather than local syntax.

## `sources/llvm-project/clang/test/Index/Inputs/Frameworks/DocCommentsB.framework/Headers/DocCommentsB.h`
Same pattern as `DocCommentsA.h`: two documented functions plus import of `DocCommentsC`. It supports multi-framework comment visibility and include graph tests.

## `sources/llvm-project/clang/test/Index/Inputs/Frameworks/DocCommentsC.framework/Headers/DocCommentsC.h`
Single documented function in a framework header, acting as the shared imported dependency for A/B framework tests. Study note: this is the leaf doc source in the small framework graph.

## `sources/llvm-project/clang/test/Index/Inputs/Frameworks/Framework.framework/Headers/Framework.h`
Minimal framework header exposing `int *getFrameworkVersion();`. Integration role is framework include/indexing smoke coverage with essentially no semantic complexity.

## `sources/llvm-project/clang/test/Index/Inputs/Headers/a.h`
Tiny header declaring `getA()`, used as include/input material in index tests. Risk and study value are low; it mainly anchors include-resolution behavior.

## `sources/llvm-project/clang/test/Index/Inputs/Headers/a_extensions.h`
Companion tiny header declaring `getAExtensions()`. Integration role is likely extension/header layering in include stack tests.

## `sources/llvm-project/clang/test/Index/Inputs/Headers/crash.h`
Header intentionally capable of forcing a compiler crash via `#pragma clang __debug crash` when `CRASH` is defined, while otherwise declaring `getCrashString()`. It is a crash-recovery input; risk is deliberate debug pragma behavior, not normal compilation semantics.

## `sources/llvm-project/clang/test/Index/Inputs/Headers/nested/nested.h`
Minimal nested-path header declaring `getNested()`. Its main purpose is exercising nested include path handling.

## `sources/llvm-project/clang/test/Index/Inputs/a.h`
Guarded header defining `typedef int A;`. Integration role is simple named-type input for cursor/include tests; note the include guard avoids recursion side effects unlike some other fixtures.

## `sources/llvm-project/clang/test/Index/Inputs/annotate-comments-preprocessor.h`
Contains only a block comment. It is included by preprocessor comment tests to ensure comments inside directives/includes do not crash comment handling.

## `sources/llvm-project/clang/test/Index/Inputs/b.h`
Single typedef `float B;`, used as a trivial secondary include/type source. No significant risks beyond name resolution.

## `sources/llvm-project/clang/test/Index/Inputs/base_module_needs_vfs.h`
Declares `base_module_needs_vfs()`, acting as the leaf header behind module/VFS overlay tests. Integration depends on virtual filesystem mapping rather than file-local complexity.

## `sources/llvm-project/clang/test/Index/Inputs/c-index-pch.h`
Guarded PCH input exposing `foo(int,float)` and external variable `bar`. Integration role is baseline precompiled-header content for `c-index-test` loading/writing tests.

## `sources/llvm-project/clang/test/Index/Inputs/cindex-from-source.h`
Single typedef `t0`, used as simple source-to-index input. Study note: minimal fixtures like this isolate tooling behavior from language complexity.

## `sources/llvm-project/clang/test/Index/Inputs/complete-at-EOF.c`
Small completion fixture defining macro `CAKE` and typedef `foo`, likely used to test code completion at end-of-file. Risk area is incomplete/trailing-input handling rather than semantics.

## `sources/llvm-project/clang/test/Index/Inputs/complete-pch.h`
Objective-C header declaring interfaces `A` and `B` with instance and class methods. Integration role is completion/PCH coverage for Objective-C members.

## `sources/llvm-project/clang/test/Index/Inputs/crash-preamble-classes.h`
C++ header with incomplete base `Incomplete`, derived `X`, and `Y` inheriting constructors via `using X::X;`. It is a crash-oriented preamble fixture stressing incomplete-type inheritance and constructor inheritance during indexing.

## `sources/llvm-project/clang/test/Index/Inputs/crash-recovery-code-complete-remap.c`
Deliberate crash-recovery test input: emits a warning, then triggers `#pragma clang __debug crash`, with RUN lines expecting reparse failure under file remapping. Integration role is robustness verification for code-completion/reparse paths.

## `sources/llvm-project/clang/test/Index/Inputs/crash-recovery-reparse-remap.c`
Another crash-recovery remap fixture containing duplicate `int x;` around a deliberate crash pragma. Study note: the leading blank lines/warning context help distinguish remapped file parsing from original source parsing.

## `sources/llvm-project/clang/test/Index/Inputs/cycle.h`
Self-including header (`#include "cycle.h"`), used to exercise include-cycle handling. Risk is deliberate recursion, mitigated by the driver/test harness rather than the file itself.

## `sources/llvm-project/clang/test/Index/Inputs/declare-objc-predef.h`
Objective-C predefinition fixture declaring `Protocol`, `Class`, and `id` in unusual forward-declaration/typedef style. Integration role is validating predeclared ObjC runtime types and parser resilience to minimal runtime stubs.

## `sources/llvm-project/clang/test/Index/Inputs/empty.h`
Empty header fixture. It exists to test tooling behavior with no declarations/content.

## `sources/llvm-project/clang/test/Index/Inputs/foo.h`
Shared C header declaring `global_var`, two functions, and `struct MyStruct { int field_var; }`. It is a central dependency for several indexing/token-annotation fixtures and provides both global/function/field reference targets.

## `sources/llvm-project/clang/test/Index/Inputs/get-cursor-includes-1.h`
Guarded header declaring external `blah`. Integration role is include-cursor testing with a canonical guarded header.

## `sources/llvm-project/clang/test/Index/Inputs/get-cursor-includes-2.h`
Includes `get-cursor-includes-1.h` twice, testing include deduplication and cursor attribution through repeated includes. Risk is entirely about include tracking, not declarations.

## `sources/llvm-project/clang/test/Index/Inputs/guarded.h`
Guarded header defining global `int y;`, used in multi-include-guard detection tests. Study note: contrast with `pragma-once.h` in related preprocessor fixtures.

## `sources/llvm-project/clang/test/Index/Inputs/hidden-redecls-sub.h`
Objective-C fixture with protocol `P1` containing duplicate `p1_method` declarations and a category `Foo (SubP1)` adopting `P1`. Integration role is hidden-redeclaration handling for ObjC protocols/categories.

## `sources/llvm-project/clang/test/Index/Inputs/hidden-redecls.h`
Minimal Objective-C interface `Foo` with one method, serving as the base declaration for hidden-redeclaration/category tests. Dependency is the companion sub-header.

## `sources/llvm-project/clang/test/Index/Inputs/keep-going-template-instantiations.h`
Template-instantiation robustness fixture defining `c<T,v>`, alias `d = c<bool,false>`, and `struct foo : public d {}`. It stresses indexer/error-recovery behavior through template alias inheritance.

## `sources/llvm-project/clang/test/Index/Inputs/module-undef.h`
Defines then undefines `MY_MACRO`. Integration role is module/preprocessor state tracking rather than AST content.

## `sources/llvm-project/clang/test/Index/Inputs/module_needs_vfs.h`
Module client header importing `BaseModuleNeedsVFS` then calling `base_module_needs_vfs()` from an inline wrapper. It depends on the VFS overlay/module map setup and verifies indexed module import resolution.

## `sources/llvm-project/clang/test/Index/Inputs/objc.h`
Objective-C inheritance fixture with `Base` ivar/methods and subclass `Sub` overriding a method. It provides basic ObjC member, ivar, class-method, and override relationships for index tests.

## `sources/llvm-project/clang/test/Index/Inputs/pragma-once.h`
Tiny `#pragma once` header defining `int i;`. Integration role is comparing pragma-once include guarding with traditional macro guards.

## `sources/llvm-project/clang/test/Index/Inputs/pragma_disable_warning.h`
Contains only `#pragma clang diagnostic ignored "-Wunused-parameter"`. It is a preprocessing/pragma-handling fixture with no AST payload.

## `sources/llvm-project/clang/test/Index/Inputs/preamble-reparse-1.c`
Mostly empty file used as a minimal source in preamble reparse tests. Study note: blank files are useful for isolating preamble bookkeeping from syntax.

## `sources/llvm-project/clang/test/Index/Inputs/preamble-reparse-2.c`
Single-definition source `int x;`, likely paired with the previous file to detect preamble/body differences during reparsing. Integration role is minimal state change.

## `sources/llvm-project/clang/test/Index/Inputs/preamble-reparse-changed-module/head.h`
Objective-C header declaring interface `I` with `call_me`. It is the “old” module header in changed-module preamble tests.

## `sources/llvm-project/clang/test/Index/Inputs/preamble-reparse-changed-module/new-head.h`
Variant of the previous header where `I` exposes `call_me_new` instead. Risk under test is stale module/preamble caching across header content changes.

## `sources/llvm-project/clang/test/Index/Inputs/preamble-with-error.h`
Invalid header on purpose: `enum FFF` lacks a body/semicolon before `extern Int *const www;`. It is an error-containing preamble fixture for recovery tests.

## `sources/llvm-project/clang/test/Index/Inputs/preamble-with-implicit-import-A.h`
Comment-only header used as a harmless include in implicit-import tests. It mainly labels the include chain.

## `sources/llvm-project/clang/test/Index/Inputs/preamble-with-implicit-import-B.h`
Header with `#pragma once`, circular include to `C.h`, and `typedef struct { char x; } Typo;`. It is the source of `Typo` in an implicit import/circular include scenario.

## `sources/llvm-project/clang/test/Index/Inputs/preamble-with-implicit-import-C.h`
Header with `#pragma once` and circular include back to `B.h`. Integration role is reproducing incomplete implicit-import visibility without infinite recursion.

## `sources/llvm-project/clang/test/Index/Inputs/preamble-with-implicit-import.h`
Includes only `A.h` but declares `useTypeFromB(Typo *)`, referencing a type defined in `B.h` that is not imported. This intentionally creates an implicit-import/preamble visibility problem.

## `sources/llvm-project/clang/test/Index/Inputs/preamble.h`
Inline C function with an invalid pointer assignment (`int *` from `float *`) to seed diagnostics in preamble tests. Integration role is ensuring preamble creation and diagnostics survive simple semantic errors.

## `sources/llvm-project/clang/test/Index/Inputs/preamble_macro_template.h`
Defines `STATIC_CAST` macro and template `foo` using it in a cast expression. It combines macro expansion with dependent template syntax for preamble/index tests.

## `sources/llvm-project/clang/test/Index/Inputs/prefix.h`
Guarded header declaring `int foo(int);`, likely used as a prefix/PCH include. No special risks beyond simple header resolution.

## `sources/llvm-project/clang/test/Index/Inputs/record-parsing-invocation-remap.c`
Deliberate parser crash fixture using `#pragma clang __debug parser_crash`. Integration role is testing that parsing invocations are recorded around remapped crash scenarios.

## `sources/llvm-project/clang/test/Index/Inputs/redeclarations.h`
C++ redeclaration/friend fixture with `class X`, templates `B`/`C`, and `class D` using `B<D, class A>` plus `friend struct C<A>;`. It stresses dependent friend and inline forward-declaration parsing in index tests.

## `sources/llvm-project/clang/test/Index/Inputs/remap-complete-to.c`
Incomplete source with `f0` containing an invalid pointer subtraction between `float*` and `int*`, followed by unfinished function `g()`. It is a remap/code-completion recovery input.

## `sources/llvm-project/clang/test/Index/Inputs/remap-load-to.c`
Simple function `foo(int,float)` returning `parm1 + parm2`, intentionally mixing int/float in the return expression. It is a lightweight remap/load target with no structural complexity.

## `sources/llvm-project/clang/test/Index/Inputs/reparse-instantiate.h`
Template-instantiation fixture with forward-declared `S`, generic `c(T)`, and specialization `S<int>` calling `c(&S<int>::b)`. It exercises reparsing around member pointer instantiation inside a specialized class.

## `sources/llvm-project/clang/test/Index/Inputs/reparse-issue.h`
Malformed input containing `asdf;`, used as a minimal parse-error trigger. Integration role is reparse error handling rather than language semantics.

## `sources/llvm-project/clang/test/Index/Inputs/retain-comments-from-system-headers-module.map`
Module map exposing `retain_comments_from_system_headers` with one header and `export *`. It is configuration input for comment-retention tests involving system headers.

## `sources/llvm-project/clang/test/Index/Inputs/retain-comments-from-system-headers.h`
System header fixture marked with `#pragma clang system_header` and a documented function `system_function(int a)`. It verifies whether documentation survives system-header/module treatment.

## `sources/llvm-project/clang/test/Index/Inputs/t1.c`
C source using `foo.h` to define `foo_func`, local/loop variables, field accesses on multiple structs, and a block literal capturing `global_var`. Integration role is broad reference/field/local/block indexing coverage; risk is mixed C and blocks syntax.

## `sources/llvm-project/clang/test/Index/Inputs/t2.c`
Companion source to `t1.c` defining `global_var`, `bar_func`, a call back into `foo_func`, and pointer field access `ms->field_var`. Together with `foo.h`, it forms a small cross-translation-unit reference graph.

## `sources/llvm-project/clang/test/Index/Inputs/usrs-system.h`
Defines `MACRO_FROM_SYSTEM_HEADER_1 meow`; it is a minimal system-header macro source for USR/macro handling tests. No AST complexity.

## `sources/llvm-project/clang/test/Index/Inputs/vfsoverlay.yaml`
VFS overlay JSON-like YAML mapping `OUT_DIR` files to `INPUT_DIR` external contents, including a module map and framework header path. Integration role is critical configuration for module/VFS indexing tests; risk is path-string correctness rather than syntax semantics.

## `sources/llvm-project/clang/test/Index/USR/array-type.cpp`
USR regression ensuring function template specializations with array parameter types `char[16]`, `char[32]`, and `char[64]` get distinct USRs. Dependency is `c-index-test core -print-source-symbols`; study note: array extent must participate in template specialization identity.

## `sources/llvm-project/clang/test/Index/USR/decl-context.cpp`
USR test for anonymous namespaces inside different named namespaces (`ns`, `ns2`), checking declaration context encoding in generated USRs. Risk area is collision between same-named local entities in distinct anonymous contexts.

## `sources/llvm-project/clang/test/Index/USR/func-template.cpp`
USR regression for overloaded member templates inside class template `A`, including a non-template overload, member function template, and explicit specialization. It verifies distinct USR encodings across those three forms.

## `sources/llvm-project/clang/test/Index/USR/func-type.cpp`
USR test matrix for function overloads differing only by nested function-pointer signatures, plus confirmation that top-level `const` on value parameters does not change the USR. Integration role is canonical type encoding in USR generation.

## `sources/llvm-project/clang/test/Index/USR/linkage.cpp`
USR regression showing that `extern "C"` linkage specs are omitted from USRs for enclosed declarations and do not themselves produce USRs. Important symbols are namespace `ns` and variable `X`.

## `sources/llvm-project/clang/test/Index/USR/structural-value-tpl-arg.cpp`
C++20 USR test for structural non-type template arguments: floating-point `Tpl<1.5>`/`Tpl<1.7>` and pointer-valued `Tpl<&s.n>` vs `Tpl<(void*)&s.n>`. It verifies stable hashing/identity for structural NTTP values in specialization USRs.

## `sources/llvm-project/clang/test/Index/allow-editor-placeholders.cpp`
Smoke test that editor placeholders like `<#placeholder#>` do not produce parse errors during indexing. Integration role is IDE-facing tolerance for unfinished buffer text.

## `sources/llvm-project/clang/test/Index/annotate-attribute.cpp`
Token/load-source annotation test for GNU `annotate` attributes on methods, access sections, class templates, and function templates. It checks propagation of access-specifier annotations to following members, stopping when access changes; risk is subtle attribute inheritance semantics.

## `sources/llvm-project/clang/test/Index/annotate-comments-availability-anyappleos.cpp`
Comment XML regression for `availability(anyAppleOS, ...)` attributes, verifying generated XML contains both the original “any Apple OS” entry and inferred `macOS` entry. Dependencies include the comment XML schema and Apple target triple; risk is platform-availability expansion logic.

## `sources/llvm-project/clang/test/Index/annotate-comments-availability-attrs.cpp`
Comment XML test for explicit availability, deprecated, and unavailable attributes, including version tuples and escaping of messages with `<foo.h>`. Integration role is AST-attribute to XML comment serialization; risk is duplication/escaping/version formatting.

## `sources/llvm-project/clang/test/Index/annotate-comments-macros.c`
Macro documentation attachment test covering preceding `///`, block comments, trailing `///<`, and per-redefinition comment ownership. It verifies that macros participate in raw/brief comment extraction similarly to declarations.

## `sources/llvm-project/clang/test/Index/annotate-comments-preprocessor.c`
Crash-resilience test for comments appearing in includes, macro definitions, conditionals, and pragmas; success criterion is just syntactic survival under `%clang_cc1 -fsyntax-only`. Study note: comments inside preprocessor directives are intentionally ignored as documentation here.

## `sources/llvm-project/clang/test/Index/annotate-comments-unterminated.c`
Regression that properly terminated comments still attach to declarations even when followed later by an unterminated comment causing a compile error. Integration role is comment recovery amid lexer failure.

## `sources/llvm-project/clang/test/Index/annotate-comments.cpp`
Large Doxygen attachment regression covering many comment spellings, adjacency rules, member/trailing comments, mixed block/line groups, malformed commands, macro docs, PCH serialization, and HTML/XML generation validity. It is the main doc-comment behavior matrix; risk is extreme sensitivity to line numbers and attachment heuristics.

## `sources/llvm-project/clang/test/Index/annotate-context-sensitive.cpp`
Token annotation test for context-sensitive `final` and `override`, ensuring they are treated as attributes in class/method positions but normal identifiers/type names elsewhere. Important symbols: `Derived`, nested `struct final`, typedef `override`, and overridden methods.

## `sources/llvm-project/clang/test/Index/annotate-deep-statements.cpp`
Stress test for token annotation on an extremely deep chained call AST (`s()()()...`) to prevent stack overflow. It is unsupported under ASan/UBSan because sanitizer stack overhead can mask the intended limit.

## `sources/llvm-project/clang/test/Index/annotate-macro-args.h`
Objective-C macro-argument annotation fixture using selector syntax inside macros (`MACRO([MyClass meth])`, `INVOKE(meth, MyClass)`). Integration role is verifying index/token annotation through macro-expanded ObjC message expressions.

## `sources/llvm-project/clang/test/Index/annotate-nested-name-specifier.cpp`
Extensive token-annotation matrix for nested-name specifiers, namespace aliases, dependent `typename`/`template`, using declarations/directives, pseudo-destructors, unresolved vs resolved overloaded refs, and dependent template-template arguments. It is a major regression surface for correct token-to-AST mapping in qualified C++ names.

## `sources/llvm-project/clang/test/Index/annotate-operator-call-expr.cpp`
Token annotation regression for overloaded `operator()` and `operator[]`, ensuring the punctuation tokens `(` `)` `[` `]` are annotated as references to the operator declarations in nested expressions. Risk is wrong ref-range attribution when operators nest.

## `sources/llvm-project/clang/test/Index/annotate-tokens-cxx0x.cpp`
C++11 token-annotation coverage for parameter packs/`sizeof...`, `decltype`, builtin type traits, `override`, and `std::initializer_list` construction. Integration role is broad modern-language token mapping validation.

## `sources/llvm-project/clang/test/Index/annotate-tokens-include.c`
Minimal inclusion-directive token annotation test verifying `#`, `include`, and the string literal map to an inclusion cursor for `annotate-tokens-include.h`. It is a baseline preprocessing-token case.

## `sources/llvm-project/clang/test/Index/annotate-tokens-include.h`
One-line declaration `int foo();`, serving only as the target of the inclusion-directive annotation test.

## `sources/llvm-project/clang/test/Index/annotate-tokens-pp.c`
Large preprocessor token-annotation regression spanning macro definitions/expansions, token pasting, nested macros, function bodies inside macro args, include guards, `__FILE__`, and conditional compilation. Important risk/study note: several `FIXME` checks document known limitations where closing `)` tokens are not annotated as macro expansions.

## `sources/llvm-project/clang/test/Index/annotate-tokens-preamble.c`
Simple preamble token test ensuring ordinary comments and a trivial function are annotated consistently, including under `CINDEXTEST_EDITING=1`. Integration role is baseline preamble/editing behavior.

## `sources/llvm-project/clang/test/Index/annotate-tokens-unexposed.cpp`
Regression for Windows/MSVC target ensuring a synthesized `MSInheritanceAttr` on `Foo` does not cause tokens inside the class to become `UnexposedAttr`. It is a narrow cursor-kind stability test.

## `sources/llvm-project/clang/test/Index/annotate-tokens-with-default-args.cpp`
Definition-side token annotation test for `Foo::m(Foo *f)` when the declaration in the header has a default argument. It checks that the out-of-line definition annotates types/parameters normally without default-arg confusion.

## `sources/llvm-project/clang/test/Index/annotate-tokens-with-default-args.h`
Header declaring `struct Foo { void m(Foo *f = 0); }`, supplying the default argument used by the companion annotation test. Study note: default args live only on the declaration, not the definition.

## `sources/llvm-project/clang/test/Index/annotate-tokens.c`
Broad C token-annotation regression covering casts, `sizeof`, compound literals, GNU omitted-middle conditional operator, builtins, loops, switch/case enum refs, attributes, macro-generated designated initializers, anonymous struct-in-union bitfields, and range truncation behavior. It is a general-purpose C token mapping stress test with several nontrivial GNU extensions.

## `sources/llvm-project/clang/test/Index/annotate-tokens.cpp`
Broad C++ token-annotation regression covering assignment operators, `__is_base_of`, prefix/postfix `operator++`, overloaded `operator->`, non-type template parameters with function pointers, out-of-line template member definitions, `if` init-statements, destructors, and trailing return types. Integration role is general cursor/token mapping across mixed C++ constructs.

## `sources/llvm-project/clang/test/Index/annotate-toplevel-in-objccontainer.m.h`
Objective-C container fixture placing C declarations and an enum inside an `@interface`. It is used to test how top-level non-ObjC declarations are surfaced when nested in an ObjC container context.

## `sources/llvm-project/clang/test/Index/asm-attribute.c`
Tiny test that a function with `__asm__("_foo_")` exposes both the `FunctionDecl` and the asm label cursor/range. Integration role is attribute surface coverage for assembler labels.

## `sources/llvm-project/clang/test/Index/attributes.c`
Source-index test for assorted GNU/Clang attributes: `packed`, `pure`, `const`, `noduplicate`, `flag_enum`, `convergent`, `warn_unused_result`, `warn_unused`, and `aligned`. It verifies attribute cursor presence and extent attachment on structs, functions, enums, and trailing attributes.

## `sources/llvm-project/clang/test/Index/availability.c`
C availability regression using function and enum availability/deprecation attributes across `macosx`, `ios`, and `swift`, including duplicated attrs that should normalize into a combined view. Integration role is availability metadata printing in `c-index-test`.

## `sources/llvm-project/clang/test/Index/availability.cpp`
C++11 deleted-function availability test: free function `foo`, deleted member `foo`, and deleted constructor `Foo()`. It verifies deleted entities show as unavailable and print correct types.

## `sources/llvm-project/clang/test/Index/binop.cpp`
`-test-print-binops` regression enumerating almost every binary and compound assignment operator, plus `.*` and `->*`. Integration role is mapping AST binary operator kinds to printed `BinOp` codes; risk is operator-kind renumbering or printing drift.

## `sources/llvm-project/clang/test/Index/blocks.c`
Blocks-language source-index test using `-fblocks`, `__block`, a block literal with typed parameter, cast, field access, and invocation on `_foo`. It validates block AST nodes and captured/local references in indexing output.

## `sources/llvm-project/clang/test/Index/boxed-exprs.h`
Objective-C boxed-expression fixture using `@(cs)` inside an inline function after defining a minimal `NSString` API. Integration role is parsing/indexing boxed expressions without needing full Foundation headers.

## `sources/llvm-project/clang/test/Index/c-index-getCursor-pp.c`
Cursor-at-preprocessor regression covering macro definitions/expansions, inclusion directives, `__FILE__`, `#ifdef`, `defined()`, and cursors inside macro definitions. It verifies cursor lookup works on preprocessing tokens both normally and in editing mode.

## `sources/llvm-project/clang/test/Index/c-index-pch.c`
PCH round-trip smoke test: build a PCH from `c-index-pch.h`, include it into an AST, then confirm both PCH declarations and local declarations (`wibble`, `wonka`) load. Integration role is ensuring libclang TU loading preserves PCH content.

## `sources/llvm-project/clang/test/Index/c-index-redecls.c`
Stress file containing many repeated `void socrates(void);` declarations to ensure loading/writing ASTs with deep redeclaration chains does not overflow the thread stack. No semantic complexity beyond redecl volume.

## `sources/llvm-project/clang/test/Index/c-index-unsupported-warning-test.c`
Harness test invoking code completion with an unknown warning flag under `-Werror`. Purpose is ensuring unsupported warnings do not break the code-completion/indexing pipeline catastrophically.

## `sources/llvm-project/clang/test/Index/cindex-test-inclusions.c`
Inclusion-stack regression for `c-index-test -test-inclusion-stack-source`, checking reported include ancestry through `include_test.h` and `include_test_2.h`, both normally and in editing mode. Integration role is source include graph introspection.

## `sources/llvm-project/clang/test/Index/code-completion-skip-bodies.cpp`
Code-completion regression showing function bodies are skipped during completion: error from `undeclared1` in a skipped body should not appear, while `undeclared2` in the active function still does. Important symbol is field `S::x`, which must remain completable.

## `sources/llvm-project/clang/test/Index/code-completion.cpp`
Major code-completion test for member access on inherited/converted types, overload candidate ranking, expression-context completions, and alias template completion. It uses intentionally broken include `nonexistent_header.h` to keep diagnostics present while still exercising completion behavior; risk is output ordering and context classification.

## `sources/llvm-project/clang/test/Index/codecompletion-chained.cpp`
Chained-PCH code-completion test that builds two layered PCHs from conditional-compilation branches, then completes both top-level and namespace-qualified names (`Cake::`). Integration role is verifying completion works through stacked includes/PCH state.

## `sources/llvm-project/clang/test/Index/comment-c-decls.c`
Comment XML/HTML serialization test for C declarations: functions, externs, variables, locals, typedefs, structs/fields, enums/enumerators, and blocks. It verifies the `<Declaration>` text emitted for each declaration form, including initialized globals and block types.

## `sources/llvm-project/clang/test/Index/comment-cplus-decls.cpp`
Large C++ comment-declaration serialization test covering classes, constructors/destructors, fields, friend declarations, namespace-qualified friends, template friends, and default arguments. Integration role is ensuring generated declaration strings in comment XML match C++ surface syntax across many friend/template cases.

## `sources/llvm-project/clang/test/Index/comment-cplus-template-decls.cpp`
Comment serialization regression for template declarations, constructors/destructors of class templates, `using` declarations from dependent bases, function templates, and typedefs of template specializations. Study note: one `FIXME` records missing declaration output for a deeply nested template-template-parameter case.

## `sources/llvm-project/clang/test/Index/comment-cplus11-specific.cpp`
C++11 comment-inheritance test for `typedef` and `using` aliases to a documented forward declaration. It checks that explicit docs on aliases override inherited docs, while undocumented aliases inherit the underlying entity’s comment.

## `sources/llvm-project/clang/test/Index/comment-custom-block-command.cpp`
Regression for custom block commands supplied via `-fcomment-block-commands=CustomCommand`, including PCH round-trip and XML/AST output. It ensures custom commands are parsed as block commands and serialized into discussion paragraphs rather than rejected as unknown.

## `sources/llvm-project/clang/test/Index/comment-lots-of-unknown-commands.c`
Stress test for comment parsing with many unknown `@command` names, designed to exceed earlier command-ID encoding limits without wrapping. Integration role is parser robustness and AST preservation for large unknown-command vocabularies.

## `sources/llvm-project/clang/test/Index/comment-redeclarations.cpp`
Redeclaration-comment inheritance test where only the second forward declaration of `Foo` is documented, but the first declaration and final definition should still surface the same comment. Risk area is comment association across redeclaration chains.

## `sources/llvm-project/clang/test/Index/comment-to-html-xml-conversion-with-original-literals.cpp`
Comment declaration-string regression ensuring enumerator initializers preserve original literal spellings and macro spellings where appropriate (`0x10`, `1u + 010`, `ARG(0x1)`, `MACROCONCAT(3, 2)`, floating literal `0.25e3`). It also highlights one macro case that expands to a concrete value in the declaration text (`weirdMacros = 33`).
