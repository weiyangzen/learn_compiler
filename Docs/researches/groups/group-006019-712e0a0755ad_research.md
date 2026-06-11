## `sources/llvm-project/clang/test/PCH/macro-cmdline.c`
Purpose: verifies that command-line macro definitions remain distinguishable from source redefinitions across PCH creation/use. Key config is the two-phase `HEADER` split plus `-DMACRO1=1` when building and `-DMACRO2=1` when consuming; `FileCheck` asserts the warning points at the source redefinition and notes `<command line>` as the original. Integration role is PCH macro provenance; risk is losing definition-source tracking after serialization.

## `sources/llvm-project/clang/test/PCH/macro-redef.c`
Purpose: checks that macro redefinitions serialized into chained PCHs do not later surface as ambiguous macro state. `M1` and `M2` are redefined in different conditional phases (`HEADER1` / `HEADER2`), then referenced through a deliberate `int x` redefinition to prove the last visible macro binding is stable. Risk is duplicated or merged macro history across chained PCHs.

## `sources/llvm-project/clang/test/PCH/macro-undef.cpp`
Purpose: ensures macro undefinition affects later diagnostics and fix-its even when code is deserialized from PCH. `NULL` is defined before `f<T>` and undefined before `g<T>`; the same uninitialized-return warning should propose `= NULL` for `f` and `= 0` for `g`, proving token spelling is captured at definition time. Integration point is template body deserialization with fix-it text fidelity.

## `sources/llvm-project/clang/test/PCH/make-integer-seq.cpp`
Purpose: smoke-tests serialization of Clang’s `__make_integer_seq` builtin through PCH, with and without eager template instantiation. Important symbols are `Seq`, its `PackSize`, and the alias `MakeSeq`; `fn1` forces one specialization. Risk is builtin-template AST nodes not round-tripping through PCH.

## `sources/llvm-project/clang/test/PCH/method_pool.h`
Helper Objective-C header for `method_pool.m`; it seeds a method pool with two interfaces sharing `instMethod:` but with different return types. Significant detail is preserved whitespace and concrete `@implementation` bodies, which likely matter for location-sensitive diagnostics in the consuming test. Integration role is Objective-C method lookup/PCH serialization.

## `sources/llvm-project/clang/test/PCH/missing-file.cpp`
Purpose: validates that Clang can read a PCH after the original header is deleted and still emit a sensible diagnostic when later source lookup is needed. It depends on a generated `%t.h` containing `S`, `foo`, and `tf<T>`; the TU optionally triggers redeclaration or template instantiation paths via `REDECL` / `INSTANTIATION`. Risk is crashing or emitting unusable locations when original source files are unavailable.

## `sources/llvm-project/clang/test/PCH/modified-header-crash.c`
Purpose: regression test for “modified header after PCH build” handling, specifically “diagnose, don’t crash”. It includes a PCH built from `modified-header-crash.h`, mutates the original header, and then references `foo` so use-time validation must notice the mismatch. Dependency is the companion header; risk is stale source-manager state around invalidated PCH inputs.

## `sources/llvm-project/clang/test/PCH/modified-header-crash.h`
Minimal header containing only `int foo;`, used to build the PCH in the crash-regression test. Its simplicity isolates the header-modification check from unrelated parsing effects. Study note: this file’s role is to make PCH invalidation behavior easy to attribute.

## `sources/llvm-project/clang/test/PCH/modified-header-error.c`
Purpose: checks the user-facing fatal error when a transitively included header changes after PCH generation. The source includes `header2.h`, while the PCH was built from `header1.h` that itself includes `header2.h`; modifying `header2.h` must invalidate the PCH with the expected message. Integration role is file timestamp/content validation for dependent headers.

## `sources/llvm-project/clang/test/PCH/modified-module-dependency.module.map`
Tiny module map declaring module `test` with header `test.h` and `export *`. It is build/configuration input rather than executable code, defining module ownership for other PCH/module dependency tests. Risk area is whether module-map-backed dependencies are tracked correctly when serialized.

## `sources/llvm-project/clang/test/PCH/modulemaps-nomodules.cpp`
Purpose: ensures Clang can serialize a PCH that included a header associated with a module map even when compiling in “no modules” mode. The only visible dependency is `header.h` plus a forced `-fmodule-map-file` in the run line; the test is explicitly about not crashing, not about semantic output. Integration role is coexistence of module-map metadata with plain PCH builds.

## `sources/llvm-project/clang/test/PCH/ms-if-exists.cpp`
Purpose: exercises MSVC `__if_exists` / `__if_not_exists` inside a template across PCH serialization. `f(T)` conditionally compiles `t.foo()` or an invalid `int *i = t;`, and explicit instantiations for `HasFoo` / `HasBar` check that the right branch was preserved and instantiated. Risk is delayed member existence checks becoming stale after PCH load.

## `sources/llvm-project/clang/test/PCH/ms-pch-macro.c`
Purpose: tests PCH macro compatibility rules under MS extensions, especially how `-D` / `-U` interact with a PCH built from `variables.h`. `FOO` must match exactly unless MS extensions allow additive `BAR`; `FileCheck` validates mismatched-definition diagnostics and a warning for `BAR`. Dependencies are `variables.h` and `-fms-extensions`; risk is incorrect command-line/PCH macro reconciliation.

## `sources/llvm-project/clang/test/PCH/msvc-vector-deleting-destructors.cpp`
Purpose: ABI-focused regression for MSVC vector-deleting destructor codegen, both with direct includes and via PCH. It depends on `Inputs/msvc-vector-deleting-dtors.h`, target triples for 32/64-bit Windows, and `FileCheck` of mangled destructor/delete calls, array cookie sizing, and class-vs-global delete selection. Integration role is that PCH must not perturb ABI-lowered IR.

## `sources/llvm-project/clang/test/PCH/multiple-include-pch.c`
Purpose: checks behavior when multiple PCH files built from the same source are passed with repeated `-include-pch`. The `HEADER` split guarantees the second phase emits `#warning parsed this` if the main file still parses correctly and sees `x`. Risk is double-include PCH handling suppressing or duplicating the source body.

## `sources/llvm-project/clang/test/PCH/multiple_decls.c`
Purpose: validates that the AST printer and PCH deserializer handle namespaces where a tag name and function name are shared (`wide`, `narrow`). It depends on `multiple_decls.h`, then uses both the function and struct forms in one TU. Risk is declaration-name lookup confusing tags and ordinary identifiers after deserialization.

## `sources/llvm-project/clang/test/PCH/multiple_decls.h`
Helper header defining `struct wide` plus `int wide(char)` and `struct narrow` plus `char narrow(int)`. It deliberately stresses separate C namespaces sharing the same spelling. Integration role is to seed the declarations used in the corresponding PCH test.

## `sources/llvm-project/clang/test/PCH/namespaces.cpp`
Purpose: broad namespace serialization test covering aliases, inline namespaces, anonymous namespaces, `using` declarations, and nested classes. It depends on `Inputs/namespaces.h` for all referenced names such as `N1::t1`, `Alias1::t3`, `anon`, `ext`, and `MemberOfN4`; the TU mostly forms pointers to prove lookup works post-PCH. Risk is namespace-scope visibility drift, especially around anonymous and inline namespaces.

## `sources/llvm-project/clang/test/PCH/no-escaping-block-tail-calls.cpp`
Purpose: verifies that `-fno-escaping-block-tail-calls` does not disable tail-call optimization for a known non-escaping block loaded from PCH. It depends on `no-escaping-block-tail-calls.h` and checks emitted LLVM IR for a `tail call` inside the block invoke helper. Integration role is preservation of semantic noescape information through PCH.

## `sources/llvm-project/clang/test/PCH/no-escaping-block-tail-calls.h`
Header defines block type `BlockTy`, helper `S0`, and struct `S` whose `m()` creates a `__block S0 x` and passes a block to `func`. The critical symbol is `func(BlockTy __attribute__((noescape)))`, which supplies the optimization fact the companion test validates. Risk area is attribute loss during serialization.

## `sources/llvm-project/clang/test/PCH/nonvisible-external-defs.c`
Purpose: tests that an external declaration hidden inside a function body within a PCH still participates in later redeclaration checking. The source redeclares `g` with a conflicting signature and expects a note back into `nonvisible-external-defs.h`. Integration role is external decl visibility/reachability after deserialization.

## `sources/llvm-project/clang/test/PCH/nonvisible-external-defs.h`
Helper header with function `f` containing `extern int g(int, int);`. That declaration is not top-level-visible in the ordinary source text sense, so the test ensures Clang still records it for later diagnostics. Study note: it is specifically probing semantic, not lexical, visibility.

## `sources/llvm-project/clang/test/PCH/objc_boxable_record.h`
Tiny helper header declaring plain `struct boxable { int dummy; };` for Objective-C boxing tests. By itself it is unannotated; integration role is to contrast with the attribute-bearing typedef header. Risk is record identity mismatch when boxability metadata is layered elsewhere.

## `sources/llvm-project/clang/test/PCH/objc_boxable_record_attr.h`
Companion helper adding `__attribute((objc_boxable))` via a typedef `boxable`. It supplies the metadata path for the boxing test without duplicating the struct body. Integration role is attribute serialization on typedef-wrapped records.

