## `sources/llvm-project/clang/lib/AST/OpenMPClause.cpp`
- Purpose: implements most concrete OpenMP AST clause behavior in Clang, including child traversal, clause-specific factory/allocation routines, pretty-printing, trait serialization, and target-trait matching.
- Important symbols: `OMPClause::children()` / `used_children()` dispatch through `llvm/Frontend/OpenMP/OMP.inc`; `OMPClauseWithPreInit::get` and `OMPClauseWithPostUpdate::get` classify clauses that own synthesized setup/update AST; many `Create` / `CreateEmpty` helpers allocate trailing storage with `ASTContext::Allocate` and `totalSizeToAlloc`.
- Data/layout patterns: many clauses store parallel trailing arrays (`var refs`, `privates`, `inits`, `updates`, mapper refs, loop data, etc.) and fill them with `llvm::copy`; several clauses also carry `PreInit` or `PostUpdate` expressions for semantic lowering.
- OpenMP mapping support: `OMPClauseMappableExprCommon` computes component/declaration counts, derives element types for array sections, and finds attach-pointer expressions; `OMPMapClause` / `OMPToClause` / `OMPFromClause` / device-pointer clauses depend on that packed representation.
- Printing/integration role: `OMPClausePrinter` converts AST back to source-like syntax, with many version/platform/syntax-sensitive cases (`default`, `allocate`, `map`, motion clauses, OpenMP extensions like `ompx_*`), so this file sits on the AST boundary between parser/semantic analysis and diagnostics/serialization.
- Trait support: `OMPTraitInfo` converts trait sets/selectors/properties to match info, printable text, and a mangled form; `TargetOMPContext` loads target feature state from `ASTContext` and checks ISA traits against `TargetInfo`.
- Risks/study notes: this file is highly maintenance-sensitive because every new clause kind must be threaded through multiple switches/printers/classifiers; trailing-object counts must exactly match later accessors; many invariants are only `assert`-guarded; helper logic like `findAttachPtrExpr` is heuristic and directive-sensitive.

## `sources/llvm-project/clang/lib/AST/ParentMap.cpp`
- Purpose: builds the legacy `Stmt* -> Stmt*` parent map for AST statements with a single parent per node.
- Important symbols: `BuildParentMap`, `ParentMap::getParent`, `getParentIgnoreParens`, `getParentIgnoreParenCasts`, `getParentIgnoreParenImpCasts`, `getOuterParenParent`, and `isConsumedExpr`.
- Special traversal cases: `PseudoObjectExpr` maps syntactic and semantic forms differently; `BinaryConditionalOperator` treats opaque/common subexpressions carefully; `OpaqueValueExpr` gets custom handling; `CapturedStmt` walks both generic children and `getCapturedStmt()`.
- Integration role: used by older AST analyses that want fast single-parent lookups and coarse expression-consumption checks instead of the more general `ParentMapContext`.
- Risks: the `OpaqueValueExpr` comment explicitly says the model is not fully correct for shared OVEs; the structure cannot represent multiple parents; `setParent` uses `insert`, so it will not overwrite an existing mapping.
- Study notes: `isConsumedExpr` is a lightweight semantic heuristic, not a full dataflow analysis; it strips parens/casts/full-expr wrappers, then decides consumption from the enclosing statement class.

