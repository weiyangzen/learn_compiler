## `sources/llvm-project/clang/lib/Tooling/Transformer/RangeSelector.cpp`
- Purpose: implements `transformer::RangeSelector` combinators that turn AST match results into source ranges for rewrite actions.
- Important symbols: error helpers (`invalidArgumentError`, `typeError`, `missingPropertyError`), node lookup (`getNode`), token scanners (`findPreviousTokenStart`, `findPreviousTokenKind`), selector builders such as `before`, `after`, `node`, `statement`, `merge`, `name`, `member`, `statements`, `callArgs`, `constructExprArgs`, `initListElements`, `elseBranch`, `expansion`.
- Dependencies/integration: depends on AST matcher bound nodes, `Lexer`, `SourceManager`, and `tooling::getExtendedRange` / `maybeExtendRange`; these selectors feed `Stencil` and `RewriteRule` edit generation.
- Risks/study notes: macro handling is intentionally conservative and repeatedly marked `FIXME`; token-vs-char-range conversion is a recurring correctness boundary, especially in `after`, `merge`, and argument-range extraction.

## `sources/llvm-project/clang/lib/Tooling/Transformer/RewriteRule.cpp`
- Purpose: lowers high-level AST rewrite descriptions into concrete `Edit` lists and matcher sets.
- Important symbols: `translateEdits`, `editList`, `edit`, `noopEdit`, `flattenVector`, `changeTo`, `note`, `addInclude`; internal matcher plumbing via `BindingsMatcher`, `DynamicForEachDescendantMatcher`, `ApplyRuleCallback`, `rewriteDescendants`, `taggedMatchers`, `buildMatchers`, `findSelectedCase`.
- Dependencies/integration: sits between `RangeSelector`/`Stencil` and `Transformer`; uses dynamic AST matchers, `tooling::getFileRangeForEdit`, and `AtomicChange`-friendly `Edit` structures.
- Risks/study notes: edit translation silently aborts on non-editable ranges in some paths, and comments note semantic inconsistency versus `flatten`; matcher tagging (`TagN`, `RootID`) is central to case selection and recursive descendant rewriting.

## `sources/llvm-project/clang/lib/Tooling/Transformer/SourceCode.cpp`
- Purpose: provides source extraction and edit-range normalization utilities, especially around macros, split tokens, comments, and declaration-associated text.
- Important symbols: `getText`, `maybeExtendRange`, `validateRange`, `validateEditRange`, `getFileRangeForEdit`, `getFileRange`, `getAssociatedRange`; helpers for macro-argument expansion, split-token handling, entity-end scanning, terminator inference, and associated-comment inclusion.
- Dependencies/integration: relies heavily on `Lexer`, `SourceManager`, AST decl/comment metadata, and is used by range selectors, stencil selection, and rewrite application.
- Risks/study notes: macros are the hardest case; `spelledInMacroDefinition`, `getRangeForSplitTokens`, and `getEntityEndLoc` encode many heuristics. Associated-range logic also pulls leading attributes/comments, so refactoring behavior can change based on formatting and comment placement.

## `sources/llvm-project/clang/lib/Tooling/Transformer/SourceCodeBuilders.cpp`
- Purpose: builds syntactically correct expression fragments for rewrites, adding/removing `*`, `&`, `.`, `->`, and parentheses as needed.
- Important symbols: `reallyIgnoreImplicit`, `mayEverNeedParens`, `needParensAfterUnaryOperator`, `isKnownPointerLikeType`, `buildParens`, `buildDereference`, `buildAddressOf`, `buildDot`, `buildArrow`, `buildAccess`.
- Dependencies/integration: consumes `Expr` AST nodes plus `tooling::getText`; used by `Stencil` unary operations and member-access synthesis.
- Risks/study notes: correctness depends on precedence heuristics and on the curated list of “pointer-like” types (`std::optional`, `llvm::Expected`, smart pointers). If that list drifts from real usage, generated rewrites can be syntactically valid but semantically wrong.

## `sources/llvm-project/clang/lib/Tooling/Transformer/Stencil.cpp`
- Purpose: implements `Stencil` evaluation, turning match results into replacement text by concatenating literals, selected source, or computed expression forms.
- Important symbols: node lookup/printing (`getNode`, `printNode`), stencil classes `RawTextStencil`, `DebugPrintNodeStencil`, `UnaryOperationStencil`, `SelectorStencil`, `AccessStencil`, `IfBoundStencil`, `SelectBoundStencil`, `SequenceStencil`, `RunStencil`; public constructors like `expression`, `deref`, `maybeDeref`, `addressOf`, `access`, `selectBound`, `run`, `catVector`.
- Dependencies/integration: depends on `RangeSelector`, `SourceCode`, `SourceCodeBuilders`, AST matchers, and feeds `RewriteRule` replacements/notes.
- Risks/study notes: `SelectorStencil` validates and normalizes ranges before text extraction, so macro-invalid ranges surface here; `UnaryOperationStencil` distinguishes hard failure from “leave text unchanged” paths, which matters for pointer-like expressions and implicit `this`.

