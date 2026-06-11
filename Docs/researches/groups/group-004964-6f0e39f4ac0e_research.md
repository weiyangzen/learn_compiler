## `sources/llvm-project/clang/lib/Sema/SemaARM.cpp`
Purpose: ARM/AArch64 target-specific semantic checks for builtins and attributes. This file is the dispatch and validation layer between parsed ARM intrinsics/attributes and Clang’s generic `Sema`, covering MTE, NEON/SVE/SME/MVE/CDE builtins, special registers, streaming-mode rules, coprocessor immediates, exclusive-load/store builtins, and several ARM-only attributes.

Important symbols/configuration:
- `SemaARM::BuiltinARMMemoryTaggingCall` enforces pointer/integer argument shapes for AArch64 MTE intrinsics and sometimes rewrites the call type from the pointer operand.
- `BuiltinARMSpecialReg` validates ACLE special-register string literals, including structured `cp...:...` / `S<op0>_<op1>_...` forms and AArch64 PSTATE immediate-write restrictions.
- `CheckImmediateArg`, `PerformNeonImmChecks`, `PerformSVEImmChecks` centralize immediate range/set validation using `ImmCheckType`.
- `getArmStreamingFnType`, `checkArmStreamingBuiltin`, `CheckSVEBuiltinFunctionCall`, `CheckSMEBuiltinFunctionCall`, `CheckNeonBuiltinFunctionCall` enforce SME/SVE streaming compatibility and immediate constraints.
- `CheckARMBuiltinExclusiveCall` performs the detailed semantics for `ldrex`/`strex`-style atomics: pointer qualification rewriting, allowed value categories/types, target size support, ARC ownership rejection, and return-type fixing.
- Attribute handlers include `handleBuiltinAliasAttr`, `handleNewAttr`, `handleCmseNSEntryAttr`, `handleInterruptAttr`, `handleInterruptSaveFPAttr`, plus SME definition validation in `CheckSMEFunctionDefAttributes`.
- Multiple tables are generated from `.inc` files such as `arm_sme_streaming_attrs.inc`, `arm_sve_sema_rangechecks.inc`, `arm_neon.inc`, and alias tables.

Dependencies:
- Heavy use of core `Sema` services: implicit conversions, constant-argument evaluators, assignment constraint checking, and diagnostics.
- Depends on `ASTContext`, `TargetInfo`, `FunctionProtoType` SME attribute bits, `BuiltinInfo`, and target builtin ID namespaces `ARM` / `AArch64`.
- Generated include tables are critical; much behavior is data-driven rather than handwritten.

Integration role:
- This is the semantic choke point for ARM-family frontend builtins before IR lowering/codegen.
- It normalizes call ASTs (`setArg`, `setType`) so downstream stages see target-correct types and qualifiers.
- It also links target features, language attributes, and function-type SME state into builtin legality.

Risks:
- Several paths are table-driven via `.inc`; correctness depends on consistency between generated metadata and these validators.
- `CheckNeonBuiltinFunctionCall` contains a comment marking one type-code check as “effectively dead code”, which is a maintenance smell.
- Streaming-mode logic is subtle: feature-expression parsing, locally streaming attrs, and SME/SVE dual-mode builtins can drift from backend expectations.
- Special-register validation intentionally only partially validates some named forms; hardware/backend may reject cases sema accepts.

Study notes:
- Read the file in layers: MTE/special regs first, then immediate-check helpers, then SVE/SME streaming enforcement, then exclusive atomics, then attribute handling.
- The `.inc` inclusions define much of the target surface area; understanding those generated tables is necessary to see full coverage.
- Watch how semantic checks often both validate and mutate AST node types, not just diagnose.

## `sources/llvm-project/clang/lib/Sema/SemaAVR.cpp`
Purpose: minimal AVR-specific semantic handling for interrupt-related attributes.

Important symbols/configuration:
- `SemaAVR::handleInterruptAttr` and `handleSignalAttr` are near-parallel handlers for AVR `interrupt` and `signal`.
- Both require the subject to be a function/method, zero arguments, and `void` return type.
- Diagnostics use `warn_interrupt_signal_attribute_invalid` with AVR-specific selector values.

Dependencies:
- Uses generic attribute helpers from `Sema`: `isFuncOrMethodForAttrSubject`, `hasFunctionProto`, `getFunctionOrMethodNumParams`, `getFunctionOrMethodResultType`, and `handleSimpleAttribute`.
- Relies on parsed attribute metadata in `ParsedAttr`.

Integration role:
- Provides target-specific semantic constraints that generic attribute parsing cannot express.
- Keeps AVR interrupt ABI assumptions enforced at declaration time.

