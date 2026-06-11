## `sources/llvm-project/clang/include/clang/Basic/DiagnosticASTKinds.td`
- Purpose: TableGen source for `AST` diagnostics, dominated by constant-evaluation notes plus AST/ODR/module-layout/ABI/inline-asm warnings and errors.
- Important symbols/config: top-level `let Component = "AST"`, scoped `CategoryName` blocks (`Inline Assembly Issue`, `VTable ABI Issue`), reusable `TextSubstitution`s like `access_kind*`, and many parameterized formatters via `%select`, `%plural`, `%enum_select`.
- Dependencies/integration: relies on Clang diagnostic TableGen classes/macros such as `Note`, `Warning`, `Error`, `InGroup`, `DefaultIgnore`, `DefaultError`, `ShowInSystemHeader`; feeds generated diagnostic IDs/messages consumed by AST/Sema/import/module code.
- Risks/study notes: message correctness is tightly coupled to argument ordering and enum values used by emitters; many diagnostics encode language-version conditions in text, so call sites must pass matching selector values or diagnostics become misleading.

## `sources/llvm-project/clang/include/clang/Basic/DiagnosticAnalysis.h`
- Purpose: thin public header for analysis-library diagnostics.
- Important symbols/config: only includes `clang/Basic/Diagnostic.h` and generated `DiagnosticAnalysisInterface.inc`; guarded by `LLVM_CLANG_BASIC_DIAGNOSTICANALYSIS_H`.
- Dependencies/integration: this is the stable include point clients use instead of including generated files directly.
- Risks/study notes: almost all behavior lives in the generated `.inc`; this file matters mainly as API surface and include dependency anchor.

## `sources/llvm-project/clang/include/clang/Basic/DiagnosticCategories.h`
- Purpose: declares enum types for diagnostic categories and groups.
- Important symbols/config: `enum DiagCategory` is built from `DiagnosticGroups.inc` under `GET_CATEGORY_TABLE`/`CATEGORY`; `enum class Group` is built from `DIAG_ENTRY`; terminators are `DiagCat_NUM_CATEGORIES` and `NUM_GROUPS`.
- Dependencies/integration: depends entirely on generated `DiagnosticGroups.inc`; provides compile-time identifiers used wherever categories/groups are referenced.
- Risks/study notes: enum order is generation-defined, so any code depending on numeric stability would be fragile; the file intentionally mirrors generator output instead of hand-maintained lists.

## `sources/llvm-project/clang/include/clang/Basic/DiagnosticCategories.td`
- Purpose: TableGen category definitions reused by diagnostic-kind files.
- Important symbols/config: defines only three category classes, `CatInlineAsm`, `CatSourceMgr`, and `CatBackend`, each as `DiagCategory<"...">`.
- Dependencies/integration: these category classes are referenced later in frontend/backend diagnostic definitions to tag emitted diagnostics.
- Risks/study notes: small file, but category spelling is ABI-like for tooling/docs because other diagnostics refer to these names textually.

## `sources/llvm-project/clang/include/clang/Basic/DiagnosticComment.h`
- Purpose: thin public header for comment/documentation diagnostics.
- Important symbols/config: includes `Diagnostic.h` plus generated `DiagnosticCommentInterface.inc`; normal include guard only.
- Dependencies/integration: exposes generated comment-diagnostic IDs/messages to comment parser / documentation handling code.
- Risks/study notes: same wrapper pattern as other `Diagnostic*.h` files; useful mainly to map subsystem-to-generated interface.