## `sources/llvm-project/clang/lib/Tooling/Transformer/Transformer.cpp`
- Purpose: thin runtime adapter that registers rule matchers and converts logical edits into `AtomicChange` groups per file.
- Important symbols: `TransformerImpl::onMatch`, `TransformerImpl::convertToAtomicChanges`, `Transformer::registerMatchers`, `Transformer::run`.
- Dependencies/integration: bridges `transformer::Edit` with `clang::tooling::AtomicChange`; uses `SourceManager` file IDs to coalesce edits by file.
- Risks/study notes: `convertToAtomicChanges` anchors each file’s change on the first encountered edit and preserves `Metadata`; add-include edits bypass textual replacement and use `AtomicChange::addHeader`.

## `sources/llvm-project/clang/lib/UnifiedSymbolResolution/CMakeLists.txt`
- Purpose: defines the `clangUnifiedSymbolResolution` library build.
- Important symbols/config: links LLVM `Support`; builds `USRGeneration.cpp`; depends on tablegen-ish target `omp_gen`; links against `clangAST`, `clangBasic`, `clangLex`.
- Dependencies/integration: this is the build entry for the USR subsystem used by indexing/symbol identity code.
- Risks/study notes: minimal build surface; the dependency on `omp_gen` is the non-obvious generated-input requirement.

## `sources/llvm-project/clang/lib/UnifiedSymbolResolution/USRGeneration.cpp`
- Purpose: generates Unified Symbol Resolution strings for declarations, types, macros, Objective-C entities, and modules.
- Important symbols: `printLoc`, `GetExternalSourceContainer`, `USRGenerator` visitor methods (`VisitFunctionDecl`, `VisitTagDecl`, `VisitType`, `VisitTemplateArgument`, etc.), public APIs `generateUSRForDecl`, `generateUSRForMacro`, `generateUSRForType`, `generateUSRForObjC*`, `generateFullUSRForModule`.
- Dependencies/integration: depends on AST declaration/type hierarchies, `DeclVisitor`, `ODRHash`, `SourceManager`, ObjC metadata, and module/macro facilities; this file is the implementation core behind indexing-stable symbol identities.
- Risks/study notes: stability rules are subtle: local/non-exported symbols may include file/offsets, template/function USRs encode signature details, and some entities intentionally suppress output via `IgnoreResults`. Type mangling uses custom encodings plus substitution reuse, so it is worth tracing `VisitType` carefully.

## `sources/llvm-project/clang/runtime/CMakeLists.txt`
- Purpose: orchestrates Clang runtime subprojects, primarily external `compiler-rt`.
- Important symbols/config: discovers `known_subdirs`, helper `get_ext_project_build_command`, external source root resolution for compiler-rt, `ExternalProject_Add(compiler-rt)`, custom targets for runtimes (`asan`, `tsan`, etc.) and test suites (`check-asan`, `check-compiler-rt`).
- Dependencies/integration: ties Clang build outputs (`clang`, `llvm-config`, resource dir helpers) into a separate compiler-rt configure/build/install flow.
- Risks/study notes: this file is build-system glue, not runtime logic. Incremental correctness is forced with `BUILD_ALWAYS 1`, and a lot of behavior is gated by `LLVM_BUILD_EXTERNAL_COMPILER_RT` and `LLVM_INCLUDE_TESTS`.

## `sources/llvm-project/clang/runtime/compiler-rt/clang_linux_test_input.c`
- Purpose: trivial probe source used to validate producing Linux executables for `i386` and `x86_64`.
- Important symbols: only `main`.
- Dependencies/integration: likely compiled by build/test logic under `runtime/`.
- Risks/study notes: no functional behavior; it exists solely as a buildability smoke input.

## `sources/llvm-project/clang/test/APINotes/Inputs/BrokenHeaders/SomeBrokenLib.h`
- Purpose: minimal broken-header fixture exposing `do_something_with_pointers`.
- Important symbols: one pointer-taking function declaration.
- Dependencies/integration: included by APINotes diagnostic tests that exercise malformed `.apinotes` parsing.
- Risks/study notes: header content is intentionally simple so failures come from APINotes, not C parsing.

## `sources/llvm-project/clang/test/APINotes/Inputs/BrokenHeaders2/SomeBrokenLib.h`
- Purpose: duplicate of the broken-header fixture for a separate APINotes error scenario.
- Important symbols: `do_something_with_pointers`.
- Dependencies/integration: used by the YAML conversion diagnostic test for duplicate function definitions.
- Risks/study notes: same API surface as the first fixture; distinction is directory-level test data.

## `sources/llvm-project/clang/test/APINotes/Inputs/Frameworks/FrameworkWithActualPrivateModule.framework/Headers/FrameworkWithActualPrivateModule.h`
- Purpose: public header fixture for a framework with a real private module.
- Important symbols: exported global `FrameworkWithActualPrivateModule`.
- Dependencies/integration: paired with the private header in case-sensitivity/private-APINotes tests.
- Risks/study notes: intentionally tiny; the framework/module layout is the thing under test.

## `sources/llvm-project/clang/test/APINotes/Inputs/Frameworks/FrameworkWithActualPrivateModule.framework/PrivateHeaders/FrameworkWithActualPrivateModule_Private.h`
- Purpose: private framework header fixture.
- Important symbols: includes the public header, declares `FrameworkWithActualPrivateModule_Private`.
- Dependencies/integration: validates private module/header/APINotes resolution.
- Risks/study notes: inclusion of the public header makes this a real layered private-header case rather than a standalone symbol source.

