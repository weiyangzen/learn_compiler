## `sources/llvm-project/clang/lib/Sema/SemaDecl.cpp`

Partial view of Clang declaration semantic analysis, covering the front half of declaration handling: type-name lookup/classification, scope and declaration-context maintenance, redeclaration merging, attribute inheritance, unused-declaration diagnostics, builtin declaration creation, anonymous record injection, and the start of declarator handling.

**Purpose and Integration Role**

This file is central to Clang Sema’s declaration pipeline. It connects parser-level constructs such as `DeclSpec`, `Declarator`, `Scope`, `CXXScopeSpec`, and `UnqualifiedId` to AST declarations and types. It also enforces C/C++/ObjC/HLSL/OpenMP/SYCL/module language rules during lookup, declaration creation, redeclaration, and attribute merging.

The visible code integrates heavily with:

- AST declarations/types: `Decl`, `NamedDecl`, `TypeDecl`, `FunctionDecl`, `VarDecl`, `TagDecl`, `CXXRecordDecl`, `ObjCInterfaceDecl`.
- Sema lookup and parser abstractions: `LookupResult`, `Scope`, `DeclSpec`, `Declarator`, `ParsedType`, `TypeLocBuilder`.
- Diagnostics and recovery: typo correction, fix-its, missing `typename`, redeclaration notes, unused warnings.
- Language/target feature handlers: CUDA, HLSL, ObjC, OpenMP, SYCL, Swift, Wasm, AMDGPU, ARM, RISCV, PPC.
- ABI-relevant state: calling conventions, `abi_tag`, asm labels, mangling numbers, MSVC mangling compatibility, `regparm`, `pass_object_size`, function effects.

**Important Symbols and Behavior**

`Sema::getTypeName` performs type-name lookup and recovery. It handles qualified/unqualified lookup, dependent nested-name-specifiers, implicit `typename`, MSVC dependent-base recovery, Objective-C interfaces, HLSL template shorthand, class template argument deduction contexts, and typo correction through `TypeNameValidatorCCC`.

`Sema::ClassifyName` classifies identifiers before parsing decisions: type, non-type, overload set, template, concept, dependent non-type, undeclared ADL-only call, or unknown. It includes C implicit function declaration behavior, C++20 assumed template names, Objective-C ivar lookup, C missing tag-name recovery, and template-name filtering.

`PushDeclContext`, `PopDeclContext`, `EnterDeclaratorContext`, `ExitDeclaratorContext`, `EnterTemplatedContext`, and function reentry helpers maintain `CurContext` and scope entities. These are critical invariants for lookup correctness.

`PushOnScopeChains` inserts declarations into the current semantic context, `Scope`, and `IdResolver`. It contains important exceptions for C++ out-of-line definitions, template specializations, local labels, anonymous using-enum declarations, and reserved identifier warnings.

`CheckRedeclarationModuleOwnership`, `CheckRedeclarationExported`, `CheckRedeclarationInModule`, and `IsRedefinitionInModule` enforce C++ module ownership/export rules. They special-case friends, implicit instantiations, private modules, implementation units, partitions, header-like modules, and global module behavior.

`MergeTypedefNameDecl`, `isIncompatibleTypedef`, and `filterNonConflictingPreviousTypedefDecls` validate typedef redeclarations, Objective-C builtin typedef redefinitions, anonymous-tag typedef linkage naming, and module visibility interactions.

`mergeDeclAttributes` and helpers implement attribute inheritance and redeclaration validation. Visible logic covers `UsedAttr`, `RetainAttr`, `ConstInitAttr`, asm labels, `AbiTagAttr`, section/code segment attributes, availability, visibility, DLL import/export, format attributes, Swift names, Wasm import attributes, HLSL attributes, OpenACC routine attributes, alignment attributes, and post-definition attribute restrictions.

`MergeFunctionDecl` is a major redeclaration compatibility routine. It checks old/new declaration kind, using-declaration conflicts, inline namespace context adjustment, builtin redeclaration rules, storage class conflicts, module rules, overloadable mismatches, SME attribute compatibility, calling convention inheritance or rejection, noreturn/regparm/result/no-caller-saved merging, CFI unchecked callee propagation, inline/gnu_inline undefined-use state, `pass_object_size`, function effects, C++ return type and exception spec compatibility, member redeclaration rules, language linkage, HLSL parameter ABI, C prototype/K&R compatibility, and diagnostics for conflicting types.

