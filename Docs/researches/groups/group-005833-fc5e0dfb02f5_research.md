## `sources/llvm-project/clang/test/InstallAPI/Inputs/Simple/Simple.yaml`
Purpose: text-form Mach-O fixture for `Simple.framework` used by InstallAPI tests. Important content: full load-command graph, Objective-C metadata sections, export trie, bind/rebase opcodes, symbol/string tables, and function starts covering classes like `Simple`, `Base`, `FooClass`, protocols, ivars, globals, weak globals, and categories. Dependencies/integration: links against Foundation, CoreData, `libobjc`, and `libSystem`, so it exercises framework surface extraction from real-ish binary metadata rather than headers alone. Risks/study: this is ABI-sensitive fixture data; small section/order/name changes can invalidate expectations, so study `ExportTrie`, `StringTable`, and ObjC class/category/protocol records together.

## `sources/llvm-project/clang/test/InstallAPI/Inputs/Simple/SimpleInternalAPI.h`
Purpose: enforces header include ordering for internal API headers. Important symbol/config: compile-time guard on `HAVE_SEEN_PROJECT_HEADER_FIRST`. Integration: intended to be included only after another project header sets the macro. Risk/study: any header-map or umbrella ordering change will trip the hard `#error`, making this a deliberate inclusion-order sentinel.

## `sources/llvm-project/clang/test/InstallAPI/Inputs/Simple/SimpleInternalAPI2.h`
Purpose: declares the internal Objective-C class and sets the ordering macro expected by `SimpleInternalAPI.h`. Important symbols: `SimpleInternalAPI : NSObject`, `__attribute__((objc_exception))`, and `#define HAVE_SEEN_PROJECT_HEADER_FIRST 1`. Dependencies: Foundation/ObjC runtime. Integration: acts as the “project header first” include. Risk/study: order-dependent macro side effect is the whole test surface.

## `sources/llvm-project/clang/test/InstallAPI/Inputs/Simple/SimpleInternalSPI.h`
Purpose: minimal SPI header declaring an ObjC exception-capable class. Important symbol: `SimpleInternalSPI : NSObject` with `objc_exception`. Dependencies: Foundation. Integration: gives InstallAPI a private/SPI-only declaration distinct from public/internal API cases. Risk/study: tiny file, but attribute/class-name presence affects emitted symbol surface.

## `sources/llvm-project/clang/test/InstallAPI/Inputs/Umbrella/Umbrella.framework/Headers/AAA.h`
Purpose: public umbrella-order assertion header. Important config: errors unless `PUBLIC_UMBRELLA_HEADER_FIRST` was defined earlier. Integration: verifies public umbrella header precedence. Risk/study: no runtime meaning; purely a preprocessor ordering trap.

## `sources/llvm-project/clang/test/InstallAPI/Inputs/Umbrella/Umbrella.framework/Headers/SpecialUmbrella.h`
Purpose: special public umbrella header that establishes the ordering marker. Important symbol/config: `#define PUBLIC_UMBRELLA_HEADER_FIRST`. Integration: paired with `AAA.h` to prove umbrella-first inclusion logic. Risk/study: macro name stability matters because downstream failure is intentional.

## `sources/llvm-project/clang/test/InstallAPI/Inputs/Umbrella/Umbrella.framework/PrivateHeaders/AAA_Private.h`
Purpose: private umbrella-order assertion header. Important config: requires `PRIVATE_UMBRELLA_HEADER_FIRST`. Integration: mirrors the public-header test for private umbrella handling. Risk/study: only meaningful in inclusion order tests.

## `sources/llvm-project/clang/test/InstallAPI/Inputs/Umbrella/Umbrella.framework/PrivateHeaders/SpecialPrivateUmbrella.h`
Purpose: private umbrella header that sets the required macro. Important config: `#define PRIVATE_UMBRELLA_HEADER_FIRST`. Integration: bootstrap for `AAA_Private.h`. Risk/study: preprocessor-only fixture.

## `sources/llvm-project/clang/test/InstallAPI/Inputs/Zippered/Zippered.framework/Headers/Zippered.h`
Purpose: public header for a zippered framework testing platform-specific API selection across macOS, iOS, and Mac Catalyst. Important symbols/config: target-dependent `typedef MyType`, `invalidAPI`, availability macro `OS_AVAILABLE`, platform-gated declarations `macOSAPI`, `iOSAPI`, `commonAPI`, `obsoletedMacOSAPI`, and macOS-only `macOSAPI2`. Dependencies: Clang target-environment builtin and availability attributes. Integration: feeds InstallAPI/TAPI with availability and target-variant differences. Risks/study: changes to `__is_target_environment(macabi)` branches or attribute spelling directly alter emitted API sets.

## `sources/llvm-project/clang/test/InstallAPI/Inputs/Zippered/Zippered.framework/PrivateHeaders/Zippered_Private.h`
Purpose: private header testing Catalyst-vs-non-Catalyst type and symbol differences. Important symbols: target-dependent `extern a` type (`int` vs `long`) and `image` pointer type (`UIImage *` vs `NSImage *`). Dependencies: ObjC forward declarations and `__is_target_environment(macabi)`. Integration: forces private API extraction to account for per-target ABI/type variation. Risks/study: same symbol names with differing types are exactly the zippered edge case.

