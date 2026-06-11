## `sources/llvm-project/clang/include/clang/AST/StmtSYCL.h`
Purpose: defines two Clang AST statement nodes for SYCL kernel lowering. `SYCLKernelCallStmt` models the post-sema transformation of a `sycl_kernel_entry_point` body into host-launch plus outlined device body; `UnresolvedSYCLKernelCallStmt` preserves the same concept in dependent/template contexts until instantiation.

Important symbols/configuration:
- `SYCLKernelCallStmt` stores `OriginalStmt` (`CompoundStmt *`), `KernelLaunchStmt` (`Stmt *`), and `OFDecl` (`OutlinedFunctionDecl *`).
- `UnresolvedSYCLKernelCallStmt` stores `OriginalStmt` and `KernelLaunchIdExpr` (`Expr *` for unresolved launch identifier).
- Both provide `getBeginLoc`/`getEndLoc` from `OriginalStmt`, `classof`, and `children()`.

Dependencies:
- Directly depends on `ASTContext`, `Decl.h` for `OutlinedFunctionDecl`, `Stmt.h`, and `SourceLocation`.
- Uses Clang RTTI helpers like `cast`.

Integration role:
- Extends the `Stmt` class hierarchy, so consumers such as visitors, serialization (`ASTStmtReader/Writer` friends), and codegen can recognize SYCL-specific AST nodes.
- `children()` only exposes `OriginalStmt`, so generic AST traversals see the original compound body, not the launch stmt or outlined decl.

Risks:
- Raw pointer ownership/lifetime is external; correctness relies on AST arena allocation and consistent serialization/deserialization.
- Traversal visibility is asymmetric: hidden `KernelLaunchStmt` may be missed by generic walkers unless they special-case this node.
- `CreateEmpty` / `EmptyShell` paths require later field population to avoid null dereferences in location accessors.

Study notes:
- Compare how `SYCLKernelCallStmt` is visited or dumped elsewhere to understand whether host-launch/device-body are intentionally excluded from generic child traversal.
- Track when `UnresolvedSYCLKernelCallStmt` is rewritten during template instantiation.

## `sources/llvm-project/clang/include/clang/AST/StmtVisitor.h`
Purpose: CRTP visitor framework for `Stmt` and `Expr` hierarchies, with opcode-specialized dispatch for unary/binary operators and fallback-to-parent behavior.

Important symbols/configuration:
- `StmtVisitorBase<Ptr, ImplClass, RetTy, ParamTys...>` is the core.
- `Visit(PTR(Stmt) S, ParamTys... P)` first fast-paths `BinaryOperator` and `UnaryOperator` by opcode, then switches on `S->getStmtClass()`.
- `StmtNodes.inc` generates per-node dispatch and parent-fallback methods.
- `StmtVisitor` uses mutable pointers via `std::add_pointer`; `ConstStmtVisitor` preserves constness with `llvm::make_const_ptr`.

Dependencies:
- Pulls in most AST expression/statement family headers, including `StmtSYCL.h`, so new stmt classes become part of visitor dispatch.
- Uses LLVM casting and `llvm_unreachable`.

Integration role:
- Standard extension point for AST consumers such as printers, analyzers, and transforms.
- Opcode-level specialization lets clients implement `VisitBinAdd`, `VisitUnaryMinus`, etc., without re-decoding opcodes.

Risks:
- `Visit` assumes non-null `S`; null handling is caller responsibility.
- `llvm_unreachable("Unknown stmt kind!")` means enum/table drift is a hard failure.
- Adding a new `Stmt` subclass requires `StmtNodes.inc` coverage or visitors will not dispatch correctly.

Study notes:
- The parent-fallback generation is central: implementing only a superclass visit method is enough for many tools.
- The unary/binary pre-switch is an optimization and API convenience, not a separate hierarchy.

## `sources/llvm-project/clang/include/clang/AST/TemplateArgumentVisitor.h`
Purpose: lightweight CRTP visitor for `TemplateArgument` by `ArgKind`.

Important symbols/configuration:
- `templateargumentvisitor::Base<Ref, ImplClass, RetTy, ParamTys...>` provides `Visit(REF(TemplateArgument) TA, ...)`.
- Dispatch covers all current `TemplateArgument::ArgKind` values: `Null`, `Type`, `Declaration`, `NullPtr`, `Integral`, `StructuralValue`, `Template`, `TemplateExpansion`, `Expression`, `Pack`.
- Default `VisitXTemplateArgument` methods fall back to `VisitTemplateArgument`.

Dependencies:
- Only includes `TemplateBase.h`; it relies on `TemplateArgument::getKind()` and LLVM `llvm_unreachable`.

Integration role:
- Shared utility for AST utilities that need kind-based handling without hand-written switches.
- `ConstTemplateArgumentVisitor` is used by dumpers like `TextNodeDumper`.

Risks:
- Exhaustiveness is manual; adding a new `ArgKind` requires updating this switch or it becomes a hard failure.
- It visits the `TemplateArgument` object only; location/source-form handling is separate (`TemplateArgumentLoc`).