Risks:
- Extremely small surface area, but duplicated logic between `interrupt` and `signal` means changes must stay synchronized.
- It warns and returns rather than transforming declarations, so diagnostics quality is the main correctness point.

Study notes:
- This file is a good contrast with `SemaARM.cpp`: same target-specific sema pattern, but limited to declaration attributes instead of builtin calls.

## `sources/llvm-project/clang/lib/Sema/SemaAccess.cpp`
Purpose: C++ access-control engine for members, base classes, friendship, delayed dependent checks, and diagnostics. This is the core implementation behind `private`/`protected` semantics in name lookup, overload resolution follow-up, ctor/dtor access, base conversions, and friend declarations.

Important symbols/configuration:
- Local `AccessResult` (`AR_accessible`, `AR_inaccessible`, `AR_dependent`) mirrors `Sema` but excludes delayed state.
- `EffectiveContext` computes the privileged context stack of enclosing records/functions, including nested classes, friend functions, local classes, and implicit deduction guides.
- `AccessTarget` extends `AccessedEntity` with instance-context tracking, declaring-class resolution, and suppression/restoration helpers for pointer-to-member vs object access rules.
- `IsDerivedFromInclusive`, `MatchesFriend`, `GetFriendKind`, `GetProtectedFriendKind`, `HasAccess`, and `FindBestPath` implement the actual standard-driven access search over inheritance and friendship.
- `CheckAccess` / `CheckEffectiveAccess` are the main gates, handling delayed diagnostics and dependent contexts.
- Public `Sema` entrypoints include `CheckUnresolvedLookupAccess`, `CheckDestructorAccess`, `CheckConstructorAccess`, `CheckBaseClassAccess`, `CheckFriendAccess`, `CheckAddressOfMemberAccess`, `CheckLookupAccess`, and `IsSimplyAccessible`.

Dependencies:
- Depends on many AST nodes: `DeclCXX`, inheritance graphs, friend declarations, ObjC ivars, requires-expression bodies, templates, and overload expressions.
- Uses `DelayedDiagnostic` and `DependentDiagnostic` infrastructure to postpone access checks until a declaration or template instantiation context is known.
- Works closely with `ASTContext` canonicalization and type substitution.

Integration role:
- Centralizes access semantics for nearly every C++ semantic path that can name a member or convert across inheritance.
- Bridges parser/lookup results (`DeclAccessPair`, `LookupResult`) into final diagnostics or deferred checks.
- Also handles Objective-C ivar accessibility in `IsSimplyAccessible`, so it is not purely C++.

Risks:
- The logic is intentionally conservative in multiple `MightInstantiateTo` helpers; dependent/template cases may delay more than strictly necessary.
- Protected-member rules are subtle and spread across direct access, instance-context handling, and special diagnostics.
- There are explicit compatibility quirks for MSVC (`IsMicrosoftUsingDeclarationAccessBug`, static-member protected pointer-to-member behavior), which can complicate reasoning.
- Many algorithms assume canonical declarations and carefully maintained invariants; small refactors could silently break access path computation.

Study notes:
- Read top-down: `EffectiveContext` and `AccessTarget` first, then friendship matching, then `HasAccess`, then `FindBestPath`, then diagnostics, then the public `Sema` wrappers.
- The comments around [M1]-[M4] / [B1]-[B4] are the key map from standard wording to algorithm.
- Distinguish “natural access” of a member from access modified by inheritance paths; that split drives much of the implementation.

## `sources/llvm-project/clang/lib/Sema/SemaAttr.cpp`
Purpose: semantic handling for non-trivial attributes and pragma-driven declaration state. This file applies implicit attributes from pragmas, manages pragma stacks, validates pragma attribute matchers, and performs several attribute inference passes for GSL/lifetime/nullability-related annotations.

Important symbols/configuration:
- `PragmaStackSentinelRAII` brackets per-scope pragma stack state for vtor disp, data/code sections, strict GS, etc.
- `AddAlignmentAttributesForRecord`, `AddMsStructLayoutForRecord` convert active `#pragma pack`, `#pragma options align`, `#pragma ms_struct`, `vtordisp` state into implicit record attributes.
- `inferGslPointerAttribute`, `inferGslOwnerPointerAttribute`, `inferLifetimeBoundAttribute`, `inferLifetimeCaptureByAttribute`, `inferNullableClassAttribute` implement std-library-specific annotation inference.
- Pragma handlers cover alignment/packing, section placement, floating-point behavior, MS pragmas (`comment`, `detect_mismatch`, `alloc_text`, `optimize`, `function`, `init_seg`, segment stacks), visibility stacks, and `#pragma clang attribute`.
- `ConstantFoldAttrArgs` eagerly folds attribute arguments into `ConstantExpr`.
- `ActOnPragmaAttributeAttribute` validates subject-matcher sets, including contradiction detection between parent/sub-rules and negated sub-rules.
- `checkCommonAttributeFeatures` is a reusable front-end filter for attribute language support, subject applicability, mutual exclusion, target support, and arg counts.