## `sources/llvm-project/clang/test/InstallAPI/Inputs/Zippered/Zippered.yaml`
Purpose: generated Mach-O fixture for the zippered framework, derived from the commented compilation recipe. Important content: dual `LC_BUILD_VERSION` entries for macOS and Mac Catalyst, exported functions/objects (`_a`, `_image`, API functions), and no binds beyond system libs, reflecting a very small binary surface. Dependencies/integration: binary counterpart to `Zippered.h` and `Zippered_Private.h`, used to validate InstallAPI behavior against a target-variant dylib. Risks/study: symbol list is intentionally sparse, so any accidental export addition or platform-load-command drift changes the test meaning.

## `sources/llvm-project/clang/test/Integration/carbon.c`
Purpose: smoke test that a Carbon framework include parses when the Apple SDK requirement is met. Important config: `REQUIRES: macos-sdk-10.12` and `#ifdef __APPLE__`. Dependencies: platform headers only. Integration: broad integration check for system SDK wiring rather than Clang semantics. Risk/study: failures usually indicate SDK or header-search regressions, not source logic.

## `sources/llvm-project/clang/test/Integration/thinlto_profile_sample_accurate.c`
Purpose: verifies `-fprofile-sample-accurate` survives ThinLTO and is visible on emitted IR. Important symbols/config: empty `foo`, ThinLTO pipeline commands, and `FileCheck` for `"profile-sample-accurate"`. Dependencies: `llvm-lto` and IR emission. Integration: tests driver/cc1/LTO flag plumbing. Risks/study: very narrow surface; failures likely mean attribute propagation regressed.

## `sources/llvm-project/clang/test/InterfaceStubs/XlinkerInputArgs.cpp`
Purpose: checks `-Xlinker` arguments survive driver forwarding when emitting interface stubs. Important config: `-### -Xlinker -Bsymbolic -emit-interface-stubs`; checks presence and single occurrence of `Bsymbolic`. Integration: driver argument serialization test. Risk/study: this catches duplication or dropping of raw linker args.

## `sources/llvm-project/clang/test/InterfaceStubs/bad-format.cpp`
Purpose: negative driver test for invalid and deprecated interface-stub format names. Important config: repeated `not %clang -emit-interface-stubs -interface-stub-version=...` invocations and diagnostic `FileCheck` prefixes for each deprecated alias. Integration: validates command-line option validation and user-facing error text. Risks/study: brittle to diagnostic wording changes; test value is in precise UX.

## `sources/llvm-project/clang/test/InterfaceStubs/blocks.c`
Purpose: ensures a translation unit with a block literal can emit an empty interface-stub file without leaking non-API symbols. Important symbol: static block variable `f`. Dependencies: `-fblocks`. Integration: confirms block internals are ignored by stub emission. Risk/study: any emitted symbol would indicate over-collection of implementation details.

## `sources/llvm-project/clang/test/InterfaceStubs/class-template-partial-specialization.cpp`
Purpose: parser/AST coverage for class template partial specialization during stub emission. Important symbols: primary template `S7` and partial specialization `S7<T&>`. Integration: expects no public symbols, only successful traversal. Risk/study: guards against crashes or accidental symbol emission from type-only constructs.

## `sources/llvm-project/clang/test/InterfaceStubs/class-template-specialization.cpp`
Purpose: checks which symbols from a visibility-annotated class template specialization become stub-visible versus merely object-file-visible. Important symbols: `n::S<T>` with default-visible `func`, hidden `operator()`, and caller `g()`. Dependencies: Linux/x86 target and ELF symbol reading. Integration: compares interface-stub filtering against actual object symbols. Risks/study: key edge is that hidden weak methods exist in ELF but should be omitted from stubs.

## `sources/llvm-project/clang/test/InterfaceStubs/constructor-using-shadow.cpp`
Purpose: AST coverage for inherited constructors (`using Base::Base`) during stub generation. Important symbols: `Base(int)` and `Derived`. Integration: expects empty symbol surface and no crash. Risk/study: exercises constructor-shadow handling only.

## `sources/llvm-project/clang/test/InterfaceStubs/cxx-conversion.cpp`
Purpose: covers conversion-operator declarations in templates during stub emission. Important symbol: `operator long() const` inside `C1<T>`. Integration: type-only construct should not emit symbols. Risk/study: parser/AST walker regression test.

## `sources/llvm-project/clang/test/InterfaceStubs/cxxdeduction-guide.cpp`
Purpose: covers C++17 deduction guides. Important symbols: template `A` constructors and guide `A() -> A<int>`. Dependencies: `-std=c++17`. Integration: confirms deduction-guide AST nodes do not confuse stub emission. Risk/study: no symbol output expected.

## `sources/llvm-project/clang/test/InterfaceStubs/driver-test.c`
Purpose: end-to-end driver test for merged interface-stub generation from multiple sources. Important symbols: local `foo` plus external `data`, `strongFunc`, `weakFunc` from companion files. Dependencies: `object.c`, `weak.cpp`, non-integrated cc1 workaround. Integration: validates multi-input `.ifso` contains union of exported APIs. Risks/study: comments note ASAN/process-pipeline sensitivity unrelated to InterfaceStubs logic.

## `sources/llvm-project/clang/test/InterfaceStubs/driver-test2.c`
Purpose: tests two-step workflow: per-object stub emission then merged IFS output. Important symbols: local `bar`, `main`, plus `data`, `strongFunc`, `weakFunc` from other objects. Integration: covers `-emit-interface-stubs -emit-merged-ifs` on object inputs. Risks/study: verifies merge phase, not frontend symbol discovery alone.