## `sources/llvm-project/clang/test/APINotes/Inputs/Frameworks/FrameworkWithWrongCase.framework/Headers/FrameworkWithWrongCase.h`
- Purpose: wrong-case framework public header fixture.
- Important symbols: `FrameworkWithWrongCase`.
- Dependencies/integration: used by case-sensitive private APINotes naming diagnostics.
- Risks/study notes: content is trivial; file/path naming is what matters.

## `sources/llvm-project/clang/test/APINotes/Inputs/Frameworks/FrameworkWithWrongCasePrivate.framework/Headers/FrameworkWithWrongCasePrivate.h`
- Purpose: companion header for wrong-case private framework tests.
- Important symbols: `FrameworkWithWrongCasePrivate`.
- Dependencies/integration: imported by the case-warning test.
- Risks/study notes: again, naming/layout are the tested variables.

## `sources/llvm-project/clang/test/APINotes/Inputs/Frameworks/LayeredKit.framework/Headers/LayeredKit.h`
- Purpose: layered framework public header that imports `LayeredKitImpl` and declares only an upward-visible protocol.
- Important symbols: `@import LayeredKitImpl;`, `@protocol UpwardProto`.
- Dependencies/integration: supports APINotes tests around layering and non-inherited attributes from forward declarations.
- Risks/study notes: comments explicitly say `UpwardClass` is intentionally not defined here to shape attribute inheritance behavior.

## `sources/llvm-project/clang/test/APINotes/Inputs/Frameworks/LayeredKitImpl.framework/Headers/LayeredKitImpl.h`
- Purpose: implementation-layer framework header with forward declarations and an unavailable function.
- Important symbols: forward decls `UpwardProto`, `UpwardClass`, class `PerfectlyNormalClass`, function `doImplementationThings(... ) __attribute__((unavailable))`.
- Dependencies/integration: imported by `LayeredKit.h`; used to test layering and APINotes interactions across frameworks.
- Risks/study notes: the unavailable attribute and upward references are the interesting semantic hooks.

## `sources/llvm-project/clang/test/APINotes/Inputs/Frameworks/Simple.framework/Headers/Simple.h`
- Purpose: ObjC property fixture for APINotes nullability/property-import tests.
- Important symbols: root class `I`; several class and instance properties split across “nonnull”, “optional”, “unspecified”, and scalar cases.
- Dependencies/integration: APINotes likely overlays nullability/Swift-import behavior on these properties.
- Risks/study notes: property pairs like `nonnullProperty` / `nonnullNewProperty` suggest before-vs-after-note comparisons.

## `sources/llvm-project/clang/test/APINotes/Inputs/Frameworks/SimpleKit.framework/Headers/SimpleKit.h`
- Purpose: dense fixture for APINotes Swift-name, ownership, audited-CF, ObjC method, and enum handling.
- Important symbols: structs with `__swift_name__`, CF/ObjC ownership-marked functions, indirect out-parameter ownership functions, `#pragma clang arc_cf_code_audited`, class `MethodTest`, typedef-backed anonymous enum.
- Dependencies/integration: exercises header attributes that APINotes may override or version.
- Risks/study notes: this file mixes many independent attribute systems; good study target for ownership-related import rules.

## `sources/llvm-project/clang/test/APINotes/Inputs/Frameworks/SomeKit.framework/Headers/SomeKit.h`
- Purpose: primary ObjC fixture for APINotes nullability, ownership, method/property accessor, macro, and protocol import behavior.
- Important symbols: root class `A` with methods/properties, subclasses `B`/`C`, `ProcessInfo`, categories `NonNullProperties` and `ImplicitGetterSetters`, global pointer APIs, `SOMEKIT_DOUBLE`, `OverriddenTypes`, `InitializableProtocolDUMP`.
- Dependencies/integration: includes `SomeKitExplicitNullability.h`; paired with private headers and APINotes overlays.
- Risks/study notes: duplicated property names across instance/class contexts are intentional stress cases; pointer-returning APIs and protocol initializers are useful for importer tests.

## `sources/llvm-project/clang/test/APINotes/Inputs/Frameworks/SomeKit.framework/Headers/SomeKitExplicitNullability.h`
- Purpose: explicit-nullability category fixture.
- Important symbols: category on `A` with `explicitNonnullInstance` and `explicitNullableInstance`.
- Dependencies/integration: pulled into `SomeKit.h` to contrast header-specified nullability with APINotes.
- Risks/study notes: tiny but important for precedence tests between source attributes and notes.

## `sources/llvm-project/clang/test/APINotes/Inputs/Frameworks/SomeKit.framework/Headers/SomeKitForNullAnnotation.h`
- Purpose: richer null-annotation fixture spanning ObjC methods, typedefs, arrays, blocks, and pseudo-factory method naming.
- Important symbols: root-class macro, classes `A/B/C/MyClass/I/INTF_BLOCKS`, `CGRect`/`NSRect`, methods with varied pointer qualifiers and block signatures.
- Dependencies/integration: included by private null-annotation tests; APINotes can annotate method families, nullability, and completion-handler parameters.
- Risks/study notes: many declaration spellings are intentionally irregular (`Inst`, `Clas`, spaced selectors) to stress importer matching.

