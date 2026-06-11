## `sources/llvm-project/clang/test/Index/format-comment-cdecls.c`
Exercises comment-to-XML declaration rendering for many C declaration forms: free functions, `extern`/`static` vars, local vars, initialized globals, `typedef`, `struct`/`enum` members, and Apple block declarations. Important config is `c-index-test -test-load-source all -comments-xml-schema=... -target x86_64-apple-darwin10`; integration role is libclang comment XML normalization, with `CHECK`s proving the exact `<Declaration>` string shape. Risk/study note: output intentionally canonicalizes spelling, including stripped parameter names in block types and normalized block-literal bodies.

## `sources/llvm-project/clang/test/Index/get-cursor-includes.c`
Minimal include-cursor test that includes the same header twice, then queries a cursor position inside an included header while forcing a PCH-backed include. The run lines combine `-write-pch`, `-include %t.h`, and `-cursor-at=...Inputs/get-cursor-includes-2.h:1:5`; the expected result is an `inclusion directive=get-cursor-includes-1.h`. Dependencies are external `Inputs` headers and preprocessing records; the risk is entirely location/provenance sensitive rather than AST-complex.

## `sources/llvm-project/clang/test/Index/get-cursor-macro-args.h`
Header fixture for macro-argument cursor tests in Objective-C syntax. Important symbols are `MyClass`, nested macros `MACRO2`/`MACRO`, macro `INVOKE`, and calls `MACRO([MyClass meth])` plus `INVOKE(meth, MyClass)`. Integration role is exercising how libclang tracks macro-expanded ObjC message-send arguments; study note: nested expansion and token-origin mapping are the interesting parts here.

## `sources/llvm-project/clang/test/Index/get-cursor.c`
Small C cursor-position regression file covering struct declarations, fields, type references, multi-declarator vars, and anonymous-member access. Key symbols are `_MyS`, `foo`, `x`, `y`, `r_t`, and `reg.field`; the `RUN` lines query exact source coordinates and check `StructDecl`, `FieldDecl`, `TypeRef`, `VarDecl`, and `MemberRefExpr`. Risk/study note: the anonymous struct inside a union is the nontrivial case because member lookup must still map `field` to the promoted declaration.

## `sources/llvm-project/clang/test/Index/get-cursor.cpp`
Broad C++ cursor/completion/spelling regression matrix. It covers overloaded constructors in `X`, implicit member refs in `Y`/`YDerived`, local classes, template non-type function-pointer parameters (`TS`), explicit specialization (`TC<char>`), a large operator surface in `A`, range-for, user-defined literals, several `noexcept` spellings, and in-class enum initialization. Integration role is dense `c-index-test -cursor-at` coverage plus completion strings, USRs, template specialization metadata, and operator spelling classification; the main risk is extreme line/column sensitivity.

## `sources/llvm-project/clang/test/Index/getcursor-pp-pch.c`
Preprocessor cursor-location test with and without PCH. The source uses typedef `T`, macro-expanded function name `OBSCURE(func)`, and macro-expanded declaration `OBSCURE(T) DECORATION value;`; run lines compare cursor results from the header and main file in both direct-include and PCH-backed modes. Integration is detailed-preprocessing-record location fidelity; study note: the leading blank lines are likely preserving exact line numbers for `%s:5`/`%s:6` queries.

## `sources/llvm-project/clang/test/Index/getcursor-pp-pch.c.h`
Macro-only header fixture defining `OBSCURE(X)` and empty `DECORATION`, then expanding both in free-standing form. Its role is to provide PP definitions and expansions that the companion `.c` file queries through cursor-at tests. Risk is low; this is a preprocessing-record fixture, not an AST declaration test.

## `sources/llvm-project/clang/test/Index/getcursor-preamble.h`
Objective-C interface fixture with nested record state: interface `I`, embedded `struct AA`, ivars `aa` and `var`, and method `foo`. The file itself has no run lines here, so its visible role is as a reusable preamble/header input for other get-cursor tests. Study note: nested C records inside ObjC interfaces are a common ownership/location edge case.