## `sources/llvm-project/clang/test/InterfaceStubs/driver-test3.c`
Purpose: checks single-source `-emit-interface-stubs` creates both object and sidecar `.ifs` with matching function symbol. Important symbol: `bar`. Integration: validates sidecar naming/content behavior. Risk/study: concise packaging test around generated artifacts.

## `sources/llvm-project/clang/test/InterfaceStubs/empty.c`
Purpose: baseline empty translation-unit stub emission test. Important config: expects minimal `!ifs-v1` scaffold with empty `Symbols`. Integration: sanity check for serializer. Risk/study: catches crashes or malformed empty output.

## `sources/llvm-project/clang/test/InterfaceStubs/externstatic.c`
Purpose: distinguishes `extern` versus `static` storage for object/function symbols in stubs and objects. Important config: macro `STORAGE`, checks that `foo` object stays absent while extern function `bar` may appear. Integration: validates storage-class filtering rules. Risks/study: subtle because emitted object symbols and stub symbols intentionally diverge by declaration form.

## `sources/llvm-project/clang/test/InterfaceStubs/function-template-specialization.cpp`
Purpose: tests when function template instantiations/specializations become real symbols and therefore interface-stub entries. Important symbols/config: `templateFunction<T>`, `USE_TEMPLATE_FUNCTION`, `SPECIALIZE_TEMPLATE_FUNCTION`, specialization declaration, and `foo`. Integration: compares stub emission with object-file `nm` output. Risks/study: file documents a known over-emission TODO for declared specialization without explicit user.

## `sources/llvm-project/clang/test/InterfaceStubs/hidden-class-inheritance.cpp`
Purpose: matrix test for how class and method visibility across base/derived classes affects exported virtual/ctor/dtor symbols. Important config: macro-controlled `HIDDEN`/default visibility on parent/child class and methods; symbols for `S`, `C`, destructors, and methods `m`/`n`. Integration: compares interface-stub filtering with ELF weak/default/hidden symbols. Risks/study: nuanced Itanium ABI behavior; comments note missing complete ctor/dtor materialization.

## `sources/llvm-project/clang/test/InterfaceStubs/indirect-field-decl.cpp`
Purpose: AST coverage for anonymous union field declarations inside templates. Important symbol: template `C2` with anonymous union member `c`. Integration: should emit no API surface. Risk/study: pure traversal regression guard.

## `sources/llvm-project/clang/test/InterfaceStubs/inline.c`
Purpose: exhaustive test for how C inline semantics, static locals, attributes, and included inline headers affect stub emission versus actual object symbols. Important symbols/config: macro `INLINE`, function `foo`, static local `foo.var`, included `bar` from `inline.h`, modes `gnu89` vs `c99`, and attribute substitutions. Integration: cross-checks frontend policy against emitted ELF symbols and IFS content. Risks/study: semantics depend heavily on language mode, so this file is a good map of expected C inline/export rules.

## `sources/llvm-project/clang/test/InterfaceStubs/inline.h`
Purpose: helper header contributing an inline function with a static local to `inline.c`. Important symbols: `bar` and its static local `var`. Integration: tests whether included inline definitions participate in stub generation. Risk/study: header-only, but symbol ownership/export semantics are the point.

## `sources/llvm-project/clang/test/InterfaceStubs/lambda.cpp`
Purpose: checks that a global lambda object is surfaced as an object symbol in interface stubs on Itanium ABI. Important symbol: global `auto f = [](...) {}`. Integration: ensures variable of closure type is treated as exported object while lambda call operator internals are ignored. Risk/study: closure type naming is toolchain-specific, so only object emission is asserted.

## `sources/llvm-project/clang/test/InterfaceStubs/merge-conflict-test.c`
Purpose: negative merge test for conflicting symbol kinds across inputs. Important symbol: `int foo;` conflicts with `foo` function from `driver-test.c`. Integration: validates merged interface-stub type mismatch diagnostics. Risk/study: useful for symbol-kind conflict handling, not frontend parsing.

## `sources/llvm-project/clang/test/InterfaceStubs/namespace-alias.cpp`
Purpose: AST coverage for namespace alias declarations. Important symbols: `namespace NS` and alias `B = NS`. Integration: no API surface expected. Risk/study: parser-only regression guard.

## `sources/llvm-project/clang/test/InterfaceStubs/namespace.cpp`
Purpose: AST coverage for namespace and using-directive declarations during stub emission. Important symbols: `NS1` and `using namespace NS1`. Integration: should stay symbol-free. Risk/study: validates non-entity AST nodes are ignored.

## `sources/llvm-project/clang/test/InterfaceStubs/non-type-template-parm-decl.cpp`
Purpose: covers non-type template parameters in type-only declarations. Important symbol: `template<bool T> struct S1 {}`. Integration: no emitted symbols expected. Risk/study: parser coverage only.

## `sources/llvm-project/clang/test/InterfaceStubs/noninstancetypes.c`
Purpose: ensures incomplete types, enums, and typedefs alone do not produce stub symbols. Important declarations: forward `struct a`, anonymous enum, typedef `c`. Integration: empty symbol list case. Risk/study: catches over-eager emission of type metadata.

## `sources/llvm-project/clang/test/InterfaceStubs/object-double.c`
Purpose: expected-failing negative test for object size mismatch during merge. Important symbol: `float data = 42.0;` conflicting with `int data` from `object.c`. Integration: documents missing type-info/weak-resolution detail in llvm-ifs; currently `XFAIL`. Risk/study: this is a known limitation fixture, not stable behavior.