## `sources/llvm-project/clang/test/APINotes/Inputs/Frameworks/SomeKit.framework/PrivateHeaders/SomeKit_Private.h`
- Purpose: private extension fixture for `SomeKit`.
- Important symbols: imports public `SomeKit.h`, category `A(Private)` with `privateTransform:` and `internalProperty`, plus `InternalProtocol`.
- Dependencies/integration: used to test private APINotes overlays and symbol visibility.
- Risks/study notes: private category/property declarations let tests check that private notes do not bleed into public API unintentionally.

## `sources/llvm-project/clang/test/APINotes/Inputs/Frameworks/SomeKit.framework/PrivateHeaders/SomeKit_PrivateForNullAnnotation.h`
- Purpose: private null-annotation companion header.
- Important symbols: imports `SomeKitForNullAnnotation.h`, adds category `A(Private)` and protocol `InternalProtocol` with `MomeMethod`.
- Dependencies/integration: used in private-header nullability APINotes scenarios.
- Risks/study notes: private protocol method is likely a matching target for note-driven annotations.

## `sources/llvm-project/clang/test/APINotes/Inputs/Frameworks/SomeOtherKit.framework/Headers/SomeOtherKit.h`
- Purpose: simple alternate-framework fixture.
- Important symbols: root class `A` with `methodA` and `methodB`.
- Dependencies/integration: likely used by APINotes multi-framework lookup tests.
- Risks/study notes: minimal by design.

## `sources/llvm-project/clang/test/APINotes/Inputs/Frameworks/TopLevelPrivateKit.framework/Headers/TopLevelPrivateKit.h`
- Purpose: public top-level framework header fixture.
- Important symbols: `TopLevelPrivateKit_Public`.
- Dependencies/integration: paired with the private header in top-level private module tests.
- Risks/study notes: public/private naming separation is the key test dimension.

## `sources/llvm-project/clang/test/APINotes/Inputs/Frameworks/TopLevelPrivateKit.framework/PrivateHeaders/TopLevelPrivateKit_Private.h`
- Purpose: private top-level framework header fixture.
- Important symbols: `TopLevelPrivateKit_Private`.
- Dependencies/integration: imported directly in `top-level-private-modules.c`.
- Risks/study notes: used to verify APINotes can affect private top-level modules.

## `sources/llvm-project/clang/test/APINotes/Inputs/Frameworks/VersionedKit.framework/Headers/VersionedKit.h`
- Purpose: comprehensive versioned-APINotes fixture spanning Swift renames, privacy, wrapper/newtype attributes, ObjC properties, generics, enums/options/extensibility, and versioned typedefs.
- Important symbols: `swift_name`, `swift_private`, `swift_wrapper`, `ns_error_domain`, `swift_bridge`, version-specific property groups, generic `TestGenericDUMP`, many enum forms, `MultiVersionedTypedef*` families.
- Dependencies/integration: central input for APINotes version-selection tests.
- Risks/study notes: headers already carry some attributes while others are intended to be injected/replaced by APINotes; version interactions are the main thing to trace.

## `sources/llvm-project/clang/test/APINotes/Inputs/Headers/BoundsUnsafe.h`
- Purpose: C fixture for bounds-safety APINotes import tests.
- Important symbols: functions named by expected bounds semantics: `asdf_counted`, `asdf_sized`, `asdf_ended`, `asdf_counted_indirect`, etc.
- Dependencies/integration: included by `bounds-safety.c`.
- Risks/study notes: declarations themselves have no bounds attributes yet; APINotes is expected to provide metadata.

## `sources/llvm-project/clang/test/APINotes/Inputs/Headers/BrokenTypes.h`
- Purpose: broken-types fixture.
- Important symbols: pointer-taking function `break_me_function`, variable `break_me_variable`.
- Dependencies/integration: likely paired with APINotes that deliberately mismatch types.
- Risks/study notes: plain declarations isolate APINotes schema/type errors.

## `sources/llvm-project/clang/test/APINotes/Inputs/Headers/ExportAs.h`
- Purpose: umbrella header that forwards to `ExportAsCore.h`.
- Important symbols: single `#include`.
- Dependencies/integration: used to test APINotes attached to the re-exported underlying module/header.
- Risks/study notes: important because imported declaration origin should still be `ExportAsCore`.

## `sources/llvm-project/clang/test/APINotes/Inputs/Headers/ExportAsCore.h`
- Purpose: defines a concrete symbol for export-as testing.
- Important symbols: `static int globalInt = 123;`.
- Dependencies/integration: included by `ExportAs.h`; APINotes overlay makes `globalInt` unavailable in tests.
- Risks/study notes: `static` gives TU-local storage, which can matter for importer/source-origin reporting.

## `sources/llvm-project/clang/test/APINotes/Inputs/Headers/ExternCtx.h`
- Purpose: fixture for declarations inside `extern "C"` and `extern "C++"` blocks.
- Important symbols: static globals/functions in both language-linkage contexts.
- Dependencies/integration: used by `extern-context.cpp` to verify APINotes can target these entities correctly.
- Risks/study notes: nested linkage specs affect naming and matching, so this is a useful edge-case input.