## `sources/llvm-project/clang/test/Index/getcursor-recovery.cpp`
Recovery-AST cursor regression for invalid or unresolved calls. `testTypedRecoveryExpr1` mixes overloaded `foo` with missing `bar`, while `testTypedRecoveryExpr2` nests an invalid inner `foo(x)` inside a valid outer `foo(x, ...)`; runs use `-Xclang -frecovery-ast -Xclang -frecovery-ast-type`. Integration checks that recovered nodes still expose meaningful `OverloadedDeclRef` vs `DeclRefExpr` behavior; risk is that recovery semantics can shift when overload resolution or error recovery changes.

## `sources/llvm-project/clang/test/Index/ignore-warnings-from-headers.cpp`
Diagnostic-filtering test for included files. It includes a header that produces an unused-parameter warning, defines `g(int unusedInMainFile)`, and runs with `CINDEXTEST_IGNORE_NONERRORS_FROM_INCLUDED_FILES=1 -Wunused-parameter`; the check requires suppressing the header warning while keeping the main-file warning. Integration is diagnostic routing rather than AST indexing.

## `sources/llvm-project/clang/test/Index/ignore-warnings-from-headers.h`
Single-purpose header defining `f(int unusedInHeader) {}` so an included-file unused-parameter warning exists to suppress. It integrates directly with the companion `.cpp` test. Risk is intentional warning emission.

## `sources/llvm-project/clang/test/Index/in-class-init.cpp`
Tiny C++11 regression verifying that a field with an in-class initializer is loaded and ranged correctly. The only symbol is `S::field = 2`; the run uses `-test-load-source all -std=c++11` and checks the `FieldDecl` extent includes the initializer. Risk is low but extent-sensitive.

## `sources/llvm-project/clang/test/Index/include_test.h`
Simple one-line include wrapper for `include_test_2.h`. Its visible role is as an include-chain fixture for preprocessing/include tests elsewhere. No symbols or logic beyond path propagation.

## `sources/llvm-project/clang/test/Index/include_test_2.h`
Empty leaf header used only to exist in an include chain. Integration role is path resolution, not AST content. No visible risks.

## `sources/llvm-project/clang/test/Index/index-anonymous-union-fields.cpp`
Indexes an anonymous-union member promoted into the containing struct. `struct X { union { void *a; }; };` is checked with `-index-file` to ensure `a` is emitted as a field declaration. Study note: anonymous aggregate promotion is the behavior under test.

## `sources/llvm-project/clang/test/Index/index-attrs.c`
C attribute-indexing coverage for Windows import/export attributes spelled both as `__declspec(...)` and GNU `__attribute__((...))`. Symbols are `export_function`, `export_gnu_attribute`, `import_function`, and `import_gnu_attribute`; config is `-target armv7-windows-gnu -fdeclspec`. Integration checks that indexed declarations carry `attribute(dllexport)` / `attribute(dllimport)` uniformly across spelling variants.

## `sources/llvm-project/clang/test/Index/index-attrs.cpp`
C++ analogue of the attribute test, extending coverage to structs/classes, instance methods, and `extern "C"` functions. Important symbols are `export_s`, `import_s`, `export_gnu_s`, `import_gnu_s`, and the import/export free functions. Integration verifies attribute propagation onto member declarations and correct language classification for `extern "C"` functions; risk is target/flag sensitivity.

## `sources/llvm-project/clang/test/Index/index-auto.cpp`
C++20 indexing of deduced `auto` and constrained `auto`. The concept `Decrementable` is applied to both variable `j` and function `bar`, alongside plain `auto i` and `auto foo()`. Integration checks that constrained `auto` produces both the declaration and a `TemplateRef` back to the concept; requires `-std=gnu++20`.