## `sources/llvm-project/clang/test/PCH/objc_container.h`
Purpose: serializes Objective-C subscripting support for array and dictionary-like containers. Important symbols are `objectAtIndexedSubscript:`, `setObject:atIndexedSubscript:`, `objectForKeyedSubscript:`, and `setObject:forKeyedSubscript:`; `all()` exercises both read and write pseudo-subscripting. Risk is loss of selector-driven container semantics through PCH.

## `sources/llvm-project/clang/test/PCH/objc_exprs.h`
Purpose: captures many Objective-C expression forms in typedefs so the PCH stores them structurally rather than only textually. It covers `@"..."`, `@encode`, `@protocol`, `@selector`, qualified `id`, qualified interfaces, and a property-backed pseudo-object access in `getPseudoObject`. Integration role is ObjC expression/type AST serialization fidelity.

## `sources/llvm-project/clang/test/PCH/objc_import.h`
Helper header for import tests defining `TestPCH`, forward declarations, and `@compatibility_alias` use. `OldID1` is only aliased/forward-declared, while `OldID2` also gets an interface with `-meth`, so the consumer can test alias import behavior under different completeness states. Risk is alias or forward-decl identity drift after PCH load.

## `sources/llvm-project/clang/test/PCH/objc_methods.h`
Purpose: provides Objective-C method bodies for method-serialization tests, including a historic PR12689 switch/case regression. Important symbols are `TestPCH::instMethod`, `TestForwardClassDecl`, and the two `PR12689` implementations with simple control flow and message send. Integration role is method body deserialization and selector/member handling.

## `sources/llvm-project/clang/test/PCH/objc_property.h`
Helper header defining `TestProperties` with ivars and two `@property` declarations. It is intentionally simple: one integer and one float property plus `+alloc`. Integration role is property metadata and synthesized accessor shape inside PCH tests.

## `sources/llvm-project/clang/test/PCH/objc_stmts.h`
Purpose: serializes Objective-C exception statement forms. `TestPCH::instMethod` contains `@try`, typed `@catch`, catch-all `@catch(...)`, and `@finally`, making it a compact statement-coverage seed for later PCH loading. Risk is statement AST loss or malformed catch typing after deserialization.

## `sources/llvm-project/clang/test/PCH/objcxx-ivar-class.h`
Purpose: mixes C++ class-type ivars with Objective-C properties and synthesized accessors. `S` has user-declared special members; `C` stores `S position` as an ivar and exposes `@property(assign, nonatomic) S position`, then `@synthesize position`. Integration role is ObjC++ ivar/property serialization for nontrivial C++ object types.

## `sources/llvm-project/clang/test/PCH/ocl_types.h`
Purpose: seeds OpenCL builtin image/sampler/event/pipe types into a PCH consumer. It defines a web of typedef aliases for OpenCL opaque types, conditionally extends coverage for OpenCL 2.0+ features, enables one extension pragma, and declares pipe-taking functions. Risk is target/language-mode-sensitive builtin types not surviving serialization consistently.

## `sources/llvm-project/clang/test/PCH/optnone.cpp`
Purpose: smoke-test that an `__attribute__((optnone))` function in a header can be serialized into PCH and later included while emitting LLVM. The only symbol is `foo()` gated out of `MAIN`. Integration role is attribute persistence; failure would usually show up as codegen crashes or missing IR attributes.

## `sources/llvm-project/clang/test/PCH/pack-indexing-2.cpp`
Purpose: validates C++2c pack indexing syntax in a split-file PCH flow. `GH172464.h` defines `_TypeInfo` with `type = Ts...[id]`, instantiates `TypeInfo::type<0> a`, and the source reuses the same alias from the PCH. Risk is pack-indexing AST nodes not serializing or re-binding correctly.

## `sources/llvm-project/clang/test/PCH/pack_indexing.cpp`
Purpose: broader C++2c pack indexing coverage through PCH, with both type and value packs. Important symbols are `Type<I, U...> = U...[I]`, `Var<I, V...> = V...[I]`, and `foo` returning `V...[I]`; `fn1` instantiates all three. Integration role is builtin syntax tree support in PCH and template instantiation modes.

## `sources/llvm-project/clang/test/PCH/pch-dir.c`
Purpose: exercises Clang’s `.gch` directory probing logic for choosing a suitable precompiled header based on language mode and macro environment. The run lines create multiple candidate PCHs (`c.gch`, `cbar.gch`, `cpp.gch`), check successful selection via stats/AST-print, and verify failure/ignored-directory diagnostics otherwise. Risk areas are candidate matching, macro compatibility, and user-facing diagnostics around empty or unsuitable PCH directories.

## `sources/llvm-project/clang/test/PCH/pch-dir.h`
Minimal language-sensitive header declaring `i` in C++ and `j` in C. It is used solely to distinguish C and C++ `.gch` variants in the companion directory-probing test. Study note: the small surface keeps the selection logic under test, not semantic complexity.

## `sources/llvm-project/clang/test/PCH/pch-hdrstop-err.cpp`
Purpose: checks the failure mode for `#pragma hdrstop`-based PCH consumption when the consuming source never encounters `hdrstop`. Dependencies are `Inputs/pch-through1.h` and `Inputs/pch-through2.h`; the test builds a hdrstop PCH from this file but consumes it against the same file without the pragma taking effect early enough. Integration role is MS-style partial-PCH state machine correctness.

## `sources/llvm-project/clang/test/PCH/pch-hdrstop-warn.cpp`
Purpose: validates warning behavior for unsupported `#pragma hdrstop("name.pch")` syntax during hdrstop PCH creation/use. The key configuration is `-pch-through-hdrstop-create` with `-fms-extensions`; the only semantic content is the pragma itself and the expected warning. Risk is parser acceptance or silent ignoring of unsupported hdrstop filename arguments.

## `sources/llvm-project/clang/test/PCH/pch-hdrstop.cpp`
Purpose: positive-path hdrstop test covering PCH creation, object creation with the same boundary, and later PCH use. The file includes two through headers, declares `pch()`, hits `#pragma hdrstop`, then defines `pch()` and `other()` after the stop point; the AST dump ensures only the pre-hdrstop region is serialized. Integration role is exact hdrstop cut-off semantics.

## `sources/llvm-project/clang/test/PCH/pch-input-path-independent.c`
Purpose: verifies deterministic chained-PCH output regardless of whether the parent PCH path is passed as absolute, relative, or from a different working directory. The split-file inputs are trivial (`h1.h` and `bridging.h`), and `diff` on the resulting PCHs is the real assertion. Risk is embedding noncanonical input paths into serialized state.

## `sources/llvm-project/clang/test/PCH/pch-instantiate-templates-forward-decl.cpp`
Purpose: checks when template instantiation should happen relative to a forward declaration loaded from PCH. `g()` calls `f<X>()` before `X` is complete; `f<T>` later defines `T t;`, and only after `BODY` does `struct X {}` appear, so the incomplete-type error location proves instantiation timing. Integration role is deferred vs eager template instantiation under PCH.

## `sources/llvm-project/clang/test/PCH/pch-instantiate-templates.cpp`
Purpose: similar template-instantiation timing test, but with a bad return conversion inside `A<T>::foo()`. `bar(A<double>*)` forces `A<double>::foo`, and the expected error should appear either in the TU or during PCH build depending on `-fpch-instantiate-templates`. Risk is duplicate/missed instantiation diagnostics.

## `sources/llvm-project/clang/test/PCH/pch-no-hdrstop.cpp`
Purpose: ensures `-pch-through-hdrstop-create` can build a PCH even if no `#pragma hdrstop` appears, but later `-pch-through-hdrstop-use` still requires one in the consuming source. The body mirrors the hdrstop tests without the pragma. Integration role is fallback behavior for “hdrstop mode with no hdrstop encountered”.

## `sources/llvm-project/clang/test/PCH/pch-output-path-independent.c`
Purpose: determinism test proving output location does not affect PCH bytes. It builds the same source into `%t/a/t1.pch` and `%t/b/t2.pch` and diffs them. Risk is serialized absolute output path leakage.

## `sources/llvm-project/clang/test/PCH/pch-through1.cpp`
Purpose: negative-coverage suite for `-pch-through-header`, checking missing through-header files, missing includes during PCH creation, and interplay with `-include`. The run lines are the main content; the source body is only the harness for diagnostics. Integration role is partial-PCH boundary validation and header search correctness.

## `sources/llvm-project/clang/test/PCH/pch-through2.cpp`
Purpose: positive and negative use-time tests for `-pch-through-header`, including verifying that only code before the through header is serialized. The file includes `pch-through1.h` then `pch-through2.h`; a later use against `pch-through-use1.cpp` must fail on `through2` because it is after the boundary. Risk is incorrect truncation point or missing boundary checks.

## `sources/llvm-project/clang/test/PCH/pch-through3a.cpp`
Purpose: positive macro-compatibility case for a through-header PCH. It defines `AFOO 0`, includes `pch-through1.h`, and later consumption via `pch-through-use3a.cpp` must produce no diagnostics. Integration role is showing compatible macro state across through-header boundaries.