## `sources/llvm-project/clang/test/APINotes/Inputs/Headers/Fields.h`
- Purpose: C++ field/anonymous-member fixture.
- Important symbols: `enum class ValueType`, `IntWrapper` with field, anonymous bit-field, anonymous enum, anonymous union; nested `Outer::Inner::value`.
- Dependencies/integration: used by `fields.cpp` to verify APINotes field matching at shallow and nested scopes.
- Risks/study notes: anonymous members make name-based matching tricky; only named fields should be targeted.

## `sources/llvm-project/clang/test/APINotes/Inputs/Headers/HeaderLib.h`
- Purpose: broad header fixture for nullability and unavailability notes on functions, globals, typedefs, and structs.
- Important symbols: `custom_realloc`, `global_int`, `unavailable_function`, `do_something_with_pointers`, `do_something_with_arrays`, `take_pointer_and_int`, unavailable typedef/struct names.
- Dependencies/integration: consumed by `nullability.c` and likely other APINotes tests.
- Risks/study notes: array parameters and pointer globals are good study targets for how APINotes rewrite types/diagnostics.

## `sources/llvm-project/clang/test/APINotes/Inputs/Headers/InstancetypeModule.h`
- Purpose: ObjC factory-method fixture.
- Important symbols: `SomeBaseClass` with `instancetypeFactoryMethod` and concrete-pointer `staticFactoryMethod`; subclass `SomeSubclass`.
- Dependencies/integration: likely used to test APINotes/Swift importer handling of `instancetype`.
- Risks/study notes: contrast between `instancetype` and explicit class pointer is the important axis.

## `sources/llvm-project/clang/test/APINotes/Inputs/Headers/Lifetimebound.h`
- Purpose: fixture for `[[clang::lifetimebound]]` application via APINotes and source attributes.
- Important symbols: `funcToAnnotate`, `MyClass::annotateThis`, `annotateThis2` (already annotated), `methodToAnnotate`.
- Dependencies/integration: included by `lifetimebound.cpp`.
- Risks/study notes: this file supports comparison of source-declared vs APINotes-injected lifetimebound on both parameters and implicit `this`.

## `sources/llvm-project/clang/test/APINotes/Inputs/Headers/Methods.h`
- Purpose: C++ method/operator fixture with nested classes and linkage blocks.
- Important symbols: `IntWrapper` methods/operators, `IntWrapper2`, `IntWrapper3`, nested `Outer::Inner`.
- Dependencies/integration: used by `methods.cpp` to validate APINotes targeting of methods, operators, nested methods, and mixed linkage namespaces.
- Risks/study notes: operator methods are explicit edge cases in the test expectations.

## `sources/llvm-project/clang/test/APINotes/Inputs/Headers/ModuleWithWrongCase.h`
- Purpose: wrong-case module header fixture.
- Important symbols: `ModuleWithWrongCase`.
- Dependencies/integration: imported by the private APINotes case-warning test.
- Risks/study notes: naming, not code, is the test payload.

## `sources/llvm-project/clang/test/APINotes/Inputs/Headers/ModuleWithWrongCasePrivate.h`
- Purpose: wrong-case private-module header fixture.
- Important symbols: `ModuleWithWrongCasePrivate`.
- Dependencies/integration: same case-warning test as above.
- Risks/study notes: paired with expected warning about `_private.apinotes` filename normalization.

## `sources/llvm-project/clang/test/APINotes/Inputs/Headers/Namespaces.h`
- Purpose: namespace-heavy C++ fixture for APINotes matching inside nested and inline namespaces.
- Important symbols: multiple `Namespace1::*` decls, nested `char_box` structs, methods, nested namespaces named `Namespace1`, typedef/using declarations, `InlineNamespace1`.
- Dependencies/integration: consumed by `namespaces.cpp`.
- Risks/study notes: repeated names in different namespace paths intentionally stress fully-qualified matching.

## `sources/llvm-project/clang/test/APINotes/Inputs/Headers/PrivateLib.h`
- Purpose: top-level private-library fixture.
- Important symbols: `PrivateLib`.
- Dependencies/integration: used by `top-level-private-modules.c`.
- Risks/study notes: APINotes likely changes this symbol’s type to provoke the test error.

## `sources/llvm-project/clang/test/APINotes/Inputs/Headers/SwiftImportAs.h`
- Purpose: extensive Swift-import attribute fixture for C/C++ types and functions.
- Important symbols: immortal/reference-counted types and retain/release hooks, copyable/noncopyable and escapable markers, opaque ref-counted forward decls, `WrappedOptions`, destroy hook, unsafe-import functions/structs/methods.
- Dependencies/integration: primary input for `swift-import-as.cpp`.
- Risks/study notes: mixed source attributes and APINotes-generated `SwiftAttrAttr`/versioned additions make this the main study file for C++ Swift importer customization.

## `sources/llvm-project/clang/test/APINotes/Inputs/Headers/SwiftReturnOwnershipForObjC.h`
- Purpose: ObjC return-ownership fixture using non-ObjC pointer payloads.
- Important symbols: `RefCountedType`, `MethodTest` methods `getUnowned`/`getOwned`, free functions `getObjCUnowned`/`getObjCOwned`.
- Dependencies/integration: likely used to test APINotes-based ownership import for ObjC-style APIs returning C structs.
- Risks/study notes: the names encode intended ownership semantics more than the declarations do.