## `sources/llvm-project/clang/include/clang/Basic/DiagnosticCommentKinds.td`
- Purpose: TableGen definitions for documentation/comment parsing diagnostics under component `Comment`.
- Important symbols/config: nested `let CategoryName = "Documentation Issue"`; diagnostics cover HTML parsing/semantics, command misuse, `\param`, `\tparam`, `\returns`, deprecation sync, inline commands, verbatim blocks, and unknown command handling; most are `DefaultIgnore` warnings in documentation groups.
- Dependencies/integration: uses `InGroup<Documentation*>` warning groups, `%select` and `%enum_select` formatting, and note/warning pairing for previous locations and suggestions.
- Risks/study notes: heavily UX-oriented; emitter code must provide the right enum discriminants (`CallableKind`, `DeclContainerKind`, `DocCommandKind`) or help text becomes nonsensical. The default-ignore posture means tooling/tests often need explicit warning enabling.

## `sources/llvm-project/clang/include/clang/Basic/DiagnosticCommonKinds.td`
- Purpose: broad shared diagnostic pool for lexing, parsing, sema/frontend glue, targets, modules, source manager, API notes, OpenMP/OpenCL, analyzer, and common constant-expression helpers.
- Important symbols/config: `let Component = "Common"`; shared substitutions like `select_constexpr_spec_kind` and `duplicate_declspec`; category blocks such as `Lexical or Preprocessor Issue`, `Parse Issue`, `Nullability Issue`, `Inline Assembly Issue`; mixes `Error`, `Warning`, `Extension`, `ExtWarn`, `Remark`, and fatal/default policies.
- Dependencies/integration: central dependency for many subsystems because it hosts generic messages and warning-group wiring (`DiagGroup`, `DefaultFatal`, `NoSFINAE`, feature-compat groups, etc.).
- Risks/study notes: this file is dense and cross-cutting; changes can affect many unrelated tests. Several diagnostics intentionally share text through substitutions, so a wording change may fan out widely. Good study entry points are the helper substitutions and the category-scoped clusters.

## `sources/llvm-project/clang/include/clang/Basic/DiagnosticCrossTU.h`
- Purpose: thin public header for Cross Translation Unit diagnostics.
- Important symbols/config: includes `Diagnostic.h` and generated `DiagnosticCrossTUInterface.inc`; standard guard.
- Dependencies/integration: used by CTU import/index code as the stable access point for generated diagnostic IDs.
- Risks/study notes: like the other wrapper headers, it carries no logic; the subsystem boundary is the important information.

## `sources/llvm-project/clang/include/clang/Basic/DiagnosticCrossTUKinds.td`
- Purpose: TableGen diagnostics for CTU index parsing, invocation-list parsing, AST import compatibility, and import-threshold remarks.
- Important symbols/config: `let Component = "CrossTU"`; notable diagnostics include `err_ctu_error_opening`, parse-format errors for index/YAML invocation lists, `warn_ctu_incompat_triple`, `warn_ctu_incompat_lang`, and both warning/error forms of import failure.
- Dependencies/integration: depends on warning groups `CrossTU` and `CrossTURemarks`; messages assume specific external file formats (`<USR-Length>:<USR> <File-Path>`, YAML mapping syntax).
- Risks/study notes: format strings document file-format contracts inline, so they double as user-facing spec fragments. Any format drift in CTU tooling must update these diagnostics to stay accurate.

## `sources/llvm-project/clang/include/clang/Basic/DiagnosticDocs.td`
- Purpose: documentation metadata for diagnostic flag docs generation, not runtime diagnostics.
- Important symbols/config: `GlobalDocumentation` contains a large reStructuredText/CSS intro block for generated docs; `defvar GCCWriteStringsDocs` and `defvar NanInfDisabledDocs` provide reusable prose snippets.
- Dependencies/integration: intended for `clang-tblgen -gen-diag-docs`; the embedded text references generated warning-group docs and roles like `:warning:`.
- Risks/study notes: mostly build-time content; breakage here is documentation-generation breakage, not compiler runtime behavior. The explicit “do not edit generated file by hand” text is part of emitted docs, not a source-generation guard here.