`MergeVarDeclTypes` and `MergeVarDecl` handle variable redeclarations: template compatibility, static data member duplicates, attribute merge, weak import warnings, storage/linkage conflicts, module checks, type merging, tentative definition compatibility, inline variable rules, TLS kind mismatches, redefinition checks, language linkage, previous-decl chaining, access inheritance, and implicit inline propagation.

`ShouldWarnIfUnusedFileScopedDecl`, `DiagnoseUnusedDecl`, `DiagnoseUnusedButSetDecl`, and `ActOnPopScope` implement unused diagnostics. `ActOnPopScope` gathers diagnostics in deterministic source-location order before emitting.

`CreateBuiltin` and `LazilyCreateBuiltin` synthesize builtin function declarations, including C linkage wrapping in C++, builtin attributes, parameter declarations, required-header diagnostics, and insertion into TU scope.

`ParsedFreeStandingDeclSpec` handles declarations with a decl-specifier but no declarator, including tag declarations, anonymous records, friend type declarations, misplaced `constexpr`/`inline`/storage/type qualifiers, ignored attributes on tag decl-specifiers, and no-declarator diagnostics.

`BuildAnonymousStructOrUnion`, `BuildMicrosoftCAnonymousStruct`, and `InjectAnonymousStructOrUnionMembers` create implicit field/variable declarations for anonymous records and inject indirect fields into the owner context/scope. They enforce C/C++ anonymous union/struct restrictions, access rules, non-trivial field checks, duplicate default member initializer checks, and redeclaration conflicts.

`GetNameFromUnqualifiedId` maps parser `UnqualifiedId` forms to `DeclarationNameInfo`, including identifiers, deduction guides, operators, literal operators, conversion functions, constructors, destructors, and template-ids.

`ActOnDeclarator` and the beginning of `HandleDeclarator` start the parser-to-AST declaration path. The visible portion handles OpenMP declare-variant binding, ObjC container top-level marking, decomposition declarators, missing identifiers, unexpanded packs, and qualified declaration-context computation before the chunk ends.

**Dependencies and Configuration Gates**

The code is highly controlled by `LangOpts`: `CPlusPlus`, `CPlusPlus17`, `CPlusPlus20`, `C23`, `C99`, `C11`, `MSVCCompat`, `MicrosoftExt`, `ObjC`, `HLSL`, `CUDA`, `OpenMP`, modules, GNU inline mode, and implicit function support.

Target/ABI-sensitive logic appears in calling convention merging, `regparm`, SME call conversion, WebAssembly import attributes, MSVC mangling numbering, asm labels, `abi_tag`, function effects, and HLSL parameter ABI checks.

Diagnostics rely on `diag::*`, `FixItHint`, `PartialDiagnostic`, `SourceManager`, `Lexer`, and header search metadata.

**Risks and Sharp Edges**

Scope/context handling is fragile. `CurContext`, `Scope::Entity`, `Scope::LookupEntity`, and `IdResolver` must stay synchronized, especially for out-of-line definitions, local classes, template parameter scopes, and incremental processing.

Redeclaration merging has many language-mode exceptions. Small changes can regress C vs C++, MSVC compatibility, modules, Objective-C, HLSL, SYCL, or GNU C behavior.

Attribute merging is ABI-sensitive. Incorrect inheritance or late rejection can affect symbol names, calling conventions, code generation sections, availability, or runtime linkage.

Module ownership logic is subtle and visibly incomplete for some header-like module scenarios, per FIXME comments.

Anonymous struct/union injection mutates both semantic context and lookup scope by creating `IndirectFieldDecl`s. Bugs here can cause bad lookup, duplicate diagnostics, or invalid AST chains.

Unused diagnostics intentionally defer and sort output. Changing collection/removal order may affect deterministic diagnostics.

**Study Notes**

Read this chunk as the declaration semantic “hub”: lookup/classification first, then scope insertion, then redeclaration/attribute/type merging, then declaration-specifier and anonymous-record construction.

For ABI or binary-tooling study, focus on `mergeDeclAttributes`, `MergeFunctionDecl`, `MergeVarDecl`, `handleTagNumbering`, asm label checks, `AbiTagAttr`, calling convention merging, MSVC mangling number selection, and `pass_object_size` validation.

For parser/Sema integration, trace `ActOnDeclarator -> HandleDeclarator`, `GetNameForDeclarator`, `ParsedFreeStandingDeclSpec`, and `ClassifyName`.

For diagnostics behavior, study how lookup failures prefer recovery paths before emitting errors: typo correction, missing tag keywords, missing `typename`, dependent-base recovery, builtin synthesis, and deterministic scope-pop diagnostics.