## `sources/llvm-project/clang/test/Index/index-builtin-fixedpoint.c`
USR regression for the builtin fixed-point type `_Accum`. The only declaration is overloadable `testFixedPoint(_Accum)`, indexed under `-ffixed-point`, with the check asserting builtin-type encoding in the USR. Integration is ABI-ish naming stability for builtin types.

## `sources/llvm-project/clang/test/Index/index-builtin-ppc.cpp`
Target-specific builtin-type USR test for PowerPC. It declares `testPpc(__vector_quad)` and `testIBM(__ibm128)` and runs under `--target=powerpc64 -target-cpu pwr10`. Integration role is stable builtin-type naming in index output; risk is fully target-feature gated.

## `sources/llvm-project/clang/test/Index/index-builtin-riscv.c`
Target-specific builtin-type USR test for RISC-V vector types. The declaration `testRiscv(__rvv_int8mf8_t)` is indexed with `--target=riscv64 -target-feature +v`. Purpose is stable builtin-type USR encoding.

## `sources/llvm-project/clang/test/Index/index-builtin-sve.cpp`
Arm builtin-type USR coverage for `__SVInt8_t` and `__bf16`. It runs with `--target=aarch64 -target-feature +bf16 -target-feature +sve -std=c++11`, so the interesting dependency is feature-enabled builtin parsing. Integration is target-specific builtin symbol encoding.

## `sources/llvm-project/clang/test/Index/index-concept-kind.cpp`
C++20 concept-kind smoke test. It defines concept `LargeType` and uses it in `template <LargeType T> void f();`, then checks that indexing emits a `concept` declaration kind and a matching concept reference. Study note: the output tags the concept declaration with `lang: C`, which is worth remembering if auditing index-language labeling.

## `sources/llvm-project/clang/test/Index/index-concepts.cpp`
Comprehensive concept/requires indexing suite for C++20. It covers requires clauses on functions/classes, named concepts (`Con1`, `ConWithLogicalAnd`, `ConTwoTemplateParams`), namespace-qualified concepts, constrained `auto`, trailing requires, requires-expressions with value/type/nested requirements, and concept-constrained compound requirements. Integration role is deep AST/index coverage for `ConceptDecl`, `ConceptSpecializationExpr`, `RequiresExpr`, `TemplateRef`, `NamespaceRef`, and dependent `TypeRef` nodes; risk is very high line sensitivity and dependence on `-std=gnu++20 -fno-delayed-template-parsing`.

## `sources/llvm-project/clang/test/Index/index-deduction-guide.cpp`
C++17 source-symbol regression for deduction guides. It defines `declval`, forward-declares `Test`, and uses a guide `Test(C &) -> Test<T>` with a dependent default `decltype(declval<C>().d())`; checks assert symbol emission for `declval` and both `Test` forms, while explicitly forbidding a spurious `RelCall`. Study note: unevaluated context relation suppression is the real point.

## `sources/llvm-project/clang/test/Index/index-designated-init-recovery.cpp`
Crash-resistance test for invalid designated initialization in recovery mode. `NoCrash` calls `t.method({.abc = 50});`, and the run expects the specific field-designator diagnostic while indexing under `-frecovery-ast`. Integration is “recover and continue” behavior, not semantic success.

## `sources/llvm-project/clang/test/Index/index-file.cpp`
Mixed C++ declaration-kind fixture for `-index-file`. Visible coverage includes a type alias, intentionally odd `extern "C"` template syntax, template/class/function specializations in `rdar14063074`, explicit instantiation in `crash1`, mutable fields in `B`, and constructor classification in `B`/`C`. Integration role is taxonomy and property labeling (`defaulted`, `copy constructor`, `move constructor`, `explicit`, `mutable`); study note: some constructs are deliberately malformed-looking regression inputs.

## `sources/llvm-project/clang/test/Index/index-kernel-invocation.cpp`
Minimal kernel-compilation-mode smoke test. It declares `foobar` and runs `c-index-test -index-file -arch i386 -mkernel`, checking only that the function is indexed. The dependency of interest is the compilation mode, not the source.