## `sources/llvm-project/clang/test/APINotes/Inputs/Headers/Templates.h`
- Purpose: C++ template fixture for APINotes on templates and specializations.
- Important symbols: `Box<T>`, aliases `FloatBox`/`IntBox`, primary/specialized `MoveOnly<T>`, `MoveOnlyBox`.
- Dependencies/integration: included by `templates.cpp`.
- Risks/study notes: explicit specialization of `MoveOnly<float>` is important because tests check attribute propagation without duplication across primary and specializations.

## `sources/llvm-project/clang/test/APINotes/Inputs/Headers/UnsafeBufferUsage.h`
- Purpose: fixture for unsafe-buffer-usage annotation import.
- Important symbols: plain `unsafeFunc`, source-annotated `annotatedUnsafeFunc`, and source-annotated `falseAPINotesButAnnotatedUnsafeFunc`.
- Dependencies/integration: included by `unsafe-buffer-usage.cpp`.
- Risks/study notes: built to distinguish APINotes-added attributes from already-present source attributes.

## `sources/llvm-project/clang/test/APINotes/Inputs/yaml-reader-errors/UIKit.h`
- Purpose: tiny header fixture for YAML reader error tests.
- Important symbols: `yesOfCourseThisIsWhatUIKitLooksLike`.
- Dependencies/integration: likely paired with malformed APINotes YAML.
- Risks/study notes: intentionally trivial.

## `sources/llvm-project/clang/test/APINotes/bounds-safety.c`
- Purpose: regression test that APINotes bounds-safety metadata is imported into the AST/module surface.
- Important symbols/config: `RUN` lines build with modules/APINotes and dump filtered AST; `CHECK` lines inspect imported signatures/parameter types for `BoundsUnsafe.h`.
- Dependencies/integration: includes `BoundsUnsafe.h`; depends on APINotes modules machinery rather than source attributes.
- Risks/study notes: file explicitly documents an upstream gap: bounds annotations are stored in APINotes but not yet surfaced as function-signature attributes.

## `sources/llvm-project/clang/test/APINotes/case-for-private-apinotes-file.c`
- Purpose: checks diagnostics for incorrectly cased private APINotes filenames on case-insensitive filesystems.
- Important symbols/config: requires `case-insensitive-filesystem`; multiple `RUN` variants with `-F`, `-iframework`, and `-Wnonportable-private-system-apinotes-path`; `CHECK` expects warnings naming the correct `_private.apinotes` spelling.
- Dependencies/integration: imports several wrong-case modules/frameworks plus one correctly layered private framework.
- Risks/study notes: this is path-resolution/diagnostic coverage, not semantic AST behavior.

## `sources/llvm-project/clang/test/APINotes/export-as.c`
- Purpose: verifies APINotes attached to a re-exported/underlying header still affect the imported declaration.
- Important symbols/config: module build with `ExportAs.h`; AST dump filtered to `globalInt`; `CHECK` expects origin `ExportAsCore` and injected `UnavailableAttr`.
- Dependencies/integration: relies on `ExportAs.h` -> `ExportAsCore.h`.
- Risks/study notes: useful for tracing module-origin bookkeeping under APINotes overlays.

## `sources/llvm-project/clang/test/APINotes/extern-context.cpp`
- Purpose: verifies APINotes matching for declarations inside `extern "C"` / `extern "C++"` scopes.
- Important symbols/config: four AST-dump runs filtering each symbol; `CHECK` expects `UnavailableAttr` messages distinct for each linkage-context symbol/function.
- Dependencies/integration: includes `ExternCtx.h`.
- Risks/study notes: demonstrates that linkage context does not prevent note application but does affect matching granularity.

## `sources/llvm-project/clang/test/APINotes/fields.cpp`
- Purpose: checks APINotes application to fields, including nested-field lookup.
- Important symbols/config: AST dumps for `IntWrapper::value` and `Outer::Inner::value`; `CHECK` expects type rewrite to `ValueType` plus `UnavailableAttr` messages, and absence of spurious effects.
- Dependencies/integration: includes `Fields.h`.
- Risks/study notes: good signal that APINotes can rewrite field types as well as attach attrs.

## `sources/llvm-project/clang/test/APINotes/lifetimebound.cpp`
- Purpose: validates lifetimebound notes on parameters and methods, plus preservation of source-authored lifetimebound.
- Important symbols/config: AST dump filters for `funcToAnnotate`, `annotateThis`, `methodToAnnotate`; `CHECK` looks for `LifetimeBoundAttr` on parameter or method type.
- Dependencies/integration: includes `Lifetimebound.h`.
- Risks/study notes: the `annotateThis2` case ensures APINotes do not need to duplicate an already-present attribute.

## `sources/llvm-project/clang/test/APINotes/methods.cpp`
- Purpose: validates APINotes targeting of C++ methods, operators, nested methods, and methods under linkage specs.
- Important symbols/config: many AST-dump `RUN`s; `CHECK` expects `UnavailableAttr` with distinct strings on each selected method/operator.
- Dependencies/integration: includes `Methods.h`.
- Risks/study notes: operator overloads are explicitly tested, which matters because name matching for operators differs from regular identifiers.

