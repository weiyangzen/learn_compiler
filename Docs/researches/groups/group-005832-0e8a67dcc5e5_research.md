## `sources/llvm-project/clang/test/Index/recursive-cxx-member-calls.cpp`
Purpose: stress libclang token annotation and source loading on deeply chained C++ member calls inside a realistic-looking attribute parser. Key symbols are `clang::AttributeList::Kind`, `AttributeList::getKind`, `clang::IdentifierInfo::{getNameStart,getLength,getName}`, `llvm::StringRef`, and `llvm::StringSwitch`; `RUN` blocks verify both token-level and AST-level references across templates, constructors, member refs, casts, and a long fluent `.Case(...).Default(...)` chain. Dependencies are local stubs for `std::pair`, `memcmp`, `magic_length`, and miniature LLVM/Clang types; risks/study notes: the test intentionally uses unsafe casts and pointer arithmetic, and it preserves a known FIXME for a missing `llvm` namespace ref, making it useful for studying recursive reference emission rather than correctness of the toy implementation.

## `sources/llvm-project/clang/test/Index/recursive-member-access.c`
Purpose: regression test for extremely deep recursive `->first` member access chains in C. Important symbols are `struct rdar8650865`, field `first`, field `x`, and `test_rdar8650865`; the `CHECK` lines assert that libclang keeps every `MemberRefExpr` and final `DeclRefExpr`/token annotation intact across a 100+-step chain. Dependency surface is minimal and self-contained; risk/study note: the code is semantically fragile because nullness is ignored, but that is deliberate since the real target is AST traversal depth and source range stability.

## `sources/llvm-project/clang/test/Index/redeclarations.cpp`
Purpose: small driver TU for reparse/redeclaration indexing against `redeclarations.h`. Only local symbol is `class A`; the `RUN` line uses `CINDEXTEST_EDITING=1` plus `-test-load-source-reparse` and checks that declarations from the included header and this file survive reparsing with correct extents. Dependency is the unavailable `redeclarations.h`; study note: this file mainly anchors cross-file redeclaration bookkeeping, not local language behavior.

## `sources/llvm-project/clang/test/Index/remap-complete.c`
Purpose: verify code completion honors `-remap-file`. Local code only defines `void f() {}`; the `RUN` line asks completion at line 6, column 2 while remapping this file to `Inputs/remap-complete-to.c`, and `CHECK` expects a completion result for `f0`. Dependency/integration role is entirely in the remap mechanism; study note: this test proves completion uses remapped buffer contents rather than on-disk text.

## `sources/llvm-project/clang/test/Index/remap-cursor-at.c`
Purpose: verify cursor lookup with remapped source. There is no local code beyond `RUN`/`CHECK`; the test asks for cursors at two positions in this file while remapping to `Inputs/remap-load-to.c`, expecting `ParmDecl=parm1` and `DeclRefExpr=parm2`. Study note: this isolates cursor-position mapping from parsing logic.

## `sources/llvm-project/clang/test/Index/remap-load.c`
Purpose: verify full source loading against a remapped file image. The `RUN` line uses `-test-load-source all -remap-file=...` and `CHECK` expects a remapped function `foo`, parameters `parm1`/`parm2`, and a `parm1 + parm2` expression tree. Integration role is a baseline for remap-aware AST loading; risk is low because the file itself is just a harness.

## `sources/llvm-project/clang/test/Index/reparse-instantiate.cpp`
Purpose: smoke test for reparsing a C++ TU with a precompiled header include path. Local code is just `main`; `RUN` first builds `%t.pch` from `Inputs/reparse-instantiate.h`, then reparses this source five times with `-include %t`. Dependency is the unavailable header/PCH; study note: this exercises reparse state and template instantiation plumbing rather than any local symbol graph.

## `sources/llvm-project/clang/test/Index/reparse-with-remaps/reparse.c`
Purpose: test reparsing under multiple remapped header versions. Local symbols are `foo` and its call to `bar`; the `RUN` line enables editing mode, brief comments, disables crash recovery, and supplies two remap slots for `test.h`. Dependency is `test.h` plus its remapped variants; study note: this file checks that reparsing with alternate in-memory headers stays stable around calls into header-declared APIs.

## `sources/llvm-project/clang/test/Index/reparse-with-remaps/test.h`
Purpose: minimal header payload for the remap/reparse test. It contains a doc comment and declaration `void bar(void);`, so the interesting data is both the declaration and retained comment text under reparse. Integration role: header target for `reparse.c` remaps; study note: keep in mind the real behavior depends on alternate `test.h-0`/`test.h-1` contents, which are not shown.