## `sources/llvm-project/clang/include/clang/Basic/DiagnosticDriver.h`
- Purpose: thin public header for driver diagnostics.
- Important symbols/config: includes `Diagnostic.h` and generated `DiagnosticDriverInterface.inc`.
- Dependencies/integration: the clang driver includes this to get generated diagnostic enums/interfaces without touching generated artifacts directly.
- Risks/study notes: no logic; research value is in pairing it with `DiagnosticDriverKinds.td`.

## `sources/llvm-project/clang/include/clang/Basic/DiagnosticDriverKinds.td`
- Purpose: very large TableGen file defining driver-layer diagnostics for argument parsing, toolchain discovery, target/offload/GPU config, modules, deployment targets, sanitizer/runtime selection, HLSL/SYCL/OpenMP, and many platform-specific options.
- Important symbols/config: `let Component = "Driver"`; hundreds of `err_drv_*` / `warn_drv_*` IDs, heavy use of `InGroup<OptionIgnored>` and similar groups, plus `DefaultFatal`, `DefaultError`, `DefaultIgnore`, and detailed `%select`-based message templating.
- Dependencies/integration: consumed by the clang driver command-line processing path; messages encode many concrete option names and compatibility rules, effectively mirroring driver policy.
- Risks/study notes: this file is policy-heavy and churn-prone. Diagnostics often capture precise CLI spelling and compatibility matrices, so option renames or behavioral changes require synchronized message updates. Good study slices are GPU/offload errors, module-driver remarks, and “unused/ignored argument” warnings.

## `sources/llvm-project/clang/include/clang/Basic/DiagnosticError.h`
- Purpose: C++ adapter that stores a Clang diagnostic inside `llvm::Error`.
- Important symbols/config: class `clang::DiagnosticError : llvm::ErrorInfo<DiagnosticError>` with `log`, `getDiagnostic`, static `create`, static `take`, `convertToErrorCode`, `static char ID`, and payload `PartialDiagnosticAt Diag`.
- Dependencies/integration: depends on `clang/Basic/PartialDiagnostic.h`, `llvm/Support/Error.h`, and `std::optional`; bridges code that prefers `llvm::Error` transport with code that ultimately emits via `DiagnosticsEngine`.
- Risks/study notes: `take` consumes matching `DiagnosticError` instances via `llvm::handleErrors`, so callers must understand `llvm::Error` move semantics. `log()` intentionally discards detail, meaning the rich diagnostic only survives if consumers extract and emit it explicitly.

## `sources/llvm-project/clang/include/clang/Basic/DiagnosticFrontend.h`
- Purpose: thin public header for frontend diagnostics.
- Important symbols/config: includes `Diagnostic.h` and generated `DiagnosticFrontendInterface.inc`.
- Dependencies/integration: stable include surface for frontend/generated diagnostics.
- Risks/study notes: same generated-wrapper pattern as Analysis/Comment/CrossTU/Driver headers.

## `sources/llvm-project/clang/include/clang/Basic/DiagnosticFrontendKinds.td`
- Purpose: TableGen diagnostics for frontend actions, backend pass-through reporting, module/PCH loading, verification mode, codegen ABI checks, instrumentation/profile feedback, plugin loading, OpenMP offloading, CIR, and other frontend/runtime coordination issues.
- Important symbols/config: defines `BackendInfo : CatBackend, ShowInSystemHeader`; `let Component = "Frontend"`; category block `Codegen ABI Check` and `Instrumentation Issue`; many backend-facing diagnostics are generic `%0` passthroughs tagged with `BackendInfo`.
- Dependencies/integration: uses categories from `DiagnosticCategories.td` (`CatInlineAsm`, `CatSourceMgr`, `CatBackend`), many warning groups, and supports frontend features like `-verify`, modules, symbol graph extraction, profile data, and experimental CIR.
- Risks/study notes: this file is the junction between driver/front-end orchestration and backend-produced text. Generic `%0` diagnostics are flexible but easy to misuse if upstream producers do not supply precise text. The `-verify` diagnostics are especially test-sensitive because they define Clang’s expected-diagnostic test harness behavior.
