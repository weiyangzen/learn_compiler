## `sources/llvm-project/clang/lib/Sema/SemaDecl.cpp`

Partial view of Clang semantic analysis for declarations, covering variable initialization, parameter/function declaration handling, tag/record/enum creation, and early field validation.

**Purpose:** This chunk implements major `Sema` actions that turn parsed declarations into checked AST declarations. It validates initializers, deduces `auto`, applies language/target rules, attaches attributes, manages function-definition scope state, and diagnoses malformed declarations.

**Important symbols and logic:**
- `CheckSelfReference` / `SelfReferenceChecker`: warns on variable initializers that reference the variable being initialized, with special handling for references, static locals, records, member expressions, copy construction, `std::move`, compound assignment, and lambdas in operator calls.
- `Sema::deduceVarTypeFromInitializer` and `DeduceVariableDeclarationType`: implement `auto` / deduced template specialization deduction from initializers, including init-capture errors, C23 `auto` array restrictions, Objective-C debugger `UnknownAny` coercion, decomposition array handling, ARC/OpenCL/HLSL address-space follow-up, and redeclaration merging.
- `checkNonTrivialCUnion*` visitors: diagnose C unions containing non-trivial ARC/ptrauth/default-init/copy/destruct behavior. These traverse arrays, records, nested unions, and skip unavailable fields.
- `AddInitializerToDecl`: central variable initializer pipeline. It rejects illegal initializers, deduces types, checks complete/non-abstract types, handles language-specific restrictions for modules, OpenCL, HLSL, CUDA-related later checks, `dllimport`, header units, static data members, constant initialization, non-trivial C unions, init style, OpenMP/OpenACC hooks, and final declaration completion.
- `ActOnUninitializedDecl`: handles declarations without explicit initializers, including decomposition errors, constexpr/static data member rules, OpenCL constant requirements, loader-uninitialized rules, tentative definitions, incomplete arrays, references needing init, default initialization, and HLSL pipeline-initialized variables.
- `CheckCompleteVariableDeclaration`: performs post-initializer checks: OpenCL block init requirements, branch-protected scopes, missing global variable declaration warnings, constant initialization / `constinit` / global constructor diagnostics, section pragma application, module initializers, destructor finalization, and structured binding completion.
- `FinalizeDeclaration`, `FinalizeDeclaratorGroup`, `BuildDeclaratorGroup`: final declaration bookkeeping, deferred analysis warnings, pragma section attributes, dll/TLS checks, document comments, declarator-group restrictions for decompositions and non-deduced `auto`, and cross-declarator `auto` deduction consistency.
- Function handling:
  - `ActOnParamDeclarator`, `CheckParameter`, `BuildParmVarDeclForTypedef`: validate parameter storage classes, explicit object parameters, redeclarations, ARC lifetimes, OpenCL address spaces, ObjC by-value object errors, ptrauth, PPC MMA, HLSL resource arrays.
  - `ActOnStartOfFunctionDef`, `ActOnFinishFunctionBody`: enter/exit function semantic context, redefinition checks, function body skipping, lambda reconstruction, return type completeness, parameter scope injection, header-unit restrictions, exception spec resolution, dllimport checks, SYCL kernel entry point transformations, coroutine checks, NRVO, missing prototype diagnostics, constexpr validation, naked function restrictions, invalid jump analysis, availability diagnostics, and deferred device diagnostics.
  - `AddKnownFunctionAttributes`: maps known builtins and replaceable allocation functions to implicit attributes such as `format`, `callback`, `const`, `nonnull`, `nothrow`, `pure`, CUDA host/device, `alloc_size`, `alloc_align`, plus lifetime inference.
- Tag/type handling:
  - `ActOnTag`, `ActOnTagStartDefinition`, `ActOnTagFinishDefinition`, `ActOnDuplicateDefinition`, `ActOnTagDefinitionError`: create/redeclare/use enum/record/class tags, validate enum underlying types, handle friend/reference/dependent lookups, C/C++ redeclaration compatibility, C++ tag mismatch warnings, module/private handling, skipped duplicate definitions, packed/alignment pragmas, injected class names, visibility, API notes, and structural compatibility recovery.
  - `CheckEnumUnderlyingType`, `CheckEnumRedeclaration`, `isAcceptableTagRedeclaration`: enforce enum base type and redeclaration consistency.
- Field handling:
  - `VerifyBitField`, `ActOnField`, `HandleField`, `CheckFieldDecl`: validate member fields, bit-field widths, duplicate members, incomplete/sizeless types, address spaces, OpenCL forbidden field types, variably modified fields, abstract fields, `mutable`, union restrictions, and anonymous bit-field qualifiers.

**Dependencies and integration role:**
- Heavily depends on Clang AST/Sema infrastructure: `Decl`, `VarDecl`, `FunctionDecl`, `TagDecl`, `EnumDecl`, `RecordDecl`, `CXXRecordDecl`, `Expr`, `QualType`, `TypeSourceInfo`, `InitializationSequence`, `LookupResult`, diagnostics, attributes, scopes, modules, and target info.
- Integrates target/language sub-semas: `ObjC()`, `CUDA()`, `OpenCL`, `HLSL()`, `OpenMP()`, `OpenACC()`, `SYCL()`, `AMDGPU()`, `PPC()`.
- Bridges parser callbacks to AST construction and semantic validation. Many functions are direct parser actions: `ActOnInitializerError`, `ActOnUninitializedDecl`, `ActOnParamDeclarator`, `ActOnStartOfFunctionDef`, `ActOnFinishFunctionBody`, `ActOnTag`, and field actions.

**Risks and tricky areas:**
- Many branches are language-version-sensitive: C89/C99/C23, C++11/14/17/20/23/2c, OpenCL, HLSL, CUDA, SYCL, ObjC ARC, MSVC compatibility, GNU mode, modules/header units.
- Declaration validity and recovery are delicate: invalid declarations often still receive recovery expressions or completed definitions to preserve AST invariants.
- Scope and redeclaration handling is high risk: tag injection contexts, friend declarations, using-shadow declarations, local/prototype scopes, module visibility, and skipped duplicate definitions all affect lookup.
- Attribute propagation has ABI/codegen consequences: dllimport/export, section/init_seg, TLS alignment, allocation attributes, builtin attributes, visibility, CUDA host/device, and lifetime attributes.
- Constant initialization checks are cached locally and feed diagnostics, section choice, global constructor warnings, `constinit`, and module initializer emission.
- Function body handling must pop contexts in the right order; comments explicitly note RAII/context-order requirements for immediate functions and lambdas.

**Study notes:**
- Read `AddInitializerToDecl` and `CheckCompleteVariableDeclaration` together: the former performs initialization and attaches the initializer; the latter applies final semantic and ABI-facing checks.
- `ActOnTag` is the central model for how Clang represents tag declarations across C/C++ lookup, redeclaration, definition, friend, template, and module cases.
- `ActOnStartOfFunctionDef` and `ActOnFinishFunctionBody` form a paired state machine around function body parsing; most per-function diagnostics are delayed until the finish path.
- The repeated pattern is: recover enough to preserve AST structure, mark invalid where necessary, and avoid cascading diagnostics where an earlier semantic step already failed.