## `sources/llvm-project/clang/test/InterfaceStubs/object-float.c`
Purpose: negative merge test for object size mismatch. Important symbol: `double data = 42.0;` versus `int data` in `object.c`. Integration: confirms merge catches differing object sizes. Risk/study: straightforward ABI conflict case.

## `sources/llvm-project/clang/test/InterfaceStubs/object.c`
Purpose: baseline exported object test. Important symbol: global `int data = 42;`, checked in both IFS and `nm`. Integration: companion input for merge-conflict/size-mismatch tests. Risk/study: tiny but foundational fixture.

## `sources/llvm-project/clang/test/InterfaceStubs/ppc.cpp`
Purpose: merged IFS emission smoke test for PowerPC target naming. Important symbol: declaration `int helloPPC();` and check that target prints `powerpc64le`. Integration: verifies target triple handling in merged interface stubs. Risk/study: no definition needed; declaration presence alone should surface.

## `sources/llvm-project/clang/test/InterfaceStubs/template-constexpr.cpp`
Purpose: AST coverage for constexpr static data members in templates. Important symbols: `S8<T, v>::value` declaration/definition. Integration: no API surface expected from unused template-only entities. Risk/study: traversal test for templated constant definitions.

## `sources/llvm-project/clang/test/InterfaceStubs/template-namespace-function.cpp`
Purpose: verifies instantiated template functions and namespace-qualified functions are exported with correct manglings. Important symbols: `baz::add<int>`, `baz::add<float>`, `qux::bar`, `fbar`. Integration: compares IFS symbols with actual object symbols. Risks/study: good reference for when template instantiations become externally visible via use sites.

## `sources/llvm-project/clang/test/InterfaceStubs/template-template-parm-decl.cpp`
Purpose: parser coverage for template-template parameters. Important symbol: `template<template<typename...> class a> struct S6`. Integration: should emit no symbols. Risk/study: AST-only regression guard.

## `sources/llvm-project/clang/test/InterfaceStubs/trycatch.cpp`
Purpose: ensures normal function emission still works when exception constructs are present. Important symbols/config: class `C5`, function `f`, `-fcxx-exceptions`, and check for `_Z1fv`. Integration: validates exception AST/codegen does not interfere with stub extraction. Risk/study: only exported surface should be `f`.

## `sources/llvm-project/clang/test/InterfaceStubs/unresolved-using-typename.cpp`
Purpose: AST coverage for `using typename` dependent-name lookup. Important symbols: templates `C1`, `C2`, and `C1<T>::Repr` reference. Integration: symbol-free parse/traversal test. Risk/study: targets a historically fragile dependent-name node kind.

## `sources/llvm-project/clang/test/InterfaceStubs/usings.cpp`
Purpose: exercises assorted `using` forms: inherited member, global aliasing, and alias templates. Important symbols: templates `S2`, `S3`, typedef/using of `S4`, alias template `U1`. Integration: no exported symbols expected. Risk/study: type-system coverage only.

## `sources/llvm-project/clang/test/InterfaceStubs/var-template-specialization-decl.cpp`
Purpose: verifies a constexpr variable-template computation materialized into a normal global is exported. Important symbols: `S9::value`, `CE2<T>`, and concrete `int a = CE2<int>;`. Integration: only `a` should appear in the stub. Risk/study: template metaprogramming is just a means to force constant evaluation.

## `sources/llvm-project/clang/test/InterfaceStubs/virtual.cpp`
Purpose: checks visibility filtering for virtual functions across declared-only, inline-defined, and abstract classes. Important symbols: `Q`, `S`, `R`, hidden/default `func1`/`func2`, and object instances `q`, `s`. Integration: compares IFS omission rules with ELF symbols where hidden/default virtuals may still exist. Risks/study: key distinction is interface visibility, not mere codegen presence.

## `sources/llvm-project/clang/test/InterfaceStubs/visibility.cpp`
Purpose: tests interaction of explicit visibility attributes with command-line `-fvisibility`. Important symbols: `hidden`, `nothidden`, `cmdVisible`. Integration: confirms IFS exports default-visible APIs while honoring attribute overrides. Risks/study: useful minimal map of attribute precedence over `-fvisibility`.

## `sources/llvm-project/clang/test/InterfaceStubs/weak.cpp`
Purpose: verifies weak function metadata is preserved in interface stubs. Important symbols: `weakFunc` with `__attribute__((weak))` and `strongFunc`. Integration: compares IFS `Weak: true` against object symbols. Risk/study: good canonical weak-symbol fixture.

## `sources/llvm-project/clang/test/InterfaceStubs/windows.cpp`
Purpose: smoke test for MSVC mangling and merged IFS emission on Windows targets. Important symbol: `int helloWindowsMsvc();` and expected `?helloWindowsMsvc@@YAHXZ`. Integration: covers non-Itanium name handling. Risk/study: avoids linker invocation with `-S`, so this is purely frontend/IFS-driver coverage.

## `sources/llvm-project/clang/test/Interpreter/CUDA/lit.local.cfg`
Purpose: local lit gate disabling CUDA interpreter tests when host CUDA support is missing. Important config: checks `host-supports-cuda` feature and sets `config.unsupported`. Integration: test-suite configuration, not source semantics. Risk/study: simple but controls whether the subtree runs at all.

## `sources/llvm-project/clang/test/Interpreter/access.cpp`
Purpose: REPL access-control regression test. Important symbols: class `B` with private alias `u` and private static `p`, out-of-class definitions `B::u* foo()` and `B::u * B::foo()`. Integration: checks interpreter diagnostics match normal C++ access rules, including the qualified-member-definition exception. Risk/study: good example of parser name lookup differing between free and member definitions.