## `sources/llvm-project/clang/test/Index/index-local-symbol.cpp`
Local-symbol indexing toggle test. `ff` contains a local `struct Foo {}`, and the run sets `CINDEXTEST_INDEXLOCALSYMBOLS=1` so the local type must be emitted. Integration is environment-controlled inclusion of local declarations.

## `sources/llvm-project/clang/test/Index/index-many-call-ops.cpp`
Stress test against recursion/stack overflow when indexing a huge chain of `operator()` calls. `struct S` defines `S &operator()();`, and `foo` executes an extremely long `s()()()...` expression; `UNSUPPORTED: ubsan` documents stack sensitivity. Integration role is robustness under pathological AST depth.

## `sources/llvm-project/clang/test/Index/index-many-logical-ops.c`
Equivalent stress test for deeply nested logical operators. `foo(int x)` returns a massive `x && x && ...` chain, and the check merely ensures indexing finishes and emits `foo`. This is a robustness/performance fixture rather than a semantic one.

## `sources/llvm-project/clang/test/Index/index-msguid.cpp`
MS-extension source-symbol relation test around GUID-bearing template arguments. `GUIDHolder` defaults a template non-type arg to `__uuidof(T)`, `GUIDInterface` supplies `__declspec(uuid(...))`, and `GUIDUse` derives from `GUIDHolder<GUIDInterface>`; the check focuses on destructor relationship output including the GUID-bearing USR. Integration depends on `-fms-extensions`.

## `sources/llvm-project/clang/test/Index/index-pch.cpp`
PCH indexing regression under nondefault wchar ABI flags. It builds a PCH from declarations `const wchar_t *wideStr = L"123";` and `struct __is_void {};`, then indexes the PCH with `LIBCLANG_NOTHREADS=1`. Integration role is preserving declarations through PCH serialization while respecting `-fwchar-type=short -fno-signed-wchar`.

## `sources/llvm-project/clang/test/Index/index-refs.cpp`
Dense reference-role fixture spanning namespaces, typedefs, enums, overloaded operators, using directives/declarations, partial specializations, default-argument references, designated initializers, field reads/writes, address-of function references, and enum use in initializers. Integration checks both that references are emitted and that duplicate references inside a single construct are suppressed where expected. Study note: this file is about reference classification (`read`, `write`, `addr`, `call`) as much as plain name lookup.

## `sources/llvm-project/clang/test/Index/index-suppress-refs.cpp`
Reference-suppression test in C++. It includes base classes `B1`/`B2`, defines `Sub : B1, B2`, and runs with `CINDEXTEST_SUPPRESSREFS=1`; checks require the class declaration but no base-class reference events. Integration is indexer configurability through env vars.

## `sources/llvm-project/clang/test/Index/index-suppress-refs.h`
Objective-C suppression fixture defining interface `I`, class `B`, and protocol `P`. No run lines are shown here, so its visible role is just to provide ObjC declarations for related suppression tests. No deeper inference is possible from the prompt.

## `sources/llvm-project/clang/test/Index/index-suppress-refs.hpp`
Header fixture defining empty classes `B1` and `B2` for the C++ suppression test. It supplies the referents that should be hidden when refs are suppressed. Risk is minimal.

## `sources/llvm-project/clang/test/Index/index-template-specialization.cpp`
Template-specialization indexing with implicit instantiation enabled. `g` constructs `Foo<int>` and calls `foo.f(0)`, while `D<T> : B<T>` exercises template base references; the inline `FIXME` notes that references currently point to template declarations rather than specialization decls. Integration role is specialization/reference policy coverage under `CINDEXTEST_INDEXIMPLICITTEMPLATEINSTANTIATIONS=1`.

## `sources/llvm-project/clang/test/Index/index-template-template-param.cpp`
Very small template-template-parameter default-argument test in Objective-C++ mode. `Template2` defaults its template-template parameter to `Template1`, and indexing should emit a reference to `Template1`. The language mode `-x objective-c++` is the notable configuration detail.