## `sources/llvm-project/clang/test/Index/reparsed-live-issue.cpp`
Purpose: regression test for a live reparse diagnostic. Local code only includes `Inputs/reparse-issue.h`; `RUN` reparses with two remap variants and expects a specific error at `reparse-issue.h:4:1` about a missing type specifier. Dependency is the unavailable remapped header pair; study note: the value here is diagnostic stability across reparses, not AST content.

## `sources/llvm-project/clang/test/Index/retain-comments-from-system-headers.c`
Purpose: verify raw/brief comment retention from user code versus system-style headers, with and without `-fretain-comments-from-system-headers`, and again under modules. Key symbol is `user_function`; the included header contributes `system_function`, and `CHECK` vs `CHECK-RETAIN` compares whether system-header comments are preserved. Dependencies are the visible include name plus module map path; study note: this is a good reference for comment provenance rules and module-cache interactions.

## `sources/llvm-project/clang/test/Index/retain-target-options.c`
Purpose: ensure target feature flags survive source load and reparses. The preprocessor probes `__SSE4_1__` and emits `#error SSE4_1 used`; `RUN` invokes `c-index-test` with `-target x86_64-apple-darwin10.0.0 -msse4.1` in load and reparse modes, and `CHECK` requires the error. Study note: this is a configuration-retention test, not a semantics test.

## `sources/llvm-project/clang/test/Index/single-file-parse-include-macro.c`
Purpose: verify `-single-file-parse` still resolves a macro-expanded include filename. The split-file payload defines `HEADER2_H` in `header1.h`, then `tu.c` includes `"header1.h"` and `#include HEADER2_H`; `CHECK-NOT` asserts there is no expected-filename error. Integration role: tests preprocessor behavior when parsing only the main file plus reachable headers.

## `sources/llvm-project/clang/test/Index/single-file-parse-undefined-function-like-macro.c`
Purpose: verify `-single-file-parse` handles a defined function-like macro in conditional compilation without spurious “not defined” diagnostics. The split payload defines `FUNCTION_LIKE_MACRO()`, then `#if FUNCTION_LIKE_MACRO()` selects `then_fn`; `CHECK`/`CHECK-NOT` ensure the correct branch is indexed and no undefined-macro error appears. Study note: this targets preprocessing state preservation in single-file mode.

## `sources/llvm-project/clang/test/Index/skip-parsed-bodies/compile_commands.json`
Purpose: compile database input for indexing tests around skipped function bodies. It defines three TUs (`t1.cpp`, `t2.cpp`, `t3.cpp`) with different `-DBLAH` settings, all under `-fsyntax-only -fno-ms-compatibility -fno-delayed-template-parsing`; `CHECK` asserts body-skipping changes whether declarations are indexed as full containers versus `skipped`, and whether references/diagnostics appear. Integration role: primary configuration source for `-index-compile-db`; study note: the command-line deltas are the actual test stimulus.

## `sources/llvm-project/clang/test/Index/skip-parsed-bodies/imported.h`
Purpose: imported header used to test skipped-body indexing through `#import`. Key symbols are `extern int some_val;` and `static inline int imp_foo()` whose body references `some_val` and undefined `undef_impval`. Integration role: when bodies are parsed, this should emit a variable reference and diagnostic; when skipped, only declaration metadata should remain.

## `sources/llvm-project/clang/test/Index/skip-parsed-bodies/lit.local.cfg`
Purpose: local lit configuration restricting test discovery to `.json` files in this directory. The only configuration knob is `config.suffixes = [".json"]`, meaning the compile database drives execution rather than the adjacent headers/sources directly. Study note: this is harness plumbing, not compiler logic.

## `sources/llvm-project/clang/test/Index/skip-parsed-bodies/pragma_once.h`
Purpose: additional header for skip-body indexing with `#pragma once`. It declares `some_val` and template `TS<T>::tsmeth()` whose body touches `some_val` and undefined `undef_tsval`; `compile_commands.json` checks whether the method body is indexed or skipped and whether its reference/diagnostic survives. Study note: useful specifically for `#pragma once` include tracking plus templated method-body skipping.