Dependencies:
- Uses `ASTConsumer` for top-level pragma-generated decl injection.
- Strong ties to `LangOptions`, `TargetInfo`, `Preprocessor`, lexer token utilities, attribute metadata tables (`AttrSubMatchRulesList.inc`), and many AST attribute classes.
- Lifetime inference depends on `clang/Analysis/Analyses/LifetimeSafety/LifetimeAnnotations.h`.

Integration role:
- Acts as the main semantic bridge from pragmas and attribute syntax to AST attributes and current-semantic-state stacks.
- Injects implicit attributes that later influence layout, codegen, warnings, and analyses.
- The std-library inference helpers enrich APIs without requiring explicit source annotations.

Risks:
- This file mixes many unrelated concerns; local changes can have broad semantic fallout.
- Several behaviors are target- or pragma-dialect-specific (`XLPragmaPack`, Microsoft ABI, Apple/visibility behavior), increasing configuration complexity.
- Attribute inference for standard-library names is heuristic and name-based; it must stay aligned with library conventions.
- Pragma stack mismatch handling and include-delayed diagnostics are stateful and easy to regress.

Study notes:
- Separate “stateful pragma stack management” from “attribute inference” when reading.
- The `#pragma clang attribute` matcher logic is worth studying independently; it performs nontrivial rule normalization and fix-it production.
- Watch for places where the file only records semantic state now and actual AST attribute attachment happens later (`AddPragmaAttributes`, `AddRangeBasedOptnone`, `AddSectionMSAllocText`).

## `sources/llvm-project/clang/lib/Sema/SemaAvailability.cpp`
Purpose: diagnose uses of deprecated, unavailable, and partially available declarations, including delayed diagnostics, Objective-C-specific behavior, and unguarded-availability analysis for `@available` / `__builtin_available`.

Important symbols/configuration:
- `getAttrForPlatform` selects the best `AvailabilityAttr` for the current target platform/environment, respecting inferred effective attrs and app-extension platform spelling.
- `Sema::ShouldDiagnoseAvailabilityOfDecl` computes effective availability, following typedef underlying types, ObjC interface definitions, enum constants to enums, and `+new` to `-init`.
- `ShouldDiagnoseAvailabilityInContext` suppresses diagnostics when the enclosing declaration context is equally/more restricted, with special handling for HLSL, ObjC implementations, and macro-generated Foundation enum typedef patterns.
- `DoEmitAvailabilityWarning` is the main emitter for deprecated/unavailable/not-yet-introduced diagnostics, messages, fix-its, and notes.
- `DiagnoseUnguardedAvailability` is a recursive AST visitor that tracks nested `if (@available(...))` / `if (__builtin_available(...))` guards via `AvailabilityStack` and warns on unguarded uses.
- Helper pieces: `createAttributeInsertion`, `tryParseObjCMethodName`, `findEnclosingDeclToAnnotate`, `StmtUSEFinder`, `LastDeclUSEFinder`, and `extractAvailabilityExpr`.

Dependencies:
- Relies on `AvailabilityAttr`, `DeprecatedAttr`, `UnavailableAttr`, target triple/environment info, Objective-C AST nodes, delayed diagnostics, and `FunctionScopeInfo`.
- Uses `Preprocessor` macro queries to offer `API_AVAILABLE(...)` fix-its when possible.
- Traversal code depends on `DynamicRecursiveASTVisitor`.

Integration role:
- Central availability-diagnostics policy for declaration references across C++, C, Objective-C, and HLSL.
- Integrates target deployment version, platform environment, enclosing-decl availability, and control-flow guards into a unified warning/error pipeline.
- Supports both immediate reference checks and deferred function-body analysis for partial availability.

Risks:
- Behavior is highly target-specific, especially Apple platform/environment and HLSL rules.
- Availability context suppression is subtle; wrong suppression can either spam diagnostics or miss real deployment issues.
- Fix-it generation depends on source shapes, macro availability, and statement-range heuristics; it is useful but fragile.
- The unguarded-availability analysis is flow-structure-aware only for explicit availability `if` patterns, not arbitrary control/data flow.