## `sources/llvm-project/clang/test/PCH/pch-through3b.cpp`
Purpose: warning-path companion to `pch-through3a.cpp`, validating macro mismatch diagnostics when consuming a through-header PCH. The visible symbols are just `AFOO` and whatever `pch-through-use3b.cpp` contributes; `FileCheck` expects warnings for both `AFOO` and `BFOO`. Risk is incomplete macro comparison for through-header PCHs.

## `sources/llvm-project/clang/test/PCH/pch-through3c.cpp`
Purpose: ensures a through header that is also force-included via `-include` does not spuriously warn when used successfully. The test is mostly configuration-driven: PCH build includes `Inputs/pch-through3c.h` and also sets it as the through header. Integration role is conflict-free treatment of duplicated inclusion mechanisms.

## `sources/llvm-project/clang/test/PCH/pch-through4.cpp`
Purpose: hdrstop/PCH regression involving macros that expand in a function prototype. `#pragma once`, inclusion of `pch-through-macro.h`, and declaration `void f(InOut(a) char *b, unsigned long a);` ensure macro-expanded annotations survive the partial-PCH boundary. Risk is macro token capture around hdrstop.

## `sources/llvm-project/clang/test/PCH/pch-through4a.cpp`
Purpose: similar macro-boundary test without hdrstop, using an explicit through header. `Source` and `InOut` macros expand in a prototype before `#include "Inputs/pch-through1.h"`; `other` after the include ensures there is post-boundary content. Integration role is macro preservation around `-pch-through-header` cutoffs.

## `sources/llvm-project/clang/test/PCH/pch-wasm.c`
Purpose: ABI/tooling test for PCH emitted in object-container format for WebAssembly. The run line uses `-fmodule-format=obj` and checks with `llvm-objdump` that a `__clangast` section exists in the wasm object. Integration role is binary container layout for serialized ASTs on wasm targets.

## `sources/llvm-project/clang/test/PCH/pch__VA_ARGS__.c`
Purpose: regression test ensuring `__VA_ARGS__` usage in a macro defined in source and compiled with a header PCH does not trigger bogus warnings. The only symbol is `mylog(...)` expanding to `printf(__VA_ARGS__)`; `FileCheck` asserts absence of a specific diagnostic. Risk is token classification corruption when loading PCH first.

## `sources/llvm-project/clang/test/PCH/pch__VA_ARGS__.h`
Minimal header declaring `void f(int X);`, used only to build the PCH for the `__VA_ARGS__` regression. It keeps the test focused on post-PCH macro parsing rather than header content. Integration role is inert PCH payload.

## `sources/llvm-project/clang/test/PCH/pchpch.c`
Purpose: validates nested PCH creation: building a second PCH while including a first, then consuming the result. There is no code beyond comments; the run lines are the behavior under test. Risk is chained AST-file loading failing during second-stage serialization.

## `sources/llvm-project/clang/test/PCH/pchpch1.h`
Intentionally empty header serving as the first PCH input in the nested-PCH test. Its emptiness isolates mechanics of chained PCH loading from semantic content. Study note: this is a pure sentinel/build artifact source.

## `sources/llvm-project/clang/test/PCH/pchpch2.h`
Second intentionally empty header for the nested-PCH creation test. It is used to build a PCH while including the first empty PCH. Integration role is identical: isolate loader/serializer behavior.

## `sources/llvm-project/clang/test/PCH/pr170421.cpp`
Purpose: regression test for a prior PCH issue involving templates in an inline anonymous namespace and `-ftime-trace`. `g(T)`, `f(T)`, and a later call `f(x)` in the second phase check that deserialization plus time-trace instrumentation does not mis-handle the namespace/template setup. Risk is post-load instrumentation touching unstable AST nodes.

## `sources/llvm-project/clang/test/PCH/pr18806.cpp`
Purpose: regression for an old `ASTContext::getSubstTemplateTypeParmType` assert. It uses alias template `Id`, nested templates with defaulted dependent parameters (`decltype(Y())`, `Id<decltype(B())>`), and instantiates `Class2<char> test` only in the use phase. Integration role is safe dependent-type substitution after PCH load.

## `sources/llvm-project/clang/test/PCH/pr27445.cpp`
Purpose: ABI layout regression for a class forward-declared before definition under Windows/MSVC semantics and loaded from PCH. The source depends on `Inputs/pr27445.h` for `Info`; `FileCheck` asserts `%class.A = type { ptr, i32 }`, confirming member layout and hidden operator member handling. Risk is altered record layout after PCH deserialization.

## `sources/llvm-project/clang/test/PCH/pr4489.c`
Purpose: historical crash-regression bundle covering assorted constructs that once broke PCH use. It combines switch scopes, `fprintf` calls with local `extern` declarations, zero-initialized arrays, and missing returns; the test only requires that building a header PCH from this source and then compiling an empty C file works. Integration role is robustness, not a specific semantic property.

## `sources/llvm-project/clang/test/PCH/pr76443.cpp`
Purpose: regression for very large parameter-pack / array-reference template instantiation inside a PCH build. The split-file `header.h` defines `stringData(const char (&...x)[Nx])` and calls it with a long list of string literals in a global initializer. Risk is serialization or recursion limits on large template argument packs.

## `sources/llvm-project/clang/test/PCH/pragma-comment.c`
Purpose: verifies that MSVC `#pragma comment(lib, "foo.lib")` serialized in a PCH still affects the later compilation unit’s LLVM/module metadata. The `HEADER` split ensures the pragma lives only in the PCH and the second phase only checks for `/DEFAULTLIB:foo.lib`. Integration role is pragma side effects surviving PCH.

## `sources/llvm-project/clang/test/PCH/pragma-detect_mismatch.c`
Purpose: same pattern as `pragma-comment.c`, but for `#pragma detect_mismatch("FruitKind", "Jaboticaba")`. The check string `/FAILIFMISMATCH:"FruitKind=Jaboticaba"` proves the pragma’s linker option survives PCH load. Risk is pragma state being dropped because it has no immediate AST declaration anchor.

## `sources/llvm-project/clang/test/PCH/pragma-diag-push-pop-across-pch.c`
Purpose: ensures a `#pragma clang diagnostic push` from a PCH can be balanced by `pop` in the main source file. The only code is a top-level `#pragma clang diagnostic pop` and trivial `main()`, so success means the push stack carried across AST-file boundaries. Risk is diagnostic-state stack underflow or reset at PCH load.

## `sources/llvm-project/clang/test/PCH/pragma-diag-section.cpp`
Purpose: checks that diagnostic state around a template body is serialized with the template, not reapplied globally. `TS1::m()` is defined inside a pushed/ignored `-Wuninitialized` region, while `TS2::m()` is not; later instantiation should warn only for `TS2`. Integration role is scoped warning mapping inside deserialized templates.

## `sources/llvm-project/clang/test/PCH/pragma-diag.c`
Purpose: simple diagnostic-state persistence test. The PCH phase sets `#pragma clang diagnostic ignored "-Wtautological-compare"`, and the use phase contains `int b = a==a;`, which should remain warning-free. Risk is pragma mappings not surviving PCH load.

## `sources/llvm-project/clang/test/PCH/pragma-floatcontrol.c`
Purpose: extensive state-machine test for `#pragma float_control` across PCH build/use. It covers `except/on`, push/pop behavior, interaction with strict FP options, and LLVM IR expectations for constrained intrinsics / fused operations; the macros `SET`, `PUSH`, and `PUSH_POP` select subcases. Integration role is serialized floating-point control stack and codegen flags.

## `sources/llvm-project/clang/test/PCH/pragma-loop.cpp`
Purpose: AST-print round-trip test for loop pragmas through PCH. It covers `#pragma clang loop` variants, `#pragma unroll`, `#pragma nounroll`, template-dependent pragma arguments, and OpenMP `loop bind(...)` forms inside methods `run1`–`run10`. Risk is pragma annotation loss or canonicalization changes during serialization.

## `sources/llvm-project/clang/test/PCH/pragma-ms_struct.cpp`
Purpose: verifies persistence of `#pragma ms_struct on` across PCH boundaries on Darwin/i386. The key effect is checked via `static_assert(sizeof(SOffH) == 4, sizeof(SOnH) == 8, sizeof(SOnC) == 8)`, proving the pragma from the PCH still affects later struct layout. Integration role is layout-affecting pragma state.

## `sources/llvm-project/clang/test/PCH/pragma-once.c`
Purpose: confirms `#pragma once` semantics still suppress duplicate inclusion when the guarded header comes from a PCH. The source includes `Inputs/pragma-once.h` twice and should compile cleanly. Risk is the once-guard cache not recognizing a header already represented by a PCH.

## `sources/llvm-project/clang/test/PCH/pragma-optimize.c`
Purpose: checks that `#pragma clang optimize off` stored in a PCH still marks later functions as `optnone`/`noinline`. The second phase defines `f()` and `FileCheck` inspects emitted LLVM attributes. Integration role is pragma-driven codegen attribute propagation across AST-file boundaries.

## `sources/llvm-project/clang/test/PCH/pragma-pack.c`
Purpose: stateful regression suite for `#pragma pack` under multiple push/pop/reset scenarios when the initial state comes from a PCH. The macros `SET`, `RESET`, `PUSH`, `PUSH_POP`, and `PUSH_POP_LABEL` drive stack manipulations, and `#pragma pack(show)` warnings assert the active alignment value. Risk is mis-serialized alignment stacks or labeled-pop behavior.