## `sources/llvm-project/clang/test/Index/skip-parsed-bodies/t.h`
Purpose: main header under the skip-body suite. Important symbols are `NS::C::{method_decl,method_def1,method_def2}`, `foo1`, conditional `foo2`, and shared `extern int some_val`; bodies intentionally reference undefined names `undef_val1`..`undef_val4` so the indexer can distinguish parsed versus skipped bodies. Integration role: central source of declarations for `t1.cpp`/`t2.cpp`/`t3.cpp`.

## `sources/llvm-project/clang/test/Index/skip-parsed-bodies/t1.cpp`
Purpose: simplest TU in the skip-body suite, only `#include "t.h"`. Its behavior is controlled by the compile database entry without `-DBLAH`, so only unconditional declarations/bodies from `t.h` participate. Study note: this is the baseline case where parsed bodies and resulting diagnostics are expected.

## `sources/llvm-project/clang/test/Index/skip-parsed-bodies/t2.cpp`
Purpose: second TU for skip-body testing, including `t.h`, `pragma_once.h`, and `#import "imported.h"`. The compile database adds `-DBLAH`, enabling `foo2`; `CHECK` expects a mix of skipped and parsed containers plus include/import handling. Integration role: combines macro-controlled code, `#pragma once`, and Objective-C-style import in one indexing pass.

## `sources/llvm-project/clang/test/Index/skip-parsed-bodies/t3.cpp`
Purpose: same local includes as `t2.cpp`, but used with expectations that more bodies are skipped and diagnostics disappear. The distinction comes from compile-database/test harness behavior rather than source differences. Study note: this pair (`t2.cpp`/`t3.cpp`) isolates policy differences in the indexer, not preprocessor differences.

## `sources/llvm-project/clang/test/Index/skipped-bodies-ctors.cpp`
Purpose: regression test that skipping bodies still honors constructor initializer semantics enough to avoid bogus reference-member diagnostics. Key symbol is template `Foo<T>` with constructor `Foo(int &a) : a(a) {}` and reference field `int &a`; global `bar` forms two temporaries. `CHECK-NOT` guards against “must explicitly initialize the reference,” so the study value is semantic completeness of constructor parsing under body skipping.

## `sources/llvm-project/clang/test/Index/skipped-bodies-templates.cpp`
Purpose: verify skipped-body mode distinguishes inline templates with visible definitions from declarations without definitions. Important symbols are member templates `Foo<T>::with_body/without_body` and free templates `with_body<T>/without_body<T>`; `CHECK` expects warnings only for the undefined inline declarations. Study note: this is a precise test of template definition visibility when bodies are omitted.

## `sources/llvm-project/clang/test/Index/skipped-bodies-unused.cpp`
Purpose: ensure body skipping suppresses body-only diagnostics like `-Wunused-parameter`. Local symbol `foo(int used, int unused)` writes only `used`; with full body analysis `unused` would warn, but `CHECK-NOT` requires silence. Integration role: validates diagnostic filtering under `CINDEXTEST_SKIP_FUNCTION_BODIES=1`.

## `sources/llvm-project/clang/test/Index/skipped-function-bodies.cpp`
Purpose: non-template baseline for skipped-body behavior. It defines `with_body`, declares `without_body`, and uses both in `x`; `CHECK` expects only the undefined-inline warning for `without_body`. Study note: compare this with `skipped-bodies-templates.cpp` to separate generic inline handling from template-specific handling.

## `sources/llvm-project/clang/test/Index/skipped-ranges.c`
Purpose: test reporting of skipped preprocessor regions. The file builds nested `#if/#elif/#ifndef` blocks around inert text and `int probably_hot = 1;`; `RUN` sets `CINDEXTEST_SHOW_SKIPPED_RANGES=1`, and `CHECK` expects three skipped source ranges with exact line spans. Integration role: validates preprocessor range accounting rather than AST indexing.

## `sources/llvm-project/clang/test/Index/symbol-visibility.c`
Purpose: test visibility printing for explicitly attributed declarations. Symbols `foo1` and `foo2` carry `visibility("default")` and `visibility("hidden")`; `RUN` uses `-test-print-visibility -fvisibility=default`, and `CHECK` expects `Default` and `Hidden`. Study note: this is the high-level libclang reporting path, distinct from lower-level attribute indexing in `visibility.c`.

## `sources/llvm-project/clang/test/Index/target-info.c`
Purpose: verify target-info reporting from the frontend. There are no declarations; `RUN` asks `c-index-test -test-print-target-info` for `i386-unknown-linux-gnu` and `x86_64-unknown-linux-gnu`, and `CHECK` asserts the triple plus pointer width 32 vs 64. Integration role: pure configuration/target-query test.