## `sources/llvm-project/clang/test/Interpreter/assignment-with-implicit-ctor.cpp`
Purpose: verifies REPL execution handles assignment through an implicit converting constructor. Important symbols: `box`, constructor `box(int *const)`, `foo`, and runtime `printf("good")`. Integration: runtime success shows implicit conversion and generated code execute correctly. Risk/study: covers temporary/materialization behavior in incremental mode.

## `sources/llvm-project/clang/test/Interpreter/bad_percent_command.cpp`
Purpose: command parser negative test for unknown REPL `%` commands. Important config: `%foobar` should diagnose and `%quit` should terminate. Integration: validates REPL command UX rather than C++ semantics. Risk/study: brittle only to command wording.

## `sources/llvm-project/clang/test/Interpreter/code-undo.cpp`
Purpose: tests `%undo` against variable definitions, function redefinitions, and inline function visibility. Important symbols: `x1`, `x2`, `foo`, `bar`, and several `printf` probes. Integration: ensures incremental state rollback removes previous declarations/definitions cleanly. Risks/study: undone inline function use after `%undo` is a particularly stateful edge.

## `sources/llvm-project/clang/test/Interpreter/const.cpp`
Purpose: regression test that a global `const` object in the REPL is constructed exactly once and destructed exactly once. Important symbols: `A`, `const A a(1)`, `f()`, and destructor logging. Integration: validates lifetime management across interactive execution and shutdown. Risks/study: file notes platform/ASan flakiness; the key invariant is no duplicate construction.

## `sources/llvm-project/clang/test/Interpreter/delayed-template-parsing-pch.cpp`
Purpose: verifies delayed template parsing plus PCH serialization/deserialization works with and without incremental extensions. Important symbols/config: `ft1`, `ft2`, `f1`, `f2`, `-fpch-instantiate-templates`, include-guard split on `PCH`. Integration: exercises template instantiation from serialized ASTs in two compiler modes. Risk/study: good boundary test between late parsing and PCH replay.

## `sources/llvm-project/clang/test/Interpreter/disambiguate-decl-stmt.cpp`
Purpose: wide parser stress test for incremental mode statement/declaration disambiguation. Important symbols/config: templates, `__if_exists`, conversion operator definition, destructor/call syntax, private using-members, deduction guide, nested namespaces, attributes on ctors, and C keywords usable in all modes. Integration: mostly syntax-only with `-verify`, proving incremental parsing accepts or diagnoses the right constructs. Risks/study: dense grammar coverage; failures can come from many unrelated parser ambiguities.

## `sources/llvm-project/clang/test/Interpreter/dynamic-library-bad-args.cpp`
Purpose: command parser negative test for `%lib` arity checking. Important config: bare `%lib` must produce the specific usage diagnostic. Integration: validates REPL dynamic-library command UX. Risk/study: no codegen relevance.

## `sources/llvm-project/clang/test/Interpreter/dynamic-library.cpp`
Purpose: end-to-end REPL test for dynamically loading a shared library and using exported function/data. Important symbols: external `ultimate_answer`, `calculate_answer`, `%lib libdynamic-library-test.so`, and runtime prints. Dependencies: Linux shared library from `Inputs`. Integration: validates symbol resolution into JIT’d code after library loading. Risks/study: environment-sensitive due to `LD_LIBRARY_PATH`.

## `sources/llvm-project/clang/test/Interpreter/execute-pch.cpp`
Purpose: verifies `clang-repl` can execute code while using a precompiled header built with a complex flag set. Important symbols/config: split-file workflow, `f_pch()` in `include.hpp`, and matching `-Xcc` options during PCH build and REPL use. Integration: tests flag compatibility and PCH import into the interpreter. Risk/study: mismatch in cc1 options would invalidate the PCH.

## `sources/llvm-project/clang/test/Interpreter/execute-stmts.cpp`
Purpose: validates top-level statement execution and serialization into incremental helper functions. Important symbols: `__stmts__` check, template call, mutations of global `i`, local-scope statements, control-flow conditions with init-statements, and pointer-init forms. Integration: covers both REPL runtime behavior and emitted LLVM structure in incremental mode. Risks/study: good study file for how statements become generated internal functions.

## `sources/llvm-project/clang/test/Interpreter/execute-weak.cpp`
Purpose: runtime smoke test for weak functions and weak references in the interpreter. Important symbols: weak `bar`, weakref `b` to `a`, and `%quit`. Integration: validates JIT resolution of ELF weak semantics. Risk/study: unsupported on Windows; weakref handling is platform-sensitive.

## `sources/llvm-project/clang/test/Interpreter/execute.c`
Purpose: C-mode execution test for interpreter recovery after an error plus normal runtime behavior. Important symbols: duplicate `int i = 42` around an error token, struct `S`, function `foo`, macro-like `run()`. Integration: checks interpreter keeps later valid definitions/execution working after a diagnostic. Risk/study: the comment notes inline `foo` would currently fail, so codegen limitations exist.

## `sources/llvm-project/clang/test/Interpreter/execute.cpp`
Purpose: baseline C++ execution test for driver-style one-shot input, piped input, optimization, and include-as-input. Important symbols: `i`, `printf`, struct `S`, inline `foo`. Integration: core smoke test for JIT evaluation of globals, objects, and inline functions. Risk/study: minimal but central interpreter health check.