## `sources/llvm-project/clang/test/APINotes/namespaces.cpp`
- Purpose: broad namespace matching test for APINotes in Objective-C++ mode.
- Important symbols/config: many AST-dump filters over typedefs, aliases, vars, funcs, structs, nested structs/methods, and inline namespaces; `CHECK` expects imported declarations plus specific `SwiftNameAttr`s.
- Dependencies/integration: imports `Namespaces.h`.
- Risks/study notes: repeated symbol names across namespace paths make this a strong reference for how APINotes keys nested C++ entities.

## `sources/llvm-project/clang/test/APINotes/nullability.c`
- Purpose: verifies APINotes-driven nullability affects diagnostics and type printing.
- Important symbols/config: compiled with `-verify`; calls into `HeaderLib.h` expecting nullability warnings; final assignment expects a type mismatch showing `int * _Nonnull`.
- Dependencies/integration: includes `HeaderLib.h`.
- Risks/study notes: the test checks both call-site warnings and rewritten imported types, not just attribute presence.

## `sources/llvm-project/clang/test/APINotes/swift-import-as.cpp`
- Purpose: exhaustive AST regression test for Swift importer attributes injected or modified by APINotes on C/C++ declarations.
- Important symbols/config: many filtered AST dumps checking `SwiftAttrAttr`, `SwiftNewTypeAttr`, `SwiftVersionedAdditionAttr`, `unsafe`/`safe`, retain/release conventions, copyability and escapability markers.
- Dependencies/integration: includes `SwiftImportAs.h`; depends on APINotes module import and AST dumping.
- Risks/study notes: duplicated checks around opaque ref-counted types ensure no attribute duplication; versioned unsafe/safe replacement is an important precedence case.

## `sources/llvm-project/clang/test/APINotes/templates.cpp`
- Purpose: verifies APINotes on templates and template specializations, including de-duplication.
- Important symbols/config: AST dumps for `Box` and `MoveOnly`; `CHECK` expects `import_owned` and `~Copyable` exactly once on primary template and on concrete specializations.
- Dependencies/integration: includes `Templates.h`.
- Risks/study notes: valuable for studying how notes propagate from primary templates to instantiated/specialized entities.

## `sources/llvm-project/clang/test/APINotes/top-level-private-modules.c`
- Purpose: verifies APINotes on top-level private modules/framework private headers affect imported symbol types.
- Important symbols/config: `-Wno-private-module`, `-verify`; assigns `PrivateLib` and `TopLevelPrivateKit_Private` to `void *` expecting incompatible-type errors mentioning `float`.
- Dependencies/integration: imports both top-level private headers.
- Risks/study notes: demonstrates APINotes can effectively retcon the visible type of a symbol from its header spelling.

## `sources/llvm-project/clang/test/APINotes/unsafe-buffer-usage.cpp`
- Purpose: validates APINotes integration with `[[clang::unsafe_buffer_usage]]` and warning behavior in C++17/C++20.
- Important symbols/config: dual-mode `RUN`s; AST dumps verify attribute presence/absence; executable code checks warning propagation to callers and suppression when functions are annotated.
- Dependencies/integration: includes `UnsafeBufferUsage.h`.
- Risks/study notes: important precedence rule: if source already has the attribute, APINotes should not duplicate or negate it.

## `sources/llvm-project/clang/test/APINotes/versioned-multi.c`
- Purpose: verifies versioned APINotes selection for multiple typedef rename families across unversioned, Swift 3, 4, and 5 module builds.
- Important symbols/config: separate module caches per version; `ast-print` on built PCM; `CHECK` compares emitted `swift_name` attributes for `MultiVersionedTypedef*` groups.
- Dependencies/integration: imports `VersionedKit.h`.
- Risks/study notes: this is a direct reference for APINotes version-resolution semantics and fallback-to-header behavior.

## `sources/llvm-project/clang/test/APINotes/yaml-convert-diags.c`
- Purpose: negative test for APINotes YAML conversion diagnostics.
- Important symbols/config: `not %clang_cc1 -fapinotes`; `CHECK` expects `multiple definitions of global function 'do_something_with_pointers'`.
- Dependencies/integration: includes `BrokenHeaders2/SomeBrokenLib.h`.
- Risks/study notes: ensures YAML-to-internal-format validation catches duplicate note entries.

## `sources/llvm-project/clang/test/APINotes/yaml-parse-diags.c`
- Purpose: negative test for APINotes YAML parsing diagnostics.
- Important symbols/config: `-verify`; expected error points into `APINotes.apinotes` for unknown key `Nu llabilityOfRet`.
- Dependencies/integration: includes `BrokenHeaders/SomeBrokenLib.h`.
- Risks/study notes: validates schema-key checking rather than imported AST behavior.

## `sources/llvm-project/clang/test/AST/ByteCode/addr-label-diff.c`
- Purpose: verifies folding of label-address differences into LLVM IR globals in C, under both old and new constant interpreters.
- Important symbols/config: `RUN` emits LLVM IR; `CHECK` inspects `ptrtoint(blockaddress(...))` and folded `sub`; test cases `f1`, `FoldableAddrLabelDiff`, `c`.
- Dependencies/integration: exercises constant-evaluation/codegen path for GNU label addresses.
- Risks/study notes: ABI/codegen relevant because it checks emitted global initializers, not just semantic acceptance.