## `sources/llvm-project/clang/test/PCH/pragma-pointers_to_members.cpp`
Purpose: verifies MSVC `#pragma pointers_to_members` affects pointer-to-member sizes consistently through PCH use. `S0`, `S1`, and `S2` are incomplete types used only in `static_assert(sizeof(int S::*) == ...)`, making layout policy the whole test. Integration role is target/MS extension ABI state serialization.

## `sources/llvm-project/clang/test/PCH/pragma-redefine-extname.c`
Purpose: tests that `#pragma redefine_extname` entries from a header PCH affect later function definitions and do so deterministically. The source defines `undecfunc2()` calling `undecfunc1()` and checks the emitted symbol names, while also ensuring a `static` function gets a warning because the pragma only applies to external C declarations. Risk is dropping pragma mappings or non-deterministic serialization order.

## `sources/llvm-project/clang/test/PCH/pragma-redefine-extname.h`
Configuration header containing many `#pragma redefine_extname` directives, starting with `undecfunc1/2/3` and then a long sequence of `undeffuncN`. Its main role is to populate serialization tables deeply enough to test determinism across repeated PCH builds. Study note: there is no executable code here, only pragma state.

## `sources/llvm-project/clang/test/PCH/pragma-weak-functional.c`
Purpose: checks functional `#pragma weak alias = target` behavior survives PCH loading and produces correct LLVM aliases. The header establishes multiple alias chains for `undecfunc`; the source defines `undecfunc()` and declares `undecfunc_alias1`, then expects warnings that some aliases always resolve to the concrete definition. Integration role is serialized weak-alias pragma state.

## `sources/llvm-project/clang/test/PCH/pragma-weak-functional.h`
Helper header with four `#pragma weak` functional aliases among `undecfunc_alias{1..4}` and `undecfunc`. It is intentionally small but covers alias-to-alias and alias-to-target cases. Risk area is alias graph handling after PCH load.

## `sources/llvm-project/clang/test/PCH/pragma-weak.c`
Purpose: basic `#pragma weak` object-symbol test with and without PCH. The header marks `weakvar` and undeclared `undeclaredvar` as weak; the source defines `weakvar` and expects a warning for the never-declared symbol plus LLVM IR marking `weakvar` as weak. Integration role is pragma-driven symbol linkage persistence.

## `sources/llvm-project/clang/test/PCH/pragma-weak.h`
Helper header containing `#pragma weak weakvar` and `#pragma weak undeclaredvar`. It exists solely to preload weak-symbol directives into a PCH. Study note: whitespace gaps are irrelevant semantically here.

## `sources/llvm-project/clang/test/PCH/preamble-modules.cpp`
Purpose: checks that modules imported during the preamble/PCH portion remain visible in the main-file portion after PCH load. The preamble includes `Inputs/modules/Foo.h`, and the main section declares `MyType foo;`. Integration role is visibility handoff between preamble serialization and module state.

## `sources/llvm-project/clang/test/PCH/preamble.c`
Purpose: validates `-preamble-bytes` skipping with an included PCH. A conflicting declaration `float f(int);` appears before the code region that uses macro `FOO(x)`; the test relies on the preamble skip so that this apparent conflict is never parsed in the use phase. Risk is incorrect byte-offset skipping when a PCH is involved.

## `sources/llvm-project/clang/test/PCH/race-condition.cpp`
Purpose: regression for using error-containing PCHs (`-fallow-pch-with-compiler-errors`) and reloading them without cross-module ODR confusion. It intentionally includes missing `bad_include.h`, defines three constrained `midpoint` overload templates in an inline namespace, and later expects “different definitions in different modules” errors plus a missing-name error. Risk is inconsistent AST import state after a failed/partial PCH build.

## `sources/llvm-project/clang/test/PCH/rdar10830559.cpp`
Purpose: ObjC/C++-style nested friend/type visibility regression, though the file is pure C++. It defines template `Templated<T>::s`, nested private classes inside `Foo::Bar`, and a friend declaration naming `Templated<Bar::BarImpl>::s`. Integration role is that PCH should preserve access, nested-type identity, and friend resolution without codegen work.

## `sources/llvm-project/clang/test/PCH/rdar8852495.c`
Purpose: distinguishes pragma-derived diagnostic mappings from command-line diagnostic flags across PCH. The PCH build enables `-Wsign-compare` but also stores `#pragma clang diagnostic ignored "-Wtautological-compare"`; the use phase disables sign-compare on the command line and expects both comparisons to stay warning-free for the right reasons. Risk is incorrectly serializing command-line warning state as if it were pragma state.

## `sources/llvm-project/clang/test/PCH/reinclude.cpp`
Purpose: tests chained PCH creation where the second header is built while the first header/PCH is already included, then consumed. The only source code `int q2 = A::y;` relies on namespace `A` coming from `reinclude1.h` and not being broken by `reinclude2.h` or double inclusion. Risk is duplicate declarations or macro conflicts across nested PCH includes.

## `sources/llvm-project/clang/test/PCH/reinclude1.h`
Header defines namespace `A` with `x` and `y`, plus a variable `foo` and a self-mapping macro `#define foo foo`. The self-macro is a useful stressor for serialization of harmless but odd macro definitions. Integration role is providing state for the reinclude test.

## `sources/llvm-project/clang/test/PCH/reinclude2.h`
Small header defining `int q1 = A::x;`, depending on `A` from `reinclude1.h`. Its role is to ensure a second PCH can safely rely on declarations from a first included PCH. Risk is name lookup into already-serialized state failing during second PCH build.

## `sources/llvm-project/clang/test/PCH/reloc.c`
Purpose: tests relocatable PCH support on Darwin sysroot-style headers. It builds a relocatable PCH from `Inputs/libroot/usr/include/reloc.h`, reuses it with and without matching `-isysroot`, checks source-level redefinition diagnostics, and inspects bitcode records to ensure stored paths are relative (`usr/include/...`). Integration role is portable path remapping for serialized inputs.

## `sources/llvm-project/clang/test/PCH/remap-file-from-pch.cpp`
Purpose: validates diagnostics when a file that contributed to a PCH is later overridden via `-remap-file`. The source expects a note that `remap-file-from-pch.cpp.h` from the precompiled header has been overridden, and then `zool` should still be undeclared because the remap cannot retroactively alter the PCH content. Risk is silently mixing remapped text with stale serialized AST state.

## `sources/llvm-project/clang/test/PCH/remap-file-from-pch.cpp.h`
Original header used to build the PCH, containing only `#define STR "nexus"`. It supplies the macro value the main source uses successfully. Integration role is baseline content for remap override diagnostics.

## `sources/llvm-project/clang/test/PCH/remap-file-from-pch.cpp.remap.h`
Remapped alternative header with the same `STR` macro spelling but an added `int zool;`. The companion test proves this added declaration does not become visible through an already-built PCH. Study note: it exists to demonstrate override detection, not successful substitution.

## `sources/llvm-project/clang/test/PCH/riscv-rvv-vectors.c`
Purpose: target-specific test that RISC-V vector builtin types and intrinsics can come from a PCH or C++20 header units. Split-file inputs include `<riscv_vector.h>` and a simple `__riscv_vadd_vv_u64m4` wrapper; the module half ensures the same type `vuint64m4_t` works through imported header units. Integration role is target builtin type/import serialization for RVV.

## `sources/llvm-project/clang/test/PCH/selector-warning.h`
Helper Objective-C implementation designed to emit selector warnings only once per unimplemented selector spelling. `Foo::foo` assigns multiple `@selector(...)` forms, with expected warnings on `ok`, `NotOK`, `clNotOk`, and `instNotOk`. Integration role is selector table serialization and duplicate-warning suppression.

## `sources/llvm-project/clang/test/PCH/single-token-macro.c`
Purpose: regression for macros whose replacement list is a single token, specifically `__stdcall` after local undef/redef. `STDCALL` aliases `__stdcall`, declares `Foo`, and the use phase defines it; success shows macro tokens and calling-convention spelling survive PCH. Risk is token-preservation bugs for special predefined-like identifiers.

## `sources/llvm-project/clang/test/PCH/source-manager-stack.c`
Purpose: compares include-stack diagnostics with and without a prefix-header PCH to ensure the source manager presents equivalent note stacks. It intentionally causes `float x;` vs included `int x;` conflict and diffs stderr outputs. The file is marked `XFAIL`, so it documents a known source-manager/PCH mismatch risk.

## `sources/llvm-project/clang/test/PCH/specialization-after-instantiation.cpp`
Purpose: checks that explicit specialization after an implicit instantiation is still diagnosed when the primary template came from PCH. `bar(A<double>*)` forces `A<double>::foo()`, and the `BODY` phase then defines a specialization that should be rejected as too late. Integration role is template instantiation bookkeeping through PCH boundaries.

## `sources/llvm-project/clang/test/PCH/stmt-attrs.cpp`
Purpose: AST-print regression for statement attributes on a `NullStmt` serialized through PCH. `test(int)` uses two `[[clang::fallthrough]]` attributes on a single null statement in a `switch`; the consumer calls `test(1)`, and `FileCheck` expects both attributes preserved. Risk is attribute coalescing or loss on non-declaration statements.