## `sources/llvm-project/clang/lib/AST/ParentMapContext.cpp`
- Purpose: provides the newer parent map that works for `DynTypedNode`, supports non-`Stmt` nodes, and allows multiple parents.
- Important symbols: `ParentMapContext::ParentMap`, `ParentVector`, `PointerParents`, `OtherParents`, `getParents`, `AscendIgnoreUnlessSpelledInSource`, and the `ASTVisitor` based on `RecursiveASTVisitor`.
- Traversal/configuration: the visitor opts into template instantiations and implicit code; pointer-identity nodes are stored compactly, while nodes without pointer identity use full `DynTypedNode` keys.
- Ignore-unless-spelled behavior: `getParents(..., TK_IgnoreUnlessSpelledInSource)` climbs through implicit wrappers (`ImplicitCastExpr`, `FullExpr`, `MaterializeTemporaryExpr`, `ParenExpr`, etc.) and has bespoke handling for rewritten binary operators, range-for desugarings, and lambda-generated declaration stacks.
- Integration role: this is the parent lookup layer expected by AST matchers and tooling that need robust ancestry across declarations, statements, type locations, nested name specifiers, attributes, and Objective-C protocol locs.
- Risks: memory ownership is manual (`DynTypedNode*` / `ParentVector*`); there is acknowledged duplicate-parent insertion for node kinds lacking memoization data; `matchParents` assumes single-parent chains for its special rewrites.
- Study notes: `getParents` lazily builds one whole-context map because ancestor queries can escape local subtrees; this is more general but heavier than `ParentMap.cpp`.

## `sources/llvm-project/clang/lib/AST/PrintfFormatString.cpp`
- Purpose: parses `printf`-style format strings, classifies specifiers, and computes/repairs expected argument types for diagnostics.
- Important symbols: `ParsePrintfSpecifier`, `ParsePrintfString`, `ParseFormatStringHasSArg`, `parseFormatStringHasFormattingSpecifiers`, and `PrintfSpecifier::{getScalarArgType,getArgType,fixType,toString}`.
- Parsing behavior: the parser handles positional arguments, flags, width, precision, vector modifiers, length modifiers, Objective-C modifiers, and final conversion specifiers; it also recognizes OSLog privacy blocks (`%{private}`, `mask.*`, etc.) via regex-driven parsing.
- Platform/language dependencies: behavior is gated by `LangOptions` and `TargetInfo` for OpenCL, Darwin, MSVCRT, FreeBSD-kernel extensions, and fixed-point support; several conversion letters change meaning depending on platform.
- Integration role: this is core infrastructure for semantic format checking in Clang diagnostics and analyzers; `FormatStringHandler` callbacks receive parsed specifiers and error conditions.
- Type reasoning: `getScalarArgType` maps conversion/length combinations onto `ASTContext` types, including `%n` pointer forms, wide-char/wide-string cases, vectorized floating formats, and fixed-point extensions; `fixType` rewrites specifiers toward a matching type when producing fix-its.
- Risks/study notes: the file mixes standard C rules with many vendor extensions, so correctness is branch-heavy; some cases intentionally return `Invalid` or decline fixes for complex/opaque builtin types; `%n` is deliberately excluded from fix-up logic.

## `sources/llvm-project/clang/lib/AST/QualTypeNames.cpp`
- Purpose: constructs fully qualified `QualType` spellings, including nested-name specifiers and recursively qualified template arguments.
- Important symbols: `getFullyQualifiedType`, `getFullyQualifiedName`, `getFullyQualifiedDeclaredContext`, plus helpers such as `createNestedNameSpecifier`, `createNestedNameSpecifierForScopeOf`, `getFullyQualifiedTemplateName`, and `getFullyQualifiedTemplateArgument`.
- Qualification logic: handles namespaces, tags, typedefs, template specializations, pointers, member pointers, references, attributed types, `UsingType`, and substituted template parm desugaring; inline namespaces are skipped and anonymous namespaces are not surfaced as names.
- Template handling: both `TagType`-backed specializations and `TemplateSpecializationType` are rebuilt when needed so contained template arguments become fully qualified too.
- Integration role: this is diagnostic/tooling support code for producing stable, explicit type names independent of local `using` declarations or current scope.
- Risks: dependent contexts are only partially handled; expression template arguments are intentionally not rewritten; local-scope declarations may be unqualifiable; the class-template comment notes a fallback that picks an arbitrary specialization when non-dependent members hang off a class template declaration.
- Study notes: qualifiers live partly on `QualType` and partly inside elaborated/type nodes, so the code repeatedly strips and reapplies local qualifiers while rebuilding the underlying type.