## `sources/llvm-project/clang/test/Index/index-templates.cpp`
Large template AST/USR regression suite. It covers type, non-type, and template-template parameters; default template args; partial and explicit specializations of `vector`; explicit instantiation; dependent `using` declarations; dependent calls and overload sets; aggregate initialization with dependent typedefs; template-template defaults in `storage`; non-type enum/int template args; specialization of `foo<float, 9, ...>`; and alias templates. Integration is broad `-test-load-source` plus `-test-load-source-usrs` coverage, and the inline `FIXME`s indicate known gaps in emitted refs for some template parameters.

## `sources/llvm-project/clang/test/Index/index-with-working-dir.c`
One-line function declaration used only to verify `-working-directory=%S` handling. The AST content is trivial (`void foo();`); integration is path/working-directory resolution. Risk is negligible.

## `sources/llvm-project/clang/test/Index/initializer-memory.cpp`
Memory-usage regression for massive initializers. It declares million-element arrays for POD and class types, with both `{0}` and `{}` initializers, then checks reported memory stays around 0–1 MB. Integration is parser/indexer allocation behavior, especially avoiding materializing huge initializer trees unnecessarily.

## `sources/llvm-project/clang/test/Index/inline-assembly.c`
Inline-assembly extraction test using two asm blocks. The first checks target-independent template/operand formatting with named operands and `volatile`; the second checks a valid x86-style template, input/output constraints tied to `tmp`, and clobber collection. Integration is `c-index-test -test-inline-assembly` coverage for asm template rewriting and operand-to-expression mapping.

## `sources/llvm-project/clang/test/Index/invalid-rdar-8236270.cpp`
Malformed-TU crash regression. Despite ending with incomplete `int main(`, the file should still expose partial declarations for `struct abc *P` and `main` itself. Integration is frontend recovery stability, not semantic correctness.

## `sources/llvm-project/clang/test/Index/keep-going-include-cycle.c`
Keep-going preprocessing test through an include cycle. It includes external `cycle.h` and `foo.h`, runs with `CINDEXTEST_KEEP_GOING=1`, and expects both the cycle diagnostic and successful discovery of `global_var` from the later header. Integration is “diagnose but continue preprocessing.”

## `sources/llvm-project/clang/test/Index/keep-going-template-instantiations.cpp`
Keep-going regression combining a missing include with a later external template-instantiation header. The only visible check is that `error: expected class name` must not appear when indexing under `CINDEXTEST_KEEP_GOING=1`. Dependencies are external and not visible, so the actionable note is that this is a cascade-prevention diagnostic test.

## `sources/llvm-project/clang/test/Index/keep-going.cpp`
Recovery/keep-going fixture around missing includes. It intentionally misses `missing1.h` and `missing2.h`, defines template `A<T>` plus derived `B`/`C`, then includes valid `foo.h`; run lines check both emitted include directives and continued type info for later declarations, with and without `CINDEXTEST_EDITING`. Integration role is resilient AST/index production after fatal include errors.

## `sources/llvm-project/clang/test/Index/linkage.c`
Linkage-classification test for `External`, `Internal`, and `NoLinkage`. It spans enums, globals, `static` vars/functions, parameters, locals, function-pointer parameters, and a block-scope `extern int test2;` shadowing a file-scope `static int test2;`. Study note: the duplicated `test2` checks verify that block-scope redeclaration preserves the underlying internal linkage classification.

## `sources/llvm-project/clang/test/Index/load-classes.cpp`
Class-member load-source regression with rich member variety. `struct X` covers converting/copy constructors, destructor, conversion operator, const/static member functions, member templates, virtual and pure virtual methods, friend functions/templates, and friend class declarations, plus an out-of-line constructor definition. Integration checks access specifiers, abstract-class marking, friend emission, and several areas marked by `FIXME` where `TypeRef` output is missing.