## `sources/llvm-project/clang/test/PCH/stmt-openmp_structured_block-bit.cpp`
Purpose: ensures OpenMP structured-block bookkeeping bits survive PCH deserialization. The source contains `#pragma omp parallel` followed by a null statement; the AST dump checks the exact `OMPParallelDirective` / `CapturedStmt` structure and implicitly that no stray `openmp_structured_block` bit is emitted. Integration role is serialized statement flags in OpenMP AST nodes.

## `sources/llvm-project/clang/test/PCH/stmts.c`
Consumer for `stmts.h`, used to ensure rich statement bodies can be deserialized and code-generated from PCH. It calls `f0`, `f1`, `what_is_my_name`, `computed_goto`, and `weird_max`, which together cover GNU computed goto, VLAs, statement expressions, `__func__`, and ordinary control flow. Risk is statement-body corruption post-PCH.

## `sources/llvm-project/clang/test/PCH/stmts.h`
Purpose: dense statement-coverage header containing functions with null statements, if/switch/while/do/for/goto, labels, VLA declarations, `__func__`, computed goto, and GNU statement expressions via `maxint`. It is effectively a mini AST corpus for statement serialization. Integration role is broad PCH statement-body fidelity.

## `sources/llvm-project/clang/test/PCH/struct.c`
Purpose: consumer for `struct.h` covering record fields, anonymous unions, forward declarations, nested structs, and bit-field restrictions. It accesses `Point::x`, conditional union members through `fun`, forward-declared `Fun2`, and intentionally errors on taking the address of bit-field `fun->is_ptr`. Risk is record layout/member lookup discrepancies after PCH load.

## `sources/llvm-project/clang/test/PCH/struct.h`
Helper header defining `Point`, `Point2`, `Fun` with a bit-field plus anonymous union, forward-declared global pointers `fun`/`fun2`, and `S` containing nested struct `Nested`. It is a compact record-layout/state testbed. Integration role is to preload struct/union metadata into the PCH.

## `sources/llvm-project/clang/test/PCH/suspicious-pragma-pack.c`
Purpose: verifies that an unterminated `#pragma pack(push, ...)` stored in a PCH still yields the end-of-file warning when the file is consumed. The first phase pushes pack state; the second phase changes pack without popping, and the diagnostic references the original push location. Integration role is pack-stack lifetime across PCH.

## `sources/llvm-project/clang/test/PCH/target-options.c`
Purpose: confirms that a PCH built for one target triple is rejected for an incompatible target. It includes `target-options.h`, then tries to use the PCH under FreeBSD instead of Darwin and expects an error mentioning the target. Integration role is target-option compatibility gating.

## `sources/llvm-project/clang/test/PCH/target-options.h`
Tiny header containing `enum { apple_cc = __APPLE_CC__ };`, which forces target-dependent preprocessing content into the PCH. Its role is to make target mismatch meaningful, not empty metadata-only. Study note: macro expansion here is the visible target-sensitive payload.

## `sources/llvm-project/clang/test/PCH/tentative-defs.c`
Purpose: checks that tentative definitions serialized in a PCH don’t get emitted twice on use. It depends on `tentative-defs.h` defining `variable` and `incomplete_array[]`, then inspects emitted LLVM IR to ensure each common symbol appears once. Integration role is linkage/emission deduplication for tentative defs.

## `sources/llvm-project/clang/test/PCH/tentative-defs.h`
Header with tentative definitions `int variable;` and `int incomplete_array[];`. This is pure data-definition state for the companion emission test. Risk is multiple-emission after deserialization.

## `sources/llvm-project/clang/test/PCH/thread-local.cpp`
Purpose: tests mismatched thread-local storage qualifiers across PCH use. The header phase declares `a` as `thread_local`, `b` as `_Thread_local`, and `c` as non-thread-local; the use phase redeclares them with incompatible storage-duration forms and expects specific diagnostics. Integration role is TLS specifier semantic equivalence/inequivalence after serialization.

## `sources/llvm-project/clang/test/PCH/thread-safety-attrs.cpp`
Purpose: large thread-safety analysis regression ensuring capability/guard attributes survive PCH and still drive the static analyzer. The header phase defines macros for many attributes, lock classes (`Mutex`, scoped locks), guarded globals, and wrappers; the use phase exercises good and bad locking paths with many expected warnings/notes. Integration role is attribute-rich C++ AST deserialization for flow-sensitive analysis.

## `sources/llvm-project/clang/test/PCH/type-aware-destroying-new-and-delete-pch.cpp`
Purpose: codegen regression for type-aware destroying new/delete behavior when class/operator definitions come from a PCH. It depends on `Inputs/type_aware_destroying_new_delete.h`, calls an in-PCH helper, then allocates/deletes `A` through `E` in the TU. Risk is wrong delete overload selection or missed special semantics after PCH load.

## `sources/llvm-project/clang/test/PCH/type_pack_element.cpp`
Purpose: smoke-test `__type_pack_element` serialization through PCH. `TypePackElement<i, T...>` is aliased and used to initialize `X<0>`, `X<1>`, and `X<2>` objects in `fn1`. Integration role is builtin type-pack introspection support in serialized ASTs.

## `sources/llvm-project/clang/test/PCH/types.c`
Consumer for `types.h`, checking many typedef forms after PCH load: address-space-qualified ints, complex, atomic, pointer and block-pointer types, arrays, vectors, function types, typedef chains, and `typeof`. The deliberate errors (`ASInt *` from plain `int`, `typeof_17` from struct literal) prove semantic type identity is preserved. Integration role is comprehensive type-node deserialization.

## `sources/llvm-project/clang/test/PCH/types.h`
Purpose: typedef corpus for the companion type test. It defines qualified, complex, atomic, pointer, block, array, vector, function, and `typeof`-based aliases plus a forward-defined struct and enum to cover many type forms. Risk is any type-category-specific serialization gap.

## `sources/llvm-project/clang/test/PCH/typo.cpp`
Purpose: ensures typo-correction suggestions still work when the candidate declarations live in a PCH. It depends on `Inputs/typo.hpp`; misspellings `adjacent_list` and `Function` should suggest `boost::graph::adjacency_list` and `boost::function`. Integration role is name lookup and typo candidate collection over deserialized declarations.

## `sources/llvm-project/clang/test/PCH/typo2.cpp`
Purpose: smaller typo-correction regression where a struct declaration `Test` exists in the PCH and the use phase refers to `::Yest`. The expected suggestion proves typo correction still consults PCH-loaded types. Risk is incomplete typo candidate indexing.

## `sources/llvm-project/clang/test/PCH/typo3.cpp`
Purpose: negative regression ensuring unresolved typo expressions in default member initializers are diagnosed before PCH serialization rather than causing later crashes. `int y = bar;` inside `struct S` should fail while building the PCH. Integration role is pre-serialization validation of typo-correctable expressions.

## `sources/llvm-project/clang/test/PCH/undefined-internal.c`
Purpose: checks that a static function declared in the PCH but never defined is still diagnosed when used, even though another static (`g`) is defined later in the consuming source. `h()` calls both `f()` and `g()`, so only `f` should get the undefined-internal-linkage warning/note. Risk is stale or dropped “used but undefined” bookkeeping.

## `sources/llvm-project/clang/test/PCH/unsafe-buffer-usage-pragma-pch-complex.cpp`
Purpose: tests `#pragma clang unsafe_buffer_usage begin/end` behavior across nested textual includes and stacked PCHs. The split inputs place unsafe accesses both inside and outside opt-out regions in `textual_1.h`, `textual_2.h`, `pch_1.h`, and `pch_2.h`; the final TU expects warnings only for the non-suppressed lines. Integration role is cross-file diagnostic suppression state through serialized AST boundaries.

## `sources/llvm-project/clang/test/PCH/unsafe-buffer-usage-pragma-pch-cross-files-2.cpp`
Purpose: verifies an unsafe-buffer opt-out region can span from a PCH-provided header into a textually included second header, ending there. `foo()` in `header.h` should warn, while `bar()` in `header-2.h` is suppressed because it sits within the cross-file region. Risk is region state resetting at file boundaries after PCH load.

## `sources/llvm-project/clang/test/PCH/unsafe-buffer-usage-pragma-pch-cross-files.cpp`
Purpose: similar cross-file unsafe-buffer suppression test, but the begin and end pragmas both surround the textual include inside the header/PCH itself. `foo()` warns, `bar()` in `header-2.h` is suppressed. Integration role is preserving pragma-region nesting around includes during serialization.

## `sources/llvm-project/clang/test/PCH/uses-seh.cpp`
Purpose: ensures Microsoft SEH constructs work when the code defining them lives in a PCH. The inline `f()` contains `__try` / `__except(shouldCatch())`, initializes global `x = f()`, and `FileCheck` verifies both the function and filter helper are emitted. Risk is SEH AST/codegen nodes not round-tripping through PCH.

## `sources/llvm-project/clang/test/PCH/uuidof.cpp`
Purpose: smoke-test `__uuidof(0)` through a PCH with MS extensions enabled. The header phase defines `_GUID` and binds a global reference `x` to `__uuidof(0)`; IR should contain the all-zero GUID symbol. Integration role is MS extension builtin constant emission after deserialization.