## `sources/llvm-project/clang/test/Interpreter/fail.cpp`
Purpose: verifies exit-code semantics differ between non-interactive calculator mode, interactive mode, and `-verify` mode. Important symbols/config: intentional `BOOM!` verify error, invalid numeric tokens, `printf`, `%quit`. Integration: tests REPL error-policy behavior more than execution. Risks/study: combines runtime continuation with diagnostics expectations.

## `sources/llvm-project/clang/test/Interpreter/ftime-report.cpp`
Purpose: ensures `-ftime-report` works under `clang-repl` without crashing. Important config: looks for `Clang time report` and absence of assertions. Integration: tooling/diagnostics stability test. Risk/study: no language-semantic coverage.

## `sources/llvm-project/clang/test/Interpreter/global-dtor.cpp`
Purpose: checks a global object’s destructor runs at REPL shutdown on supported platforms. Important symbol: global `D d` with logging destructor. Integration: validates finalization/lifetime cleanup in the interpreter. Risk/study: relies on GNU exception/runtime support.

## `sources/llvm-project/clang/test/Interpreter/help.cpp`
Purpose: tests `%help` output contents and ordering. Important config: expected command list for `%help`, `%undo`, `%lib`, `%quit`. Integration: REPL command UX contract. Risk/study: wording/order-sensitive.

## `sources/llvm-project/clang/test/Interpreter/incremental-c-implicit-error.c`
Purpose: verifies C17 incremental mode diagnoses implicit function declarations yet still accepts later real definitions without bogus conflicts. Important symbols: undeclared `a()`, later `void a()`, repeated call, `x`, `%quit`. Integration: tests diagnostic recovery and symbol resolution in C mode. Risk/study: explicitly tied to a regression issue.

## `sources/llvm-project/clang/test/Interpreter/incremental-c-implicit-undo.c`
Purpose: checks `%undo` clears bad implicit-declaration state so later real definitions do not conflict. Important symbols: `a`, `p`, `%undo`, `x`. Integration: combines C implicit-decl recovery with incremental rollback. Risk/study: state cleanup, not just parser correctness, is the target.

## `sources/llvm-project/clang/test/Interpreter/incremental-mode.cpp`
Purpose: smoke test that `clang-repl` accepts certain cc1-ish flags in incremental mode without diagnostics. Important config: `-E`, `-emit-llvm`, `-xc`. Integration: command-line acceptance test. Risk/study: very thin coverage, but important for mode gating.

## `sources/llvm-project/clang/test/Interpreter/inline-asm.cpp`
Purpose: ensures the interpreter can include and process top-level inline assembly from an included source file. Important symbols/config: `__asm(".globl _ZSt21ios_base_library_initv");`, `int x`, and split-file include workflow. Integration: tests parsing/JIT tolerance for inline asm in incremental input. Risk/study: architecture/platform-specific, limited to Linux x86_64 here.

## `sources/llvm-project/clang/test/Interpreter/inline-virtual.cpp`
Purpose: regression test for inline out-of-line virtual destructor definitions across partial translation units. Important symbols: `A`, inline `A::~A()`, heap object `a1`, global `a2`. Integration: validates vtable/destructor codegen and cleanup in REPL execution. Risks/study: notes ASan flakiness and RTTI-related Windows issues; core bug was crash on delete.

## `sources/llvm-project/clang/test/Interpreter/lambda.cpp`
Purpose: runtime and diagnostic test for lambda execution and invalid non-local capture defaults. Important symbols: lambdas `l1`, `l2`, invalid `capture`, global `x`. Integration: checks interpreter continues after a lambda-related diagnostic and retains prior state. Risk/study: the invalid capture-default at namespace scope is the main semantic edge.

## `sources/llvm-project/clang/test/Interpreter/lit.local.cfg`
Purpose: local lit gating for the interpreter test subtree. Important config: disables on AIX/zOS or when `host-supports-jit` is absent. Integration: controls suite applicability. Risk/study: simple feature logic, but broad effect.

## `sources/llvm-project/clang/test/Interpreter/multiline.cpp`
Purpose: verifies multiline continuations, escaped newlines, and disabled preprocessor regions behave correctly in the REPL. Important symbols: `i`, function `f`, string literal continuation, and `#if 0` block. Integration: parser/lexer behavior in piped interactive input. Risk/study: whitespace/backslash handling is the core sensitivity.

## `sources/llvm-project/clang/test/Interpreter/out-of-process.cpp`
Purpose: broad out-of-process JIT regression test combining `%undo`, inline/static redefinitions, lambdas, weak symbols, weakrefs, multiline code, and macros. Important symbols: `doubleVar`, `add`, `square`, `lambdaSquare`, `weakFunc`, `strongFunc`, `weakVarA`, `captureLambda`, `complexFunc`. Integration: validates state management and symbol execution in the ORC out-of-process executor. Risks/study: dense scenario file; failures may reflect executor synchronization, symbol lifetime, or rollback bugs.

## `sources/llvm-project/clang/test/Interpreter/plugins.cpp`
Purpose: checks `clang-repl` can load an AST plugin and still execute code. Important config: loads `PrintFunctionNames` plugin and expects plugin-emitted `top-level-decl` traces for `i` and `r1`. Integration: plugin pipeline plus REPL coexistence. Risk/study: depends on plugin/examples build features.

## `sources/llvm-project/clang/test/Interpreter/preprocessor.cpp`
Purpose: smoke test that preprocessing-only modes work with incremental extensions enabled. Important config: `-E`, `-dD`, `-dI`, `-dM`. Integration: driver/frontend capability check rather than runtime behavior. Risk/study: empty source intentionally isolates option handling.