## `sources/llvm-project/clang/test/Index/load-decls.c`
Basic declaration-loading coverage for enums and function parameters. `enum Color` includes aliasing enumerator `Rouge = Red`, and `PR17970(void (*)(int), float)` tests nested anonymous parameter declarations. Integration role is simple AST cursor loading and reference emission for enumerator initializers.

## `sources/llvm-project/clang/test/Index/load-exprs.c`
C expression-loading suite with both standard and Clang-extension constructs. It exercises typedef casts, `sizeof`, compound literals, GNU omitted-middle conditional `ptr ? : &x`, blocks with `__block` capture and nested block invocation, designated initializers into nested array members, and `__builtin_offsetof`; config is `-fblocks`. Integration is expression cursor coverage across extension-heavy C syntax, especially member/designator references.

## `sources/llvm-project/clang/test/Index/load-namespaces.cpp`
Namespace loading/regression file for reopened namespaces, aliases, using directives, using declarations, and qualified out-of-line definitions. Important symbols are `std`, nested `rel_ops`, aliases `std98`/`std0x`, overloaded `g`, and alias `my_rel_ops`. Integration checks that namespace identity and `NamespaceRef` emission remain correct across reopening and alias chaining.

## `sources/llvm-project/clang/test/Index/load-staticassert.cpp`
Minimal C++11 `static_assert` AST loading test. The file checks that the `StaticAssert` node and its child binary operators, integer literals, and string literal all load with correct extents. Integration is focused and low-risk.

## `sources/llvm-project/clang/test/Index/load-stmts.cpp`
Large statement/expression load-source regression covering condition declarations in `for`/`if`/`while`/`switch`, virtual and nonvirtual base specifiers, `typeid`, pseudo-destructors, dependent calls with explicit template arguments, placement new, functional and C-style casts, dependent construction, `__has_nothrow_assign`, constructor initializer lists, labels/computed goto, and `reinterpret_cast`. Integration requires `-frtti -fno-delayed-template-parsing` and is a broad statement-node coverage matrix; risk is high line sensitivity.

## `sources/llvm-project/clang/test/Index/missing_vfs.c`
VFS-overlay error-handling test. The run passes a nonexistent overlay with `-ivfsoverlay %t/does-not-exist.yaml`, expects a fatal stderr diagnostic, and still checks stdout contains the local `foo` declaration. Integration is split-channel behavior under configuration failure.

## `sources/llvm-project/clang/test/Index/move-assignment-operator.cpp`
Semantic-classification test for move-assignment detection. `Foo` defines true move-assignment overloads plus near misses (templated, wrong parameter types, by-value copy-assignment), and templated `Bar<T>` repeats valid move-assignment forms. Integration uses `-test-print-type --std=c++11` to verify which methods get the `(move-assignment operator)` label versus ordinary method or copy-assignment labels.

## `sources/llvm-project/clang/test/Index/ms-if-exists.cpp`
MS-extension token-annotation test around `__if_exists` and `__if_not_exists` inside a function template. The checked tokens cover the template type `T`, member access `t.foo()`, and local declaration `int *i = t;`; config uses `-fms-extensions -fno-ms-compatibility -fno-delayed-template-parsing`. Integration is token-to-cursor mapping in extension-gated conditional parsing.

## `sources/llvm-project/clang/test/Index/ms-property.cpp`
MS `__declspec(property)` source-symbol and relation test. `Simple` declares accessors `GetX`/`PutX` and property `propX`; `test()` writes and reads `s.propX`, with checks requiring both property references and implicit `RelCall` edges to the corresponding accessor methods. Integration is extension-specific property modeling rather than ordinary field/member refs.

## `sources/llvm-project/clang/test/Index/namespaced-base-ctor-init.cpp`
Small regression for qualified base-constructor mem-initializers. `Derived() : ns1::Base() {}` should emit both `NamespaceRef=ns1` and `TypeRef=struct ns1::Base`. Integration role is constructor-initializer reference accuracy for qualified base names.
