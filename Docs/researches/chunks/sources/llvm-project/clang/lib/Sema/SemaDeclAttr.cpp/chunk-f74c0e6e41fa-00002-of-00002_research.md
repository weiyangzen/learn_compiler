## `sources/llvm-project/clang/lib/Sema/SemaDeclAttr.cpp`

Partial chunk covering late attribute handling in Clang Sema.

**Purpose:** Implements semantic processing for declaration attributes: validating parsed attributes, merging duplicate-compatible attributes, dispatching each `ParsedAttr` kind to its handler, applying post-processing checks, and emitting delayed diagnostics after declaration parsing.

**Important symbols and behavior:**

- `Sema::mergeModularFormatAttr` / `handleModularFormat`
  - Validates `modular_format` arguments: first must be identifier, second and later must be string literals.
  - Rejects duplicate aspect strings.
  - Sorts aspects before storing.
  - Rejects conflicting duplicate attributes via `modularFormatAttrsEquiv`.

- `MustDelayAttributeArguments`
  - Decides whether attribute arguments must be delayed until template instantiation.
  - Relevant for attributes accepting expression packs or value-dependent expressions.

- `Sema::mergePersonalityAttr` / `handlePersonalityAttr`
  - Ensures `personality` attribute argument refers to a `FunctionDecl`.
  - Drops and replaces mismatched existing personality attributes after diagnostics.

- `ProcessDeclAttribute`
  - Central dispatch point for a single declaration attribute.
  - Handles invalid, ignored, unknown, target-inapplicable, C++11/C23 appertainment, HLSL incompatibility, delayed arguments, common feature checks, and type-attribute fallback.
  - Large switch maps `ParsedAttr::AT_*` values to target-specific or generic handlers.
  - Integrates target/language subsystems: `S.ARM()`, `S.X86()`, `S.AMDGPU()`, `S.AVR()`, `S.BPF()`, `S.Wasm()`, `S.ObjC()`, `S.SYCL()`, `S.OpenCL()`, `S.HLSL()`, `S.Swift()`.

- `Sema::ProcessDeclAttributeList`
  - Applies a list of attributes, then performs cross-attribute validation.
  - Checks `weakref` requires `alias`.
  - Validates OpenCL/AMDGPU kernel-only attributes.
  - Restricts CUDA/HIP deduction guide target attributes.
  - Rejects constructor/destructor attributes on CUDA device code unless allowed.
  - Revalidates Objective-C designated initializers after all attrs are processed.

- `Sema::ProcessDeclAttributes`
  - Applies attributes from multiple declarator locations in source order.
  - Handles legacy “sliding” of some standard attributes from decl position to decl-spec/type processing.
  - Adds pragma attributes and API-note-derived attributes afterward.

- `Sema::DiagnoseUnknownAttribute`
  - Produces unknown-attribute diagnostics.
  - Supports corrected scope/name suggestions and fix-its.

- `DeclClonePragmaWeak`, `DeclApplyPragmaWeak`, `ProcessPragmaWeak`
  - Implements `#pragma weak`.
  - Can clone extern C function/variable declarations and attach implicit `AliasAttr` / `WeakAttr`.
  - Inserts cloned decls into translation-unit scope.

- Delayed diagnostics:
  - `isForbiddenTypeAllowed`
  - `handleDelayedForbiddenType`
  - `Sema::PopParsingDeclaration`
  - `Sema::redelayDiagnostics`
  - These emit or suppress delayed availability, access, and forbidden-type diagnostics after declaration parsing succeeds.

- Late attribute actions:
  - `Sema::ActOnCleanupAttr`
    - Verifies cleanup function parameter compatibility with pointer-to-variable type.
  - `Sema::ActOnInitPriorityAttr`
    - Requires the target variable’s element/base type to be a record type.

**Dependencies visible in chunk:**

- Clang AST/Sema types: `Decl`, `NamedDecl`, `FunctionDecl`, `VarDecl`, `ParmVarDecl`, `DeclaratorDecl`, `TypeAliasDecl`, `CXXDeductionGuideDecl`, `ObjCMethodDecl`, `DelayedDiagnosticPool`.
- Attribute classes: many generated `*Attr` classes such as `ModularFormatAttr`, `PersonalityAttr`, `WeakRefAttr`, `AliasAttr`, `CUDADeviceAttr`, `ReqdWorkGroupSizeAttr`, `UnavailableAttr`, `CleanupAttr`, `InitPriorityAttr`.
- LLVM utilities: `StringRef`, `ArrayRef`, `MutableArrayRef`, `SmallVector`, `DenseSet`, `llvm::sort`, `llvm::equal`.
- Diagnostics: extensive use of `diag::*` IDs and `Sema::Diag`.
- Target/language option state from `LangOpts`, `TargetInfo`, and target-specific Sema helper objects.

**Integration role:**

This chunk is the main semantic routing layer between parsed attribute syntax and AST attribute attachment. It bridges generic parsing (`ParsedAttr`) with target-specific semantic validation, AST mutation via `addAttr`, delayed template-dependent handling, pragma/API-note integration, and declaration-level consistency checks that cannot be expressed locally on a single attribute.

**Risks and sharp edges:**

- `ProcessDeclAttribute` is a very large switch; adding attributes requires correct placement plus awareness of common checks, type-attribute fallback, target gating, and delayed-argument behavior.
- Attribute processing order is significant, especially for Objective-C method family/designated initializer logic and source-order application in `ProcessDeclAttributes`.
- Legacy sliding behavior for standard/type attributes is compatibility-sensitive.
- Some checks are explicitly marked FIXME because they should be TableGen-driven but are manually enforced here.
- `DeclClonePragmaWeak` has FIXME notes around declaration checking, mangling, qualifier info, and declaration context.
- CUDA/HIP, OpenCL, AMDGPU, HLSL, Objective-C, Swift, and ABI/calling-convention attributes all meet in this dispatcher, so changes can affect multiple language modes or targets.

**Study notes:**

- Start with `ProcessDeclAttributes` for attribute source ordering.
- Then follow `ProcessDeclAttributeList` for cross-attribute validation.
- Use `ProcessDeclAttribute` as the central map from `ParsedAttr::AT_*` enum values to concrete semantic handlers.
- For a new attribute, study whether it is decl-only, type-like, target-specific, delayed-template-sensitive, or requires merge/conflict behavior.
- For ABI/binary-relevant behavior, focus on calling convention cases, weak/alias handling, `visibility`, `section`, `target`, `code_model`, CUDA/OpenCL/AMDGPU kernel attributes, Swift parameter ABI attrs, and `personality`.