## `sources/llvm-project/clang/test/PCH/va_arg.c`
Purpose: checks that builtin varargs types and `__builtin_va_arg` logic loaded from a PCH still type-check and codegen in C mode. It depends on `va_arg.h`, then calls helper functions `f` and `h` with callbacks `g0` / `i0`. Integration role is builtin vararg state, including MS ABI varargs, surviving PCH.

## `sources/llvm-project/clang/test/PCH/va_arg.cpp`
Purpose: C++-mode companion for varargs builtins, depending on `Inputs/va_arg.h`. It defines wrappers around `vsnprintf` and MS-ABI `wvsprintfA`, using `va_list` and `__ms_va_list` from the PCH-provided header. Risk is C++ PCH deserialization of builtin varargs typedefs and calling-convention-specific list types.

## `sources/llvm-project/clang/test/PCH/va_arg.h`
Helper header defining `va_list` / `__ms_va_list` via builtins and two variadic helpers `f` and `h` that consume an `int` argument with `__builtin_va_arg`. It is the semantic payload for both C and C++ varargs PCH tests. Integration role is builtin-type and expression serialization.

## `sources/llvm-project/clang/test/PCH/variables.c`
Purpose: broad symbol/macro regression for variables, redefinitions, token pasting, and `__COUNTER__` across PCH load. The header phase declares `x`, `ip`, defines `z`, `z2`, macros like `MAKE_HAPPY`, `FUNCLIKE_MACRO`, and `UNIQUE`; the use phase triggers type/redefinition errors and checks that `UNIQUE(a)` continues incrementing (`a2`). Risk is macro state or counter state resetting incorrectly.

## `sources/llvm-project/clang/test/PCH/variables.h`
Companion header mirroring the same declarations/macros used in `variables.c`, and even includes a self-test run line to build `variables.h.pch`. The important parts are `MAKE_HAPPY`, `A_MACRO_IN_THE_PCH`, `FUNCLIKE_MACRO`, and the `UNIQUE` macro pipeline using `__COUNTER__`. Integration role is stable macro/value state in a standalone header PCH.

## `sources/llvm-project/clang/test/PCH/working-directory.cpp`
Purpose: checks that paths recorded in diagnostics and template instantiations still resolve correctly when the PCH was built with `-working-directory`. The use phase instantiates `A<char>` from `working-directory.h` and expects any warning machinery to locate the original header path correctly. Risk is stored relative-path context becoming invalid after deserialization.

## `sources/llvm-project/clang/test/PCH/working-directory.h`
Minimal wrapper header including `<Inputs/working-directory-1.h>`. Its role is to ensure include lookup and recorded working-directory context are exercised, not to define local semantics. Study note: path handling is the real subject here.

## `sources/llvm-project/clang/test/Parser/CompoundStmtScope.c`
Purpose: parser/sema regression for block scope of typedefs. `typedef float X;` lives inside an inner compound statement, and `X Y;` afterward must error as undeclared. Integration role is correct teardown of declaration scopes.

## `sources/llvm-project/clang/test/Parser/DelayedTemplateParsing.cpp`
Purpose: extensive coverage for Microsoft delayed template parsing. It mixes late-parsed template members, duplicate definitions, friend functions, deleted templates, dependent nested templates, constexpr instantiations, `diagnose_if`, and several historical PR regressions. Integration role is parser/sema behavior when template bodies are postponed under `-fdelayed-template-parsing`; risk is deferred diagnostics being lost or misattributed.

## `sources/llvm-project/clang/test/Parser/Inputs/cuda.h`
Purpose: minimal CUDA/HIP support header for parser tests. It defines target attributes, `dim3`, CUDA/HIP launch declarations, and host/device placement-new overloads, with `__HIP__` selecting the alternate API surface. Integration role is giving parser tests enough CUDA syntax context without pulling full SDK headers.

## `sources/llvm-project/clang/test/Parser/MicrosoftExtensions.c`
Purpose: C-mode parser coverage for a wide range of Microsoft extensions. It exercises calling conventions, `__declspec`, pointer qualifiers (`__ptr32`, `__sptr`, `__w64`), SAL-style attributes, `__noop`/`__assume`/`__debugbreak`, `_alignof`, charify `#@`, alignment before record keys, and scope rules in switch statements. Integration role is syntax acceptance/rejection and diagnostic quality under `-fms-extensions`.

## `sources/llvm-project/clang/test/Parser/MicrosoftExtensions.cpp`
Purpose: large C++ parser/sema suite for Microsoft extensions and compatibility behaviors. Coverage includes ATL attributes, `__uuidof` and `uuid` attributes, delayed template parsing interactions, `__interface`, `__identifier`, explicit constructor calls, property syntax, pointer qualifiers, `__assume`, enum-base ambiguities, and many expected warnings/errors. Integration role is high-surface-area MSVC compatibility; risk is regressions in ambiguous syntax handling.

## `sources/llvm-project/clang/test/Parser/MicrosoftExtensionsInlineAsm.c`
Purpose: confirms MS-style inline assembly blocks parse in C mode on x86 targets. The body uses `__asm { ... }` inside a `__forceinline` function implementing `InterlockedBitTestAndSet`. Integration role is parser acceptance of Intel/MS asm block syntax.

## `sources/llvm-project/clang/test/Parser/PR11000.cpp`
Purpose: crash regression for malformed template/class syntax (`class tuple<>` with an unterminated member declaration). The file only checks Clang emits six errors instead of crashing. Integration role is parser recovery on broken template syntax.

## `sources/llvm-project/clang/test/Parser/PR21872.cpp`
Purpose: another crash/regression case using an excessively nested parenthesized initializer followed by `int f;`. The actual assertion is “do not crash on pathological expression nesting / incomplete syntax”. Risk area is parser recursion and recovery.

## `sources/llvm-project/clang/test/Parser/access-spec-attrs.cpp`
Purpose: validates which attributes are permitted on C++ access specifiers. `public __attribute__((unavailable)):` must error, while `private __attribute__((annotate("foobar"))):` is accepted; an empty `annotate()` also errors. Integration role is attribute-placement grammar enforcement.

## `sources/llvm-project/clang/test/Parser/altivec-bool-128.c`
Purpose: target-gated parser diagnostics for `vector bool __int128` forms in C. It enumerates many spelling variants and expects errors about requiring VSX/POWER10 support and rejecting signed/unsigned with `__vector bool`. Integration role is target-feature-sensitive type parsing.

## `sources/llvm-project/clang/test/Parser/altivec-csk-bool.c`
Purpose: checks that in AltiVec mode, `bool`, `true`, and `false` remain usable as identifiers or macro names in C because they are context-sensitive here. It typedefs an enum named `bool` and defines macros `true` / `false`. Integration role is lexing/parser keyword classification under AltiVec extensions.

## `sources/llvm-project/clang/test/Parser/altivec-non-type-vector.c`
Purpose: confirms `vector` remains context-sensitive in declarations and does not block a function named `vector`. `int vector(void);` coexists with `vector unsigned int v = {0};` inside `test`. Integration role is disambiguation between identifiers and AltiVec type introducers.

## `sources/llvm-project/clang/test/Parser/altivec-template-vector.cpp`
Purpose: C++ companion for `vector` contextual parsing. A template class named `vector` coexists with `vector int v = {0};` and `vector<int> vi = {0};`, proving the parser distinguishes the AltiVec keyword form from template-id usage. Risk is contextual keyword ambiguity.

## `sources/llvm-project/clang/test/Parser/altivec-typedef-vector.c`
Purpose: C-mode variant showing a typedef named `vector` can coexist with AltiVec `vector unsigned int` syntax. It stresses the contextual-keyword rule similarly to the prior file. Integration role is lexical disambiguation.

## `sources/llvm-project/clang/test/Parser/altivec-zvector-bool.c`
Purpose: validates accepted `__vector bool` / `__vector _Bool` element-type spellings across Power AltiVec and s390 zvector modes. Unlike the error-focused files, this one is pure acceptance coverage. Integration role is shared vector keyword/type parsing across target families.

## `sources/llvm-project/clang/test/Parser/altivec.c`
Purpose: comprehensive C-mode AltiVec parser/sema suite. It covers accepted vector types, deprecated/error cases for `long`, VSX-gated `double` / `long long`, invalid `_Complex` / `long double` / `vector bool` combinations, casts between GCC and AltiVec vectors, and vector comparison semantics. Integration role is target-feature-aware vector type grammar and diagnostics.

## `sources/llvm-project/clang/test/Parser/annotation-token-in-lexed-body.cpp`
Purpose: crash regression for pragmas appearing while recovering inside a lexed function body. The intentionally unterminated `struct S` / `void f()` is followed by `#pragma pack()`, and Clang should emit recovery diagnostics rather than mis-handle annotation tokens. Risk is parser state corruption between lexed bodies and pragma parsing.

## `sources/llvm-project/clang/test/Parser/argument_qualified.c`
Purpose: trivial sanity test that qualified parameter types like `const float x` parse correctly. There are no expected diagnostics; the function body just returns `1`. Integration role is minimal parser coverage.