Study notes:
- This mirrors `StmtVisitor` but is much simpler: no hierarchy fallback beyond the single `VisitTemplateArgument` base case.
- Useful for understanding how dumpers or serializers keep template-argument handling centralized.

## `sources/llvm-project/clang/include/clang/AST/TemplateBase.h`
Purpose: core representation for template arguments and their source-location wrappers. This is foundational C++ template AST/storage infrastructure.

Important symbols/configuration:
- `TemplateArgument` stores one of ten `ArgKind`s in a tagged union with compact bitfields and opaque pointers.
- Specialized storage structs:
  - `DA` for declaration args plus parameter type.
  - `I` for integral args, optimized for `<=64` bits and ASTContext-allocated spill for larger values.
  - `V` for `APValue`-backed structural values.
  - `A` for packs.
  - `TA` for template/template-expansion names plus optional expansion count.
  - `TV` for type or expression payloads plus defaulted/canonical flags.
- Key APIs: `getDependence`, `isDependent`, `isPackExpansion`, `getAsType`, `getAsDecl`, `getAsIntegral`, `getAsExpr`, `pack_elements`, `structurallyEquals`, `Profile`.
- `TemplateArgumentLocInfo` is a compact tagged wrapper around either `TypeSourceInfo *`, `Expr *`, out-of-line template-name location payload, or trivial `SourceLocation`.
- `TemplateArgumentLoc` pairs semantic `TemplateArgument` with source-form info and asserts kind/location compatibility.
- `TemplateArgumentListInfo` is a transient vector-backed list; `ASTTemplateArgumentListInfo` is the AST-safe trailing-object copy.
- `ASTTemplateKWAndArgsInfo` packages `<...>` and optional `template` keyword location for embedding in AST nodes.

Dependencies:
- Depends on `DependenceFlags`, `TemplateName`, `TypeBase`, `NestedNameSpecifierBase`, `ASTContext`, LLVM APInt/APSInt utilities, `PointerUnion`, and `TrailingObjects`.
- Also provides `llvm::PointerLikeTypeTraits<clang::Expr *>` because this header only has forward decls.

Integration role:
- Central semantic/value representation used across parsing, sema, template instantiation, canonicalization, diagnostics, and AST storage.
- Location wrappers bridge semantic template args to exact source spelling for diagnostics and AST dumping.

Risks:
- Heavy use of tagged unions, opaque pointers, and manual invariants means bugs can become subtle memory/layout issues.
- Pack arguments may reference externally-owned arrays; callers must ensure lifetime unless using `CreatePackCopy`.
- Kind-specific accessors rely on assertions, so misuse is caught only in assert-enabled builds.
- `TemplateArgumentLocInfo` has architecture-sensitive encoding (`EmbedLocInPointer`), which is efficient but nontrivial to reason about.

Study notes:
- Distinguish semantic canonical forms (`TemplateArgument`) from written syntax (`TemplateArgumentLoc`).
- The `IsDefaulted` bit is carried across all representations and matters for diagnostics and deduction behavior.
- The trailing-object variants show the boundary between temporary parser/sema containers and AST-owned persistent storage.

## `sources/llvm-project/clang/include/clang/AST/TemplateName.h`
Purpose: defines the semantic representation of C++ template names, including direct template decls, dependent names, overloaded template sets, qualified sugar, and substituted/deduced forms.

Important symbols/configuration:
- `TemplateName` is a `PointerUnion` wrapper over `Decl *`, `UncommonTemplateNameStorage *`, `QualifiedTemplateName *`, or `DependentTemplateName *`.
- `NameKind` distinguishes `Template`, `OverloadedTemplate`, `AssumedTemplate`, `QualifiedTemplate`, `DependentTemplate`, `SubstTemplateTemplateParm`, `SubstTemplateTemplateParmPack`, `UsingTemplate`, and `DeducedTemplate`.
- `UncommonTemplateNameStorage` packs subtype metadata (`Kind`, `Index`, `Data`) in bitfields.
- Storage subclasses:
  - `OverloadedTemplateStorage` for arrays of `NamedDecl *`.
  - `SubstTemplateTemplateParmStorage` for a substituted template-template parameter with associated decl, index, optional pack index, and “final” flag.
  - `SubstTemplateTemplateParmPackStorage` for unexpanded template-template argument packs.
  - `DeducedTemplateStorage` for an underlying name plus deduced default arguments.
- Sugar nodes:
  - `QualifiedTemplateName` preserves qualifier plus optional written `template` keyword.
  - `DependentTemplateStorage` / `DependentTemplateName` preserve unresolved qualified template names via `IdentifierOrOverloadedOperator`.
- Important APIs: `getAsTemplateDecl`, `desugar`, `getUnderlying`, `getDependence`, `print`, `Profile`.

Dependencies:
- Uses dependence flags, nested-name-specifier support, optional unsigned helpers, folding sets, pointer unions, and `TemplateArgument`.
- Exposes `PointerLikeTypeTraits<TemplateName>` for LLVM containers.