## `sources/llvm-project/clang/test/AST/ByteCode/addr-label-diff.cpp`
- Purpose: C++ counterpart checking when address-label differences must remain zero/unfolded versus when they can fold.
- Important symbols/config: IR checks for `UnfoldableAddrLabelDiff`, `UnfoldableAddrLabelDiff2`, `FoldableAddrLabelDiff`; extra `foo1` pointer-expression case.
- Dependencies/integration: same constant-evaluation/codegen path, but with C++ types and width constraints.
- Risks/study notes: width/truncation drives foldability here (`__int128_t` and `short` stay zero).

## `sources/llvm-project/clang/test/AST/ByteCode/altivec.c`
- Purpose: parses AltiVec vector constants under several PowerPC triples/features in both interpreters.
- Important symbols/config: multiple `RUN`s over endian/OS/VSX variants; vector initializers `v1`..`v6`; `both-no-diagnostics`.
- Dependencies/integration: relies on target feature handling, parser/sema, and constant evaluation acceptance.
- Risks/study notes: useful coverage for target-specific vector syntax rather than transformation logic.

## `sources/llvm-project/clang/test/AST/ByteCode/arrays.cpp`
- Purpose: large constant-evaluator regression suite for arrays, pointer arithmetic, default/zero init, VLAs, flexible arrays, multi-dimensional access, destructors, diagnostics, and many UB edges.
- Important symbols/config: extensive `static_assert` and expected `both-error`/`both-note` diagnostics; namespaces partition scenarios (`IncDec`, `Incomplete`, `GH69115`, `ZeroSizeTypes`, etc.).
- Dependencies/integration: compares legacy and experimental constant interpreter behavior across C++17/C++20.
- Risks/study notes: this is a high-value study file for evaluator semantics and diagnostic wording; many comments call out known mismatches or prior crashes.

## `sources/llvm-project/clang/test/AST/ByteCode/atomic.c`
- Purpose: tests atomic builtins/macros in constant expressions for C, including known incompatibilities.
- Important symbols/config: `_Atomic` globals, `<stdatomic.h>`, many `_Static_assert`s over `__c11_atomic_is_lock_free`, `__atomic_is_lock_free`, `atomic_is_lock_free`, `__atomic_always_lock_free`; expected failures for unsupported sizes and one initializer quirk.
- Dependencies/integration: targets i686 freestanding GNU mode; compares old/new interpreters.
- Risks/study notes: comments mark one initializer diagnostic as partially wrong today, so this file documents current behavior rather than ideal semantics.

## `sources/llvm-project/clang/test/AST/ByteCode/atomic.cpp`
- Purpose: minimal C++ atomic constexpr acceptance test.
- Important symbols/config: `constexpr _Atomic(bool) B = true;` under C++11+; expected no diagnostics in both interpreters.
- Dependencies/integration: validates language-version gating for atomic constexpr support.
- Risks/study notes: deliberately tiny smoke test.

## `sources/llvm-project/clang/test/AST/ByteCode/bitfields.cpp`
- Purpose: constant-evaluator regression suite for bit-field initialization, assignment, overflow, compound ops, default member initializers, and non-constant bit widths.
- Important symbols/config: namespaces `Basic`, `Overflow`, `Compound`, `NonConstBitWidth`, `IncDecOverflow`; many `static_assert`s and expected diagnostics.
- Dependencies/integration: compares old/new interpreters in default and C++20 modes.
- Risks/study notes: good file for understanding value truncation and wraparound semantics in constexpr evaluation of bit-fields.

## `sources/llvm-project/clang/test/AST/ByteCode/builtin-bit-cast-bitfields.cpp`
- Purpose: deep regression suite for `__builtin_bit_cast` with bit-fields, endianness, vectors of `bool`, padding/indeterminate bits, nested structures, enums, and oversized/truncated fields.
- Important symbols/config: endian macro setup, generic `bit_cast`, helper templates `bits`/`bytes`, many `static_assert`s across namespaces (`Sanity`, `BitFields`, `BoolVectors`, `NestedStructures`, `Enums`, `IndeterminateBits`).
- Dependencies/integration: runs on several targets/ABIs because layout and endian behavior matter.
- Risks/study notes: this is ABI-sensitive and one of the most layout-heavy tests in the set; indeterminate-bit diagnostics are a major theme.

## `sources/llvm-project/clang/test/AST/ByteCode/builtin-bit-cast-long-double.cpp`
- Purpose: tests `__builtin_bit_cast` involving `long double`, including x86_64-specific padding/indeterminate-byte behavior.
- Important symbols/config: generic `bit_cast`, `round_trip`, `bytes` struct, x86_64-gated checks on byte layout and uninitialized padding reads, plus non-x86 fallback behavior.
- Dependencies/integration: target triple is central because long-double representation differs by ABI/endian.
- Risks/study notes: explicitly documents that some `long double` bytes are indeterminate on x86_64, so reading all 16 bytes in constexpr is invalid even when round-tripping the value is allowed.