## `sources/llvm-project/clang/test/Parser/argument_redef.c`
Purpose: checks redeclaration diagnostics for function parameters shadowed in the same scope. `void foo(int A) { int A; }` should diagnose redefinition and note the parameter. Integration role is local-scope name collision handling.

## `sources/llvm-project/clang/test/Parser/argument_scope.c`
Purpose: ensures a parameter name can shadow a typedef name in function scope. `typedef struct foo foo;` is followed by `void blah(int foo)`, and assignments to `foo` should work. Integration role is C identifier namespace/scope handling.

## `sources/llvm-project/clang/test/Parser/arm-windows-calling-convention-handling.c`
Purpose: parser/ABI acceptance test that ARM Windows targets accept `__cdecl` and `__stdcall` spellings without diagnostics. The bodies are trivial arithmetic to keep the focus on declarations. Integration role is target-specific calling-convention parsing.

## `sources/llvm-project/clang/test/Parser/asm-constraints-pr7869.c`
Purpose: regression for inline asm operand parsing with many symbolic constraints and mixed alternatives. Functions `f1`–`f4` stress repeated named operands, `+r`, `+r,m`, matching constraints like `"[a]"`, and large operand counts. Integration role is GNU asm parser scalability and symbolic operand matching.

## `sources/llvm-project/clang/test/Parser/asm-goto.c`
Purpose: C-mode coverage for GNU `asm goto`, including named operands, multiple labels, outputs, and a matrix of malformed cases. It also probes feature macros `gnu_asm`, `gnu_asm_goto_with_outputs`, and `_full`. Integration role is parser correctness and diagnostics for control-flow-affecting inline asm.

## `sources/llvm-project/clang/test/Parser/asm-goto.cpp`
Purpose: C++ version of the `asm goto` parser tests, mirroring the C cases under `-std=c++11`. It verifies identical acceptance and recovery behavior in C++ parsing mode. Risk is divergence between C and C++ asm grammar handling.

## `sources/llvm-project/clang/test/Parser/asm-qualifiers.c`
Purpose: validates qualifier parsing for GNU `asm`: `volatile`, `inline`, and `goto`, including all permutations, duplicates, underscore-spelled forms, and rejection of meaningless global uses. The file is entirely about grammar and diagnostics, not codegen. Integration role is robust asm qualifier parsing.

## `sources/llvm-project/clang/test/Parser/asm.c`
Purpose: baseline GNU asm parser regression file with empty clobber lists, invalid string literals, attribute application to asm statements, top-level asm syntax, and unterminated string recovery. It also checks that `__has_extension(gnu_asm)` is enabled by default. Risk is parser crashes on malformed asm forms.

## `sources/llvm-project/clang/test/Parser/asm.cpp`
Purpose: C++ parser coverage for asm labels, including rejection of wide/unicode/user-defined string literals and acceptance of constexpr-string-like wrappers in statement asm only. The `string_view` type supports tests for the newer `gnu_asm_constexpr_strings` extension. Integration role is C++-specific asm operand/string parsing.

## `sources/llvm-project/clang/test/Parser/atomic.c`
Purpose: parser/sema matrix for C11 `_Atomic` in both keyword and type-specifier forms. It covers duplicate specifiers, illegal qualified/function/array applications, interaction with address spaces and vector types, and placement in odd contexts. Integration role is enforcing `_Atomic` grammar and type restrictions across C11/C99 modes.

## `sources/llvm-project/clang/test/Parser/attr-availability-xcore.c`
Purpose: target-specific check that availability attribute message strings diagnose encoding prefixes even when `wchar_t` is 1 byte on XCore. It reuses the same `L"..."` and mixed-string cases as the generic test. Integration role is diagnostic portability across unusual targets.

## `sources/llvm-project/clang/test/Parser/attr-availability.c`
Purpose: parser/sema coverage for the GNU `availability` attribute. It tests ordering and duplication of `introduced` / `deprecated` / `obsoleted` / `unavailable`, message string requirements and encoding-prefix warnings, and a restricted `environment=` parameter for non-C/C++ languages. Integration role is attribute argument parsing and consistency diagnostics.

## `sources/llvm-project/clang/test/Parser/attr-external-source-symbol-cxx11.cpp`
Purpose: minimal acceptance test for the C++11 spelling of `[[clang::external_source_symbol(... )]]`. The only declaration is `function()`. Integration role is attribute parsing in standard attribute syntax.

## `sources/llvm-project/clang/test/Parser/attr-order.cpp`
Purpose: checks legal and illegal orderings of C++11, GNU, and `__declspec` attributes around declarations. It covers classes, functions, templates, and `extern "C"` declarations, especially where a standard attribute list cannot appear. Integration role is parser placement rules for mixed attribute syntaxes.

## `sources/llvm-project/clang/test/Parser/attributes.c`
Purpose: broad GNU `__attribute__` parser test in C. It exercises empty attribute lists, attributes on declarators and parameters, malformed attribute arguments, attributes on function definitions in GCC-incompatible positions, free-standing decl-specifier attributes, and comma handling inside attribute lists. Integration role is core GNU attribute grammar and diagnostic quality.

## `sources/llvm-project/clang/test/Parser/backtrack-crash.cpp`
Purpose: crash regression for malformed leading `()(` syntax. The expected result is a simple `expected unqualified-id` diagnostic under pedantic mode. Integration role is tentative parsing/backtracking robustness.

## `sources/llvm-project/clang/test/Parser/backtrack-off-by-one.cpp`
Purpose: regression for an off-by-one assertion during tentative parsing around a class definition and annotated template-id `A<int>`. The malformed class `B : T A<int> {}` sequence should diagnose differently by language mode but must not crash. Integration role is token annotation + backtracking correctness.

## `sources/llvm-project/clang/test/Parser/bad-control.c`
Purpose: ensures `break` and `continue` misuse is diagnosed even inside GNU statement expressions and `for` init clauses. The file uses plain invalid statements plus nested `({ ... })` constructs. Integration role is control-flow statement context validation.

## `sources/llvm-project/clang/test/Parser/block-block-storageclass.c`
Purpose: acceptance test for `__block` storage in Blocks-enabled C. It declares `__block` variables, mutates them, and prints them; no diagnostics are expected. Integration role is parsing/storage semantics of block-captured variables.

## `sources/llvm-project/clang/test/Parser/block-pointer-decl.c`
Purpose: parser test for block pointer declarators in structs, parameters, locals, and inline block literals. `blockTaker` accepts a block argument and `main` builds one using `argc`. Integration role is correct parsing of block pointer types.

## `sources/llvm-project/clang/test/Parser/bracket-crash.cpp`
Purpose: crash regression for malformed `decltype` and anonymous-struct syntax, ending with an unterminated `decltype(`. The goal is error recovery without crashes at end-of-file. Integration role is parser resilience on broken bracketed constructs.

## `sources/llvm-project/clang/test/Parser/brackets.c`
Purpose: diagnostics and fix-it suite for misplaced array brackets in C declarations. It covers local vars, struct members, impossible declarators, pointer-to-array forms, and verifies parseable fix-it output exactly. Integration role is high-quality recovery and transformation suggestions for a common declaration mistake.

## `sources/llvm-project/clang/test/Parser/brackets.cpp`
Purpose: C++ analogue of the bracket-fixit suite, extended to references, qualified definitions, pointer-to-member declarators, static data members, operator declarations, constructors, and template specializations. Many cases also ensure the corrected type influences later type checking properly. Integration role is declaration grammar recovery and precise fix-its in C++.

## `sources/llvm-project/clang/test/Parser/builtin_classify_type.c`
Purpose: acceptance and misuse tests for `__builtin_classify_type`. It checks direct-call syntax, rejects indirect calls via `(*__builtin_classify_type)(a)`, and uses the builtin in static array bounds and ordinary expressions. Integration role is builtin-call parsing restrictions.

## `sources/llvm-project/clang/test/Parser/builtin_source_location.c`
Purpose: verifies zero-argument builtin source-location functions `__builtin_LINE`, `COLUMN`, `FUNCTION`, and `FILE` parse only with empty argument lists. The malformed calls with `42` or `double` should all error identically. Integration role is builtin parser arity enforcement.

## `sources/llvm-project/clang/test/Parser/builtin_types_compatible.c`
Purpose: tests `__builtin_types_compatible_p` and `__builtin_choose_expr` parsing/sema in C. It uses `typeof`, macro dispatch, struct-vs-scalar mismatches, constant-expression requirements, and GCC-compatibility static assertions around qualifiers and array types. Integration role is GNU builtin constant-expression semantics.

## `sources/llvm-project/clang/test/Parser/c-namespace.c`
Purpose: minimal C namespace test proving a struct tag and an ordinary identifier can share the same spelling. `struct XXX; int XXX;` inside a function should parse. Integration role is C’s separate tag and ordinary identifier namespaces.

## `sources/llvm-project/clang/test/Parser/c11-keywords.c`
Purpose: compatibility and extension-warning matrix for C11 keywords/features: `_Noreturn`, `_Thread_local`, `_Alignas`, `_Atomic`, `_Static_assert`, `_Generic`, and `_Alignof`. The code is otherwise trivial; the point is diagnostic mode differences across C11, C99, and C++. Integration role is standard-version gating.