## `sources/llvm-project/clang/test/Interpreter/pretty-print.c`
Purpose: extensive pretty-printer regression test for C-mode REPL values, functions, arrays, NaN/Inf, pointers, structs, unions, and tentative definitions. Important symbols: many globals/expressions (`c`, `c_str`, `x`, `foo`, `bar`, arrays, `U`, `S1`, `S2`, `t1/t2/t3`). Integration: validates expression evaluation plus textual formatting of result values/types. Risks/study: output formatting is intentionally precise; also tests tentative-definition behavior across incremental inputs.

## `sources/llvm-project/clang/test/Interpreter/pretty-print.cpp`
Purpose: C++ pretty-print regression test for strings, arrays, temporaries, destructible objects, enums, lambdas, member pointers, namespaced types, `decltype`, and unary transform types. Important symbols: `S3`, `S4`, `Enum`, `Color`, `Lambda1`, template `F`, `S5`, `Outer::Foo`, `N::D`, `decl1..decl4`. Integration: exercises value printer’s type rendering in richer C++ cases. Risks/study: several commented TODOs show known gaps around destructor timing and reference printing.

## `sources/llvm-project/clang/test/Interpreter/sanity.c`
Purpose: sanity test that cc1 AST-dump options still work through `clang-repl`. Important symbols: `TestVar`, `TestFunc`, and `ast-dump-filter Test`. Integration: validates REPL command-line forwarding to AST dumping. Risk/study: diagnostics/output-format sensitive, not runtime-centric.

## `sources/llvm-project/clang/test/Interpreter/simple-exception.cpp`
Purpose: runtime exception-handling smoke test in the REPL. Important symbols: throwing `f()`, catcher `checkException()`, and string exception payload. Integration: validates JIT’d exception propagation and catch handling. Risks/study: explicitly unsupported/flaky on several targets/sanitizers.

## `sources/llvm-project/clang/test/Interpreter/stmt-serialization.cpp`
Purpose: verifies top-level statements can be serialized through modules built with incremental extensions. Important config: pragma-based module build/import flow, top-level `i++`, and final `printf`. Integration: tests statement persistence across module boundaries. Risk/study: unusual because it serializes executable statements, not just declarations.

## `sources/llvm-project/clang/test/Interpreter/verify-diagnostics.cpp`
Purpose: ensures `-verify` works with REPL input and `input_line_*` locations. Important symbols: undeclared `unknown_val`, bad `char*` initialization, incomplete `int y =`, and duplicate `a`. Integration: diagnostic harness test for interactive input buffers. Risk/study: location spelling and exact note/error matching matter.

## `sources/llvm-project/clang/test/Interpreter/virtualdef-outside.cpp`
Purpose: regression test for duplicate vtable symbol generation when virtual methods are defined outside the class in separate incremental chunks. Important symbols: `X1::vi`, `X2::vo`, `X3` with mixed inline/out-of-line nonvirtual and virtual methods plus destructor. Integration: validates vtable/key-function handling in incremental codegen. Risks/study: tied directly to a past duplicate-symbol bug.

## `sources/llvm-project/clang/test/Layout/aix-Wpacked-expecting-diagnostics.cpp`
Purpose: AIX record-layout dump test for a packed derived class where layout still follows AIX expectations without extra diagnostics. Important symbols: `A`, `B`, packed `C : B, A`, and `alignas(4)` member. Integration: checks `-Wpacked` plus layout dumping on 32/64-bit AIX. Risk/study: main value is exact field/base offsets and final alignment.

## `sources/llvm-project/clang/test/Layout/aix-Wpacked-no-diagnostics.cpp`
Purpose: complementary AIX packed-layout test where no warnings are expected. Important symbols: packed `Q` with `aligned(4)` double and derived `QQ`. Integration: validates packed/aligned interaction in layout dumps. Risk/study: compares base and derived layout under AIX-specific alignment rules.

## `sources/llvm-project/clang/test/Layout/aix-bitfield-alignment.c`
Purpose: comprehensive AIX C/C++ bitfield layout matrix under default, `#pragma align(packed)`, `#pragma pack`, zero-width bitfields, aligned typedefs, enum underlying types, and aligned bitfields. Important symbols: structs `A` through `I`, typedefs like `mySHORT`, `myLONG`, and many `sizeof` anchors. Integration: validates AST record-layout logic for XCOFF targets across 32/64-bit. Risks/study: this is dense ABI-spec coverage; the critical study points are zero-width bitfield alignment and pragma/attribute precedence.

## `sources/llvm-project/clang/test/Layout/aix-bitfield-alignment.cpp`
Purpose: C++-specific AIX bitfield layout test for `bool` and scoped-enum bitfields. Important symbols: `A` with `bool b:3`, `B` with `Bool b:1`, and enum `LL`. Integration: ensures C++ bitfield base types still map to AIX layout rules. Risk/study: narrow but important because `bool`/enum-class handling can diverge from plain integral types.

## `sources/llvm-project/clang/test/Layout/aix-double-struct-member.cpp`
Purpose: large AIX layout suite for doubles in members, bases, unions, empty bases, zero-length arrays, and pragma-pack interactions. Important symbols: namespaces `test1`..`test11` with many structs/unions such as `DoubleFirst`, `IntFirst`, `UnionStruct`, `S`, `EmptyDer`, `B`, `D`, `F`, `G`. Integration: validates AIX “power” alignment and preferred alignment propagation in varied aggregate patterns. Risks/study: strong ABI-reference file; follow namespace by namespace rather than as one case.