Integration role:
- Core name abstraction used by types (`TemplateSpecializationType`), template arguments, and name lookup/sema machinery.
- Preserves both canonical meaning and source sugar where needed for diagnostics and AST fidelity.

Risks:
- Storage is densely encoded and highly variant-sensitive; incorrect `NameKind` interpretation would cascade widely.
- `getUnderlying()` only peels certain sugar (`SubstTemplateTemplateParm` here); callers needing full desugaring must use the right API.
- “Assumed template” and “deduced template” represent sema-specific states that downstream consumers must not confuse with resolved declarations.

Study notes:
- Separate “what template this denotes” from “how source wrote it”: `QualifiedTemplateName` and `DependentTemplateName` are mainly sugar/state carriers.
- The “final” substitution bit is notable: it controls whether resugaring/subst nodes are still needed later.

## `sources/llvm-project/clang/include/clang/AST/TextNodeDumper.h`
Purpose: declaration of Clang’s text AST dumper for nodes and related semantic objects, plus the tree-formatting helper it builds on.

Important symbols/configuration:
- `TextTreeStructure` manages indentation and deferred sibling emission via `Pending`, `TopLevel`, `FirstChild`, and `Prefix`.
- `AddChild` handles top-level special-casing and tree glyph emission.
- `TextNodeDumper` inherits many visitor bases:
  - comment, attr, template argument, stmt, type, typeloc, decl.
- Holds output/context state: `OS`, `ShowColors`, last printed file/line, optional `ASTContext`, `SourceManager`, `PrintingPolicy`, `CommandTraits`.
- Exposes `Visit(...)` overloads for many node categories and numerous specialized `VisitX` hooks for concrete AST classes.
- Includes generated attr dumping via `AttrTextNodeDump.inc`.
- Utility dump methods cover locations, ranges, types, template names/args, decl refs, `APValue`, linkage, access specifiers, etc.

Dependencies:
- Depends on broad AST surface area: visitors for attrs/decls/stmts/types/comments, `StmtVisitor.h`, `TemplateArgumentVisitor.h`, and `Type.h`.
- Requires output support (`raw_ostream`) and AST printing policy/context.

Integration role:
- Central debugging/introspection facility used by AST dumps.
- The multiple-inheritance visitor setup means new AST node types can be pretty-printed by adding matching `VisitX` methods while reusing common traversal/formatting.

Risks:
- This header declares a very wide surface; keeping it synchronized with evolving AST node kinds is ongoing maintenance work.
- Many helpers depend on optional `ASTContext`/`SourceManager`; output quality degrades when absent.
- Since only declarations are present here, behavior depends on corresponding implementations elsewhere; consumers need both for full understanding.

Study notes:
- `ConstTemplateArgumentVisitor` and `ConstStmtVisitor` inheritance show how the generic visitor templates in adjacent headers are actually consumed.
- `VisitSYCLUniqueStableNameExpr` and many OpenACC/OpenMP entries indicate the dumper tracks modern extension nodes explicitly.

## `sources/llvm-project/clang/include/clang/AST/Type.h`
Purpose: provides inline `Type`/`QualType` helpers that depend on declaration definitions, avoiding a circular dependency with `Decl.h`.

Important symbols/configuration:
- `Type::getAsCXXRecordDecl`, `castAsCXXRecordDecl`, `getAsRecordDecl`, `castAsRecordDecl`, `getAsEnumDecl`, `castAsEnumDecl`, `getAsTagDecl`, `castAsTagDecl`.
- These inspect `CanonicalType`, usually via `dyn_cast<TagType>` / `cast<TagType>`, and return `getDefinitionOrSelf()`.
- `QualType` helpers:
  - `hasNonTrivialToPrimitiveDefaultInitializeCUnion`
  - `hasNonTrivialToPrimitiveDestructCUnion`
  - `hasNonTrivialToPrimitiveCopyCUnion`
  These peel to `getBaseElementTypeUnsafe()->getAsRecordDecl()` and delegate to overloads taking `RecordDecl *`.

Dependencies:
- Includes `Decl.h`, `DeclCXX.h`, and `TypeBase.h`.
- Relies on concrete type nodes such as `TagType`, `RecordType`, `InjectedClassNameType`, `EnumType`.

Integration role:
- Convenience/fast-path API used throughout semantic analysis and codegen when code needs the declaring `Decl` behind a type.
- Returning `getDefinitionOrSelf()` normalizes callers toward complete definitions when available.

Risks:
- `castAs*` variants assume the type kind is correct and will assert/crash if misused.
- Behavior is based on `CanonicalType`, so source sugar is intentionally ignored.
- `getBaseElementTypeUnsafe()` in the `QualType` helpers suggests callers are bypassing some safety checks for efficiency.

Study notes:
- This header is intentionally narrow: only inline methods that require both type and decl knowledge live here.
- The repeated `DefinitionOrSelf` pattern is important for consumers that need consistent access whether or not a complete definition exists yet.