## `sources/llvm-project/clang/lib/AST/Randstruct.cpp`
- Purpose: implements Clang’s structure-field layout randomization pass for hardening.
- Important symbols: `randstruct::randomizeStructureLayout`, internal `Bucket` / `BitfieldRunBucket`, and `randomizeStructureLayoutImpl`.
- Algorithm: fields are grouped into best-effort cache-line-sized buckets (`CACHE_LINE = 64`), oversized fields get isolated, adjacent non-zero bitfields are preserved as unshuffled runs, then buckets are shuffled and non-bitfield contents inside each bucket are shuffled.
- Determinism/configuration: the RNG seed is derived from `LangOpts.RandstructSeed + RD->getNameAsString()`, so the result is stable for a given seed and record name.
- Integration role: operates on `RecordDecl` members, preserving non-field decls that must stay ordered (`StaticAssertDecl`, `IndirectFieldDecl`) and keeping flexible arrays or tiny terminal constant arrays at the end.
- Risks: the cache-line constant is hardcoded; packing uses `getTypeInfo(...).Width` and simple fit heuristics rather than ABI layout simulation; randomization is skipped for empty records and terminal flexible-array-like members.
- Study notes: the function rewrites declaration order, not final byte offsets directly; the surrounding layout pipeline must still honor ABI constraints after this reordered field list.

## `sources/llvm-project/clang/lib/AST/RawCommentList.cpp`
- Purpose: classifies, stores, merges, parses, and reformats raw source comments for Clang’s documentation-comment system.
- Important symbols: `RawComment::RawComment`, `getCommentKind`, `RawCommentList::addComment`, `RawComment::extractBriefText`, `RawComment::parse`, `getFormattedText`, and `getFormattedLines`.
- Comment classification: distinguishes Doxygen/JavaDoc/Qt/doc BCPL comments from ordinary comments, tracks trailing vs almost-trailing status, and optionally treats ordinary comments as interesting when `CommentOptions::ParseAllComments` is enabled.
- Merge behavior: adjacent comments in the same file are merged only when separated by whitespace and at most one newline; trailing/non-trailing merging has extra same-column restrictions to avoid binding the wrong declaration.
- Integration role: hooks into `ASTContext` comment parsing through `comments::Lexer`, `BriefParser`, `Parser`, and `Sema`; provides cached line/offset helpers for later attachment logic.
- Formatting path: token-based relexing strips common indentation, preserves per-line text, and avoids duplicate blank line emission around block-comment newline artifacts.
- Risks/study notes: heuristics around “trailing” comments and merging are source-layout sensitive; raw text extraction assumes begin/end are in the same file; lazy caches (`RawText`, brief text, line/offset maps) matter for performance and correctness.

## `sources/llvm-project/clang/lib/AST/RecordLayout.cpp`
- Purpose: stores computed record layout metadata and manages its lifetime.
- Important symbols: `ASTRecordLayout::Destroy`, the C-layout constructor, and the C++-layout constructor that allocates/populates `CXXRecordLayoutInfo`.
- Stored state: size/data size, required/preferred/unadjusted alignment, field offsets, and for C++ records also primary-base info, non-virtual layout, base/vbase offset maps, vfptr/vbptr flags, zero-sized-object markers, and largest empty-subobject size.
- Integration role: this is a compact container used after layout computation; other AST and CodeGen code consume these offsets/alignment facts rather than recomputing layout.
- Risks: lifetime is manual and tied to `ASTContext` allocation/deallocation; invariants are mostly unchecked outside `assert`s; callers must distinguish `Size` from `DataSize` and virtual vs non-virtual layout fields correctly.
- Study notes: the debug-only checks enforce ABI assumptions that a primary base sits at offset zero, with separate logic for virtual-primary-base ABIs.