## `sources/llvm-project/clang/test/Index/targeted-annotation.c`
Purpose: targeted token-annotation regression test for local code, included headers, and selected deserialized declarations from a PCH. Key local symbols are `LocalVar1`/`LocalVar2`; the `RUN` matrix annotates this file, `targeted-fields.h`, `targeted-nested1.h`, and `targeted-top.h` while using `-Xclang -error-on-deserialized-decl=...` to prove only the requested slice is touched. Dependencies are visible targeted headers plus a PCH built from `targeted-top.h`; study note: this is about lazy deserialization boundaries and editing-mode parity.

## `sources/llvm-project/clang/test/Index/targeted-cursor.c`
Purpose: companion to `targeted-annotation.c`, but for `-cursor-at`. Local symbols are `LocalVar1`/`LocalVar2`; `RUN` queries cursor positions in the main file and multiple headers, both normal and editing mode, expecting `TopVar`, `NestedVar1`, `PreambleVar`, field `z`, and struct `Vector` as precise results. Study note: this isolates cursor resolution from broad AST loading and again uses `-error-on-deserialized-decl` as a guardrail.

## `sources/llvm-project/clang/test/Index/targeted-cursor.m.h`
Purpose: Objective-C header fragment for targeted cursor coverage. Important declarations are interface `I`, method `-mm:` taking a block `void (^)(I*)`, and `-mm2:` taking `I*`; this gives the test suite Objective-C object and block-parameter shapes without implementation noise. Integration role: reusable header payload for cursor/index tests involving ObjC method signatures.

## `sources/llvm-project/clang/test/Index/targeted-fields.h`
Purpose: tiny header intended to be textually included inside `Vector` in `targeted-top.h`. It contributes fields `z` and `w`, and targeted tests verify these fields can be annotated/cursor-resolved without forcing unrelated deserialization. Study note: because the file is not a standalone declaration context, its meaning depends on inclusion site.

## `sources/llvm-project/clang/test/Index/targeted-file-refs.c`
Purpose: targeted file-reference lookup for local vars, header vars, and struct fields under PCH use. Local symbol is `LocalVar`; `RUN` queries file refs at positions in this file and targeted headers, expecting declaration/reference ranges for `LocalVar`, `TopVar`-related field `x`, `NestedVar1`, and `PreambleVar`, while `-error-on-deserialized-decl` constrains extra loading. Study note: this exercises ref enumeration rather than token/cursor APIs.

## `sources/llvm-project/clang/test/Index/targeted-nested1.h`
Purpose: minimal nested header contributing `extern int NestedVar1;`. Integration role: included by `targeted-top.h` and used by targeted annotation/cursor/file-ref tests to verify selective deserialization across include depth. No internal risks beyond being context-only.

## `sources/llvm-project/clang/test/Index/targeted-preamble.h`
Purpose: minimal header contributing `extern int PreambleVar;`. Integration role: included directly by the main targeted test files so editing-mode preamble handling can be distinguished from PCH-deserialized declarations. Study note: the symbol exists mainly to detect accidental preamble deserialization.

## `sources/llvm-project/clang/test/Index/targeted-top.h`
Purpose: primary header for the targeted-deserialization suite. Important symbols are include guard `TARGETED_TOP_H`, nested include `targeted-nested1.h`, anonymous enum constant `VALUE`, `extern int TopVar`, typedef’d struct `Vector` with fields `x`, `y`, plus textually included `z`/`w`, and `static inline int vector_get_x(Vector)`. Integration role: PCH root used to test whether index queries can stay local to specific declarations or fields.

## `sources/llvm-project/clang/test/Index/unmatched-braces.c`
Purpose: parser-recovery test for cursor lookup in malformed code. `foo` contains `int x;` inside an unterminated `if`/function block, and `RUN` asks for the cursor at `x`; `CHECK` expects `VarDecl=x`. Study note: useful for understanding how resilient libclang cursor queries are under syntax errors.

## `sources/llvm-project/clang/test/Index/using_if_exists.cpp`
Purpose: test source-symbol printing for a `using` declaration marked `__attribute__((using_if_exists))`. Namespace `ns` has a commented-out `foo`; `using ns::foo` should still produce a stable symbol record rather than `<unknown>`. Integration role: validates symbol graph output for a declaration form that intentionally tolerates missing targets.