## `sources/llvm-project/clang/test/Layout/aix-no-unique-address-with-double.cpp`
Purpose: tests AIX layout behavior for `[[no_unique_address]]` with empty and non-empty members around `double`. Important symbols: `Empty`, `A`, then structs `B/B1`, `C/C1`, `D/D1`, `E`, `F`. Integration: checks when empty-member elision can or cannot reuse storage under AIX double-alignment rules. Risk/study: compare `B` versus `C` to see destructor/non-unique-address effects on padding and preferred alignment.

## `sources/llvm-project/clang/test/Layout/aix-pack-attr-on-base.cpp`
Purpose: LLVM IR-level check that `__packed__` on a derived class forces object alignment and size as expected on AIX. Important symbols: bases `A`, `B`, packed derived `C`, globals `c` and `s`. Integration: bridges layout rules to emitted IR alignment. Risk/study: concise ABI-to-IR confirmation.

## `sources/llvm-project/clang/test/Layout/aix-packed-bitfields.c`
Purpose: AIX packed-bitfield test suite covering default layout, `#pragma align(packed)`, `#pragma pack(1/2)`, and `packed` attributes with zero-width bitfields. Important symbols: `A`, `AlignPacked`, `Pack1`, `Pack2`, `PackedAttr`, `PackedAttrAndPragma`. Integration: validates compressed bitfield packing rules on 32/64-bit AIX. Risks/study: study how zero-width bitfields still force alignment even under packed forms.

## `sources/llvm-project/clang/test/Layout/aix-power-alignment-typedef-2.cpp`
Purpose: IR test for how typedef-applied alignment attributes differ from struct-applied alignment attributes on AIX. Important symbols: `test1::S`/`SS` and `test2::S`/`SS`, plus global `ss`. Integration: confirms typedef alignment can lower object alignment, whereas struct alignment attribute preserves natural type alignment. Risk/study: useful distinction between type alias and record declaration attributes.

## `sources/llvm-project/clang/test/Layout/aix-power-alignment-typedef.cpp`
Purpose: layout-dump tests for typedef-aligned `double` and aligned flexible-array typedefs/unions on AIX. Important symbols: `test1::Dbl`, `test2::DblArr`, `test3::DblArr`, `test4::Dbl`. Integration: validates aligned typedefs affect aggregate alignment/size, including array members in unions. Risk/study: the union size collapsing to alignment is the interesting edge.

## `sources/llvm-project/clang/test/Layout/aix-power-natural-interaction.cpp`
Purpose: checks interaction between `#pragma align(natural)` and normal AIX power alignment across inheritance and member embedding. Important symbols: namespaces `test1`..`test4`, structs `A`, `B`, `C`. Integration: verifies when natural alignment changes preferred alignment of doubles and when surrounding aggregates inherit or suppress it. Risk/study: compare cases where `natural` is on the member type versus the containing type.

## `sources/llvm-project/clang/test/Layout/aix-type-align-and-pack-attr.cpp`
Purpose: IR test for combinations of `aligned` and `packed` attributes on AIX record types and containing records. Important symbols: namespaces `test1`..`test5`, structs `S`/`SS`, globals `s`. Integration: confirms final global alignment in IR matches attribute precedence. Risk/study: `packed` is what allows lowering below natural alignment.

## `sources/llvm-project/clang/test/Layout/aix-virtual-function-and-base-with-double.cpp`
Purpose: AIX record-layout suite for classes with virtual tables, `double` members, inheritance, virtual inheritance, and packing/alignment tweaks. Important symbols: `test1::A/B/C`, `test2::A/B/C`, with vtable pointers and virtual bases. Integration: validates ABI object layout, especially vptr placement versus double alignment on 32/64-bit AIX. Risks/study: this is core ABI coverage; virtual-base `nvsize`/`nvalign` differences are the main study targets.

## `sources/llvm-project/clang/test/Layout/dump-canonical.cpp`
Purpose: tests `-fdump-record-layouts` versus `-fdump-record-layouts-canonical`. Important symbols: typedefs `foo_t`, `bar_t`, structs `a`, `c`. Integration: ensures canonical mode strips typedef sugar and prints `long`. Risk/study: output-format regression test for layout dumps.

## `sources/llvm-project/clang/test/Layout/dump-complete-invalid.cpp`
Purpose: verifies complete-layout dumping does not crash on invalid/incomplete base-class declarations. Important symbols: forward `Incomplete` and invalid `struct Invalid : Incomplete`. Integration: negative robustness test for layout dumper. Risk/study: success criterion is safe diagnostics, not emitted layout.

## `sources/llvm-project/clang/test/Layout/dump-complete.cpp`
Purpose: checks `-fdump-record-layouts-complete` prints complete layouts for instantiated/used types while omitting incomplete or unused templates. Important symbols: `a`, `b`, `c`, template `ts`, function `f()` instantiating `ts<int/double/void>`, and namespaces `gh83671`, `gh83684`. Integration: validates selection policy for complete layout dumping. Risk/study: notable that mere template presence is insufficient; instantiation/use drives output.

## `sources/llvm-project/clang/test/Layout/itanium-pack-and-align.cpp`
Purpose: verifies Itanium ABI layout when `packed` and stronger alignment are combined via GNU attributes and `alignas`. Important symbols: `S`, `T`, globals `s`, `t`. Integration: confirms both forms yield the same packed internal offsets but overall alignment/size of 8. Risk/study: good contrast against AIX tests; here the interest is generic Itanium record-layout semantics rather than target-specific power alignment.
