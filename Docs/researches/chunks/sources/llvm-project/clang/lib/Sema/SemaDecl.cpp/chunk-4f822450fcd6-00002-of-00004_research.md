## `sources/llvm-project/clang/lib/Sema/SemaDecl.cpp`

Partial chunk covers Clang semantic analysis for declarations, especially typedefs, variables, functions, redeclarations, attributes, linkage, target-language rules, and diagnostics.

**Purpose**
- Builds and validates `NamedDecl` objects from parser `Declarator`s.
- Routes declarations into typedef, variable, or function handling after type construction and prior lookup.
- Performs semantic checks for C/C++, OpenCL, CUDA/HIP, HLSL, SYCL, OpenMP, WebAssembly, MS ABI, DLL attributes, and target multiversioning.
- Merges declarations with prior declarations and reports invalid redeclarations, shadowing, linkage conflicts, and ABI-sensitive issues.

**Important Symbols**
- `ActOnTypedefDeclarator`, `ActOnTypedefNameDecl`: create typedef declarations, handle attributes, variably modified types, redeclaration merging, notable typedefs like `FILE`, `jmp_buf`, `float_t`.
- `ActOnVariableDeclarator`: central variable declaration builder. Handles storage class, templates, decompositions, local externs, TLS, constexpr/constinit, asm labels, pragmas, CUDA/OpenCL/HLSL/OpenACC hooks, shadowing, extern C registration, static-local mangling, DLL redeclaration checks.
- `CheckVariableDeclarationType`, `CheckVariableDeclaration`: validate variable type legality and merge prior declarations.
- `ActOnFunctionDeclarator`: central function declaration builder. Handles function templates/specializations, friends, member functions, virtual/explicit/constexpr/defaulted/deleted rules, parameters, attributes, OpenCL kernels, CUDA config functions, builtins, pragmas, redeclarations.
- `CreateNewFunctionDecl`: creates the specific `FunctionDecl` subclass: `FunctionDecl`, `CXXMethodDecl`, `CXXConstructorDecl`, `CXXDestructorDecl`, `CXXConversionDecl`, `CXXDeductionGuideDecl`.
- `CheckFunctionDeclaration`: validates and merges function declarations, overloads, extern C conflicts, multiversioning, constructors/destructors/operators, CUDA overloads, default arguments, exception-spec ABI compatibility warnings.
- `TryToFixInvalidVariablyModifiedType*`: folds some invalid VLA forms into constant arrays for GCC compatibility, preserving type source locations.
- `RegisterLocallyScopedExternCDecl`, `findLocallyScopedExternCDecl`, `checkForConflictWithNonVisibleExternC`: maintain cross-scope extern C declaration identity/conflict rules.
- `CheckShadow`, `DiagnoseShadowingLambdaDecls`, `CheckShadowingDeclModification`: implement `-Wshadow` behavior, including lambda capture and constructor-parameter field-shadow cases.
- `CheckMultiVersionFunction` and helpers: enforce target/cpu multiversioning compatibility, duplicate detection, allowed attributes, and target feature validation.
- `CheckMain`, `CheckMSVCRTEntryPoint`: validate hosted entry points and normalize calling conventions/implicit return behavior.

**Dependencies And Configuration**
- Heavily depends on Clang AST/Sema types: `ASTContext`, `DeclContext`, `Scope`, `Declarator`, `DeclSpec`, `LookupResult`, `QualType`, `TypeSourceInfo`, `FunctionProtoType`, `VarDecl`, `FunctionDecl`, `TemplateParameterList`.
- Diagnostics are table-driven through `diag::...` IDs and often include fix-its.
- Behavior is gated by `LangOpts`: `CPlusPlus`, `CPlusPlus11/14/17/20`, `C23`, `OpenCL`, `CUDA`, `HIP`, `HLSL`, `SYCLIsDevice`, `OpenMP`, `ObjCAutoRefCount`, `MSVCCompat`, target-device modes.
- Target behavior depends on `TargetInfo`, triples, ABI, feature maps, address spaces, TLS support, register validation, multiversion feature validation.
- Integrates with subsystem delegates: `OpenMP()`, `OpenACC()`, `HLSL()`, `CUDA()`, `SYCL()`, `ARM()`, `RISCV()`, `PPC()`, `ObjC()`.

**Integration Role**
- This chunk sits on the parser-to-AST boundary: it converts parsed declarators into semantically checked AST declarations.
- It also establishes redeclaration chains, overload sets, template ownership, lexical vs semantic contexts, scope-chain insertion decisions, and special AST context references.
- Attribute processing is intentionally interleaved with declaration creation and merging because linkage, visibility, ABI, and target behavior depend on final attributes.
- Several later compiler phases rely on state set here: invalid-decl flags, `BuiltinAttr`, CUDA runtime hook declarations, OpenCL address spaces, static-local mangling numbers, multiversion flags, module-private flags, and extern C context visibility.

**Risks**
- Ordering is fragile: attributes, storage class normalization, context adjustment, type fixing, lookup filtering, and merge checks often must happen before later cached linkage/type queries.
- Many rules are language- and target-specific; small changes can regress only one mode such as OpenCL C++, CUDA device compilation, MS ABI DLL import/export, AArch64/RISC-V multiversioning, or WebAssembly tables.
- VLA “fixup” mutates both type and source-location information; incorrect preservation can break diagnostics or redeclaration matching.
- Extern C and local extern handling intentionally avoid cached visibility in places; replacing helpers with simpler `isExternC()` calls could change linkage outcomes.
- Function multiversioning has subtle duplicate/redeclaration behavior and target-specific compatibility exceptions.
- Shadow diagnostics defer in lambda cases; eager warnings can produce false positives when capture information is not yet complete.

**Study Notes**
- Read `ActOnVariableDeclarator` and `ActOnFunctionDeclarator` as orchestration functions: they create declarations early, then progressively refine context, attributes, linkage, templates, and diagnostics.
- Track both `CurContext` and `DC`; semantic and lexical contexts often differ for qualified declarations, friends, local externs, and out-of-line members.
- `Previous` is not just lookup output; it is repeatedly filtered, cleared, shadow-marked, or rewritten to steer merge/redeclaration behavior.
- Attribute checks are split between pre-merge processing, post-merge validation, and target/language-specific late checks.
- Invalid declarations are usually preserved in the AST for recovery, but some cases return `nullptr` to prevent cascaded diagnostics.