## `sources/llvm-project/clang/test/Index/usrs-cxx0x.cpp`
Purpose: verify USR generation for C++11-specific language features. Key symbols are variadic template `tuple`, function `f(tuple<int,float,double>)`, and `TestCls::meth` overloads distinguished by ref-qualifiers `&`, `&&`, and rvalue-reference parameter `int&&`; `CHECK` asserts the resulting USR encodings. Study note: concise reference for how USRs encode variadics, ref qualifiers, and rvalue refs.

## `sources/llvm-project/clang/test/Index/usrs.cpp`
Purpose: broad-spectrum USR regression suite covering namespaces, typedefs, classes, inheritance, anonymous namespaces, operators, aliases, overloads, templates, anonymous structs, vector types, and `extern "C"`. Important symbols include `foo`, `bar`, `ClsA/B/C/D`, aliases `foo_alias*`, `someTemplFn`, `funWithChar` overloads, `TC1`, `float3`, and `vectorOverload`; `CHECK` enumerates expected USRs and source extents. Dependencies are self-contained; study note: this file is a dense map of Clang USR encoding rules and overload disambiguation.

## `sources/llvm-project/clang/test/Index/visibility.c`
Purpose: lower-level attribute indexing test for visibility across targets. Functions `default_visibility`, `hidden_visibility`, and `protected_visibility` use explicit visibility attributes; `RUN` compares Linux and Darwin, where `protected` is expected to stay `protected` on Linux but degrade to `default` on Darwin. Study note: this captures target-dependent ABI interpretation of the same source attribute.

## `sources/llvm-project/clang/test/Index/warning-flags.c`
Purpose: verify warning flags propagate through source load and reparse entry points. `foo` lacks a return in non-void context and `bar` contains a useless `int;`; `RUN` variants cover default warnings, `-Wno-return-type`, and `-w`, and `CHECK` ensures exactly the expected diagnostics remain. Integration role: configuration regression for diagnostic filtering.

## `sources/llvm-project/clang/test/Index/werror.c`
Purpose: smoke test that `-Werror` still allows PCH writing both with and without an extra fatal overload conflict setup. `get_int_ptr(float *fp)` returns the wrong pointer type, and under `FATAL` two incompatible `fatal` declarations are added; `RUN` only builds a PCH with `-Werror` and `-DFATAL -Werror`. Study note: the interesting behavior is frontend/PCH tolerance under promoted diagnostics, not the local APIs.

## `sources/llvm-project/clang/test/InstallAPI/Inputs/Foundation/Foundation.framework/Headers/Foundation.h`
Purpose: minimal fake Foundation surface for InstallAPI tests. Important symbols/macros are `NSObject`, `NSManagedObject`, `NSSet`, `BOOL`, and availability helpers `NS_AVAILABLE`, `NS_UNAVAILABLE`, `NS_DEPRECATED_MAC`; these enable downstream ObjC headers to express inheritance, properties, categories, and availability without the real SDK. Integration role: stubbed ABI surface, so macro spelling directly matters for generated API metadata.

## `sources/llvm-project/clang/test/InstallAPI/Inputs/LibFoo/usr/include/foo.h`
Purpose: public C header testing macro-driven symbol aliasing for InstallAPI. Key configuration is conditional macro `FOO`, stringization via `__STRING`, and `PLATFORM_ALIAS(sym)` expanding to `__asm("_" FOO __STRING(sym) DARWIN LINUX)` on `extern int foo()`. Dependencies are `macro_defs.h` plus predefines like `Foo`, `Darwin`, `NONDarwin`; study note: this is ABI-sensitive because macro combinations change the exported symbol name.

## `sources/llvm-project/clang/test/InstallAPI/Inputs/LibFoo/usr/include/macro_defs.h`
Purpose: platform-macro support for `LibFoo` headers. It defines `LINUX` and `DARWIN` suffix fragments based on `NONDarwin` or `Darwin`, defaulting both empty otherwise. Integration role: feeds inline-assembly alias construction in sibling headers; study note: small but ABI-critical since empty vs suffixed strings alter symbol identity.

## `sources/llvm-project/clang/test/InstallAPI/Inputs/LibFoo/usr/include/public.h`
Purpose: simpler public aliasing header than `foo.h`. It includes `macro_defs.h`, defines `PLATFORM_ALIAS(sym)` as `__asm("_" __STRING(sym) DARWIN LINUX)`, and declares `extern int foo() PLATFORM_ALIAS(foo);`. Study note: unlike `foo.h`, there is no conditional `FOO` library prefix, so only platform suffix macros affect the symbol.