## `sources/llvm-project/clang/test/Parser/c11-noreturn.c`
Purpose: precise parser/sema test for `_Noreturn` placement and misuse. It covers legal function specifier placement, illegal use on variables, typedefs, forward declarations, members, parameters, and `for` init declarations, plus a C99 extension check. Integration role is function-specifier grammar enforcement.

## `sources/llvm-project/clang/test/Parser/c1x-alignas.c`
Purpose: parser test for `_Alignas` in pre-C23 spelling. It covers accepted placements on objects, use with `_Alignof(int)`, and ignored use before a struct declaration. Integration role is C11 alignment-specifier grammar and diagnostics.

## `sources/llvm-project/clang/test/Parser/c1x-generic-selection.c`
Purpose: parser/sema coverage for `_Generic`, including missing punctuation and duplicate `default` associations. It also includes PR regressions using enum types and anonymous enums in associations. Integration role is C11 generic-selection syntax recovery.

## `sources/llvm-project/clang/test/Parser/c23-constexpr.c`
Purpose: early C23 parser/sema test for `constexpr` in C. It checks that `constexpr` is recognized with pre-C2x compatibility warnings, rejects use in array bounds and with `_Atomic`, and diagnoses combinations like `static constexpr` at file scope. Integration role is new-keyword rollout behavior.

## `sources/llvm-project/clang/test/Parser/c2x-alignas.c`
Purpose: C23 attribute-placement rules around `alignas` / `_Alignas`, standard attributes `[[...]]`, and GNU attributes. It deliberately mixes accepted and rejected orderings at file scope, member scope, and local scope. Integration role is parser rules for new attribute/declaration grammar intersections.

## `sources/llvm-project/clang/test/Parser/c2x-attribute-keywords.c`
Purpose: tests C2x keyword-style attributes for AArch64 SME (`__arm_streaming`, `__arm_inout("za")`) in many invalid placements. It applies them to enums, structs, unions, declarators, K&R functions, statements, labels, and malformed parenthesized spellings, mostly expecting specific diagnostics. Integration role is enforcing that these attribute keywords apply only to non-K&R function types.

## `sources/llvm-project/clang/test/Parser/c2x-attributes.c`
Purpose: general C2x standard-attribute grammar test. It covers attributes on enums/structs/unions, declarations, statements, labels, asm statements, vendor attributes, `using` namespaces, and many misplaced forms, plus string-literal diagnostics for unevaluated strings. Integration role is core C23 `[[...]]` parsing and placement rules.

## `sources/llvm-project/clang/test/Parser/c2x-auto.c`
Purpose: comprehensive parser/sema matrix for C23 `auto` type deduction vs legacy storage-class `auto`. It stresses invalid member uses, enum bases, function return/parameter types, casts, compound literals, `_Atomic(auto)`, qualifier combinations, and interactions with `constexpr` and `typeof`. Integration role is one of the main new C23 declaration grammar tests.

## `sources/llvm-project/clang/test/Parser/c2x-func-prototype.c`
Purpose: checks that identifier-list (K&R-style) function definitions are rejected in C23 but old empty-parameter-list declarations still parse appropriately. The file contrasts `ident_list(a)` with `void no_param_decl();` and `typedef void fn();`. Integration role is standard-evolution behavior for function declarators.

## `sources/llvm-project/clang/test/Parser/c2x-label.c`
Purpose: compatibility test for labels at the end of compound statements and switch statements, which become valid in C23. It expects extension warnings in C17 and pre-C2x compatibility warnings in C2x mode. Integration role is statement-grammar evolution.

## `sources/llvm-project/clang/test/Parser/c2x-typeof-ext-warns.c`
Purpose: diagnostic-mode test for `typeof` and `typeof_unqual` spellings across C2x, C11, GNU11, and pedantic modes. It distinguishes underscored conforming extensions (`__typeof__`, `__typeof_unqual__`) from plain keywords that only standardize in C23. Integration role is compatibility-warning policy.

## `sources/llvm-project/clang/test/Parser/c2x-typeof.c`
Purpose: direct parser/sema coverage for standardized `typeof` / `typeof_unqual` in C2x. It rejects expression forms without parentheses, accepts both expression and type forms with proper parentheses, and uses them in declarations, functions, structs, enum underlying types, nested forms, and a malformed block-looking construct. Integration role is final C23 grammar for `typeof`.

## `sources/llvm-project/clang/test/Parser/c99.c`
Purpose: standard-version coverage for `_Complex`, `_Imaginary`, and `_Bool` between C99, C89, and C++. It expects `_Imaginary` to remain unsupported even where recognized as an extension. Integration role is legacy C keyword gating.

## `sources/llvm-project/clang/test/Parser/captured-statements.c`
Purpose: parser test for `#pragma clang __debug captured`. One case includes extra trailing tokens and should warn; another omits the required following compound statement and should error. Integration role is pragma syntax and immediate-body expectations.

## `sources/llvm-project/clang/test/Parser/char-literal-printing.c`
Purpose: AST-printer test ensuring character and wide/Unicode character literals reprint with the correct escape spelling. It covers many escape sequences and C++11 `char16_t` / `char32_t` literals. Integration role is source regeneration fidelity from AST.

## `sources/llvm-project/clang/test/Parser/check_cast.c`
Purpose: sema test that casts involving structs are rejected in arithmetic/pointer contexts. `xxx = (struct foo)1;` and `i = (int)xxx;` should both diagnose misuse of struct types. Integration role is cast-type checking.

## `sources/llvm-project/clang/test/Parser/colon-colon-parentheses.cpp`
Purpose: crash/regression test for malformed uses of `::` followed by parentheses. It spans declarations, expressions, member pointers, global-scope operator forms, and historical PR cases, all expecting `expected unqualified-id` rather than crashes. Integration role is parser recovery around scope-resolution tokens.

## `sources/llvm-project/clang/test/Parser/completely-empty-header-file.h`
Intentionally empty header used elsewhere as a sentinel include. Its main value is proving Clang handles a truly empty header cleanly. No visible dependencies or semantics beyond existence.

## `sources/llvm-project/clang/test/Parser/compound-token-split.cpp`
Purpose: warning test for compound tokens whose opening/closing pieces come from different macro-expansion or whitespace contexts. It covers statement expressions `({ ... })`, attributes `[[...]]`, pointer-to-member `::*`, and use after `-frewrite-includes`. Integration role is lexer/preprocessor-origin tracking for token-pair diagnostics.

## `sources/llvm-project/clang/test/Parser/compound_literal.c`
Purpose: acceptance test for compound literals in C and C++ modes. It uses `(char []){"whatever"}` and `(char(*)){s}` to ensure parsing succeeds; the comment notes the C++ dangling lifetime concern but the parser test itself expects no diagnostics. Integration role is grammar coverage for compound literals across languages.

## `sources/llvm-project/clang/test/Parser/control-scope.c`
Purpose: scope/regression test showing enum definitions inside control expressions create names only within that scope. Reusing enumerator `a` in a later `sizeof(enum {a})` inside the same `if`/return sequence should trigger redefinition in C90 verify mode. Integration role is control-expression scope management.

## `sources/llvm-project/clang/test/Parser/crash-report.c`
Purpose: checks crash diagnostics preserve original source text around a forced crash pragma with line splicing. `#prag\` newline `ma clang __debug crash` should appear correctly in the emitted crash report snippet. Integration role is crash-recovery/reporting fidelity.

## `sources/llvm-project/clang/test/Parser/cxx-alias-decl-split-angle-fixit.cpp`
Purpose: fix-it regression for a malformed alias declaration `using A = X<int>>;`. The parser should diagnose missing `;` rather than mis-handle the extra `>`, and the parseable fix-it must insert `;` at the correct spot. Integration role is precise recovery in alias declarations with split angle tokens.

## `sources/llvm-project/clang/test/Parser/cxx-altivec-bool-128.cpp`
Purpose: C++ version of the `vector bool __int128` target-feature diagnostics. Compared with C, it additionally requires extended Altivec support for plain `__vector __int128` forms and still enforces the VSX/POWER10 requirement for `__vector bool`. Integration role is target-feature-sensitive vector parsing in C++ mode.

## `sources/llvm-project/clang/test/Parser/cxx-altivec.cpp`
Purpose: comprehensive C++ AltiVec parser/sema suite. It mirrors the C coverage for accepted/rejected vector types and casts, then adds class members, `vecreturn` attribute checks, vector comparison to `bool`, and a variadic-template regression (`PR16874`). Integration role is full C++ contextual-keyword and vector-type support under Power targets.

## `sources/llvm-project/clang/test/Parser/cxx-ambig-decl-expr-xfail.cpp`
Purpose: known-failing ambiguity test between declaration and expression parsing. `X (*x)(int(y), int(y)) = Y<int, float>(), ++y;` is intended to stress the parser’s disambiguation logic. Integration role is documenting an unresolved parser ambiguity (`XFAIL`).

## `sources/llvm-project/clang/test/Parser/cxx-ambig-decl-expr.cpp`
Purpose: active ambiguity/regression suite for declaration-vs-expression parsing in C++. It covers template-id address-taking, unknown types in trailing return types, array declarator vs subscript ambiguities, `_Atomic` pointer declarations, and a trailing-brace function-body ambiguity inside a template. Integration role is tentative parsing and semantic disambiguation in tricky declarator contexts.