Study notes:
- Read in two passes: first the direct diagnosis path (`ShouldDiagnoseAvailabilityOfDecl` + `DoEmitAvailabilityWarning`), then the AST visitor for unguarded availability.
- The distinction between `ReferringDecl` and `OffendingDecl` matters: diagnostics may point at a related decl carrying the effective attribute.
- ObjC support is deeply embedded; availability here is not just a generic attribute warning system.

## `sources/llvm-project/clang/lib/Sema/SemaBPF.cpp`
Purpose: BPF target-specific semantic checks for BTF/preserve-access-index builtins and the `preserve_access_index` attribute.

Important symbols/configuration:
- `CheckBPFBuiltinFunctionCall` validates exactly four BPF builtins:
  - `__builtin_preserve_field_info`
  - `__builtin_btf_type_id`
  - `__builtin_preserve_type_info`
  - `__builtin_preserve_enum_value`
- `isValidPreserveFieldInfoArg`, `isValidPreserveTypeInfoArg`, `isValidPreserveEnumValueArg` encode operand-shape rules for relocatable BTF metadata queries.
- Return types are rewritten to `unsigned int` or `unsigned long` depending on builtin kind.
- `handlePreserveAIRecord` recursively adds `BPFPreserveAccessIndexAttr` to all fields and nested records.
- `handlePreserveAccessIndexAttr` applies the explicit attribute to the record and recursively propagates the implicit form below it.

Dependencies:
- Uses AST node shape checks (`MemberExpr`, `ArraySubscriptExpr`, `DeclRefExpr`, `UnaryOperator`, `CStyleCastExpr`, enum declarations).
- Relies on integer constant evaluation for builtin flag arguments.
- Depends on BPF builtin IDs and BPF-specific diagnostics.

Integration role:
- Ensures BPF CO-RE/BTF-related builtins arrive in later stages with semantically valid operand shapes.
- The recursive attribute propagation prepares record trees for backend/debug-info style relocation processing.

Risks:
- Some decisions are intentionally deferred to the backend, especially array-element field-access ambiguity in `isValidPreserveFieldInfoArg`.
- Validation is shape-based and narrow; semantic drift between frontend checks and backend expectations would be easy to introduce.
- Recursive attribute propagation touches nested declarations broadly, so declaration-tree assumptions matter.

Study notes:
- This file is small but very ABI/tooling-relevant: these builtins exist to preserve type/field metadata for BPF loaders and relocations.
- The enum-value builtin is the strictest path and a good example of sema encoding a very specific canonical source pattern.

## `sources/llvm-project/clang/lib/Sema/SemaBase.cpp`
Purpose: shared base utilities for target-specific sema helpers, especially diagnostic emission with CUDA/GPU deferred-diagnostic support.

Important symbols/configuration:
- `SemaBase` stores `SemaRef` and exposes convenience accessors: `getASTContext`, `getDiagnostics`, `getLangOpts`, `getCurContext`.
- `ImmediateDiagBuilder::~ImmediateDiagBuilder` finalizes deferred immediate diagnostics by routing emission through `SemaRef.EmitDiagnostic`.
- `PDiag` builds `PartialDiagnostic` instances against `Sema`’s diagnostic allocator.
- `SemaDiagnosticBuilder` operator overload and `AddFixItHint` dispatch either to an immediate diagnostic or into `DeviceDeferredDiags`.
- `Diag(SourceLocation, unsigned)` decides whether to emit immediately or defer for CUDA host/device contexts based on `LangOpts.CUDA`, `GPUDeferDiag`, diagnostic deferrability, and current error/defer state.
- `DiagCompat` maps compatibility diagnostics through `DiagnosticIDs::getCXXCompatDiagId`.

Dependencies:
- Depends on `Sema`, `SemaCUDA`, `DiagnosticIDs`, and the `DeviceDeferredDiags` map keyed by canonical function declarations.
- This file is infrastructure for the other `Sema*` helpers rather than a standalone semantic domain.

Integration role:
- Provides the common base behavior used by target-specific semantic classes such as `SemaARM`, `SemaAVR`, and `SemaBPF`.
- Centralizes the “immediate vs deferred” diagnostic choice so target-specific code can call `Diag(...)` uniformly.

Risks:
- Diagnostic lifetime/ownership is subtle: builders must not escape, and destructor-based emission depends on correct usage patterns.
- CUDA deferral behavior changes whether an error is immediate; target-specific callers rely on this abstraction being correct.
- Bugs here would affect many sema subsystems, not just one target.

Study notes:
- This file is small but foundational: it explains why target-specific sema code can emit diagnostics without knowing whether they should be delayed for host/device analysis.
- Read together with callers in target sema files to see how `Diag(...)` and `PDiag(...)` are intended to be used.