## `sources/llvm-project/clang/test/InstallAPI/Inputs/MacOSX13.0.sdk/SDKSettings.json`
Purpose: fake SDK metadata for InstallAPI/target resolution tests. Important configuration includes canonical SDK identity (`macosx13.0`), per-target arch/triple fields for `macosx` and `iosmac`, deployment target ranges, and `VersionMap` translations between macOS and Mac Catalyst versions. Integration role: this is build/config source, and errors here would directly distort deployment target validation and platform mapping.

## `sources/llvm-project/clang/test/InstallAPI/Inputs/Simple/Extra/SimpleExtraAPI1.h`
Purpose: extra API fragment declaring `extern int extraGlobalAPI1;`. Integration role: supplemental symbol input for multi-header InstallAPI aggregation. Study note: trivial source, but exported globals are ABI surface.

## `sources/llvm-project/clang/test/InstallAPI/Inputs/Simple/Extra/SimpleExtraAPI2.h`
Purpose: companion extra API fragment declaring `extern int extraGlobalAPI2;`. Same integration role as `SimpleExtraAPI1.h`: an additional global symbol source for aggregation tests. ABI impact is just the exported global.

## `sources/llvm-project/clang/test/InstallAPI/Inputs/Simple/Simple.framework/Headers/Basic.h`
Purpose: dense ObjC InstallAPI fixture covering classes, inheritance, properties, ivar visibilities, extensions, categories, hidden visibility, protocol/class name collisions, and availability/deprecation attributes. Important symbols include `Basic1`..`Basic9`, hidden `Basic4_1`/`Basic7`, category/extension methods and properties, protocol `_A`, class `A`, and availability-marked members like `aMethod` and `aProperty`. Dependencies are Foundation stubs and macros like `NS_AVAILABLE`; study note: this file is rich in API-surface edge cases where visibility, property attributes, extension scope, and deprecation metadata all affect emitted interface data.

## `sources/llvm-project/clang/test/InstallAPI/Inputs/Simple/Simple.framework/Headers/External.h`
Purpose: InstallAPI fixture for interacting with externally defined ObjC types. Key symbols are subclass `ExternalManagedObject : NSManagedObject`, category `NSManagedObject (Simple)`, and `CoreDataGeneratedAccessors` methods on `ExternalManagedObject`; dependencies are `NSManagedObject` and `NSSet` from the Foundation stub. Study note: the file checks whether categories and subclass APIs on foreign types are surfaced correctly, including dynamically generated Core Data accessor patterns.

## `sources/llvm-project/clang/test/InstallAPI/Inputs/Simple/Simple.framework/Headers/Simple.h`
Purpose: primary public ObjC umbrella-like header for the `Simple` framework test input. Important symbols are forward declarations (`FooBar`, `FooProtocol`, `ForwardProcotol`), exported globals `publicGlobalVariable` and weak `weakPublicGlobalVariable`, classes `Simple`, `Base`, `SubClass`, protocols `BaseProtocol`, `FooProtocol`, `BarProtocol`, class `FooClass`, and category `FooClass (Test)` conforming to the forward-declared protocol. Study note: this mixes weak globals, protocol inheritance, forward-declared protocol conformance, and `objc_exception` class metadata, all relevant to API extraction.

## `sources/llvm-project/clang/test/InstallAPI/Inputs/Simple/Simple.framework/Headers/SimpleAPI.h`
Purpose: minimal header exporting `extern int otherFrameworkAPI;`. Integration role: extra public symbol surface for the framework. ABI note: this single global is enough to test symbol collection across multiple public headers.

## `sources/llvm-project/clang/test/InstallAPI/Inputs/Simple/Simple.framework/PrivateHeaders/SimplePrivate.h`
Purpose: private-header counterpart to public global declarations. It exports `privateGlobalVariable` and weak `weakPrivateGlobalVariable`, letting InstallAPI distinguish private SPI from public API while still tracking weak linkage. Study note: linkage attributes matter here even though the syntax is simple.

## `sources/llvm-project/clang/test/InstallAPI/Inputs/Simple/Simple.framework/PrivateHeaders/SimplePrivateSPI.h`
Purpose: additional private SPI header exporting `extern int otherFrameworkSPI;`. Integration role: separate SPI-only symbol source for private-header scanning. ABI note: again trivial source, but it exists specifically to partition private interface emission.
