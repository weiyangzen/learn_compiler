## `sources/llvm-project/clang/lib/AST/ODRDiagsEmitter.cpp`
- Purpose: emits detailed `err_module_odr_violation_*` / `note_module_odr_violation_*` diagnostics once Clang has merged declarations that should satisfy the One Definition Rule but do not.
- Important symbols:
  - `computeODRHash(...)` overloads for `QualType`, `Stmt`, `Decl`, `TemplateArgument`; these are the comparison primitive throughout the file.
  - `getOwningModuleNameForDiagnostic` pulls `Decl::getImportedOwningModule()` for module-qualified diagnostics.
  - `diagnoseSubMismatch*` helpers cover fields, typedefs, vars, ObjC methods/properties/protocol lists, and reusable method-parameter checking.
  - `FindTypeDiffs` walks two `(Decl*, hash)` sequences and returns the first mismatching subdecl pair plus an `ODRMismatchDecl` category.
  - `diagnoseMismatch` overloads handle `CXXRecordDecl`, `RecordDecl`, `FunctionDecl`, `EnumDecl`, `ObjCInterfaceDecl`, and `ObjCProtocolDecl`.
- Dependencies: tightly coupled to `ODRHash`, Clang AST node classes, `DiagnosticsEngine`, `diag::...` IDs from `DiagnosticAST.h`, `LangOpts`, `ASTContext`, and module metadata.
- Integration role: this is the “explain the mismatch” layer above `ODRHash`. It assumes declarations were already merged and uses stored / recomputed ODR hashes plus source ranges to point at the first actionable difference.
- Risks:
  - Heavily “first mismatch wins”; later differences are intentionally not surfaced.
  - Many `assert` / `llvm_unreachable` paths assume upstream merge invariants hold.
  - Diagnostics depend on declaration order and on hash equality being a good structural proxy.
  - Several comments require enum order to stay synchronized with diagnostic option tables.
- Study notes: read this beside `ODRHash.cpp`; most branches are just turning specific hash mismatches into better user-facing notes, especially around method bodies, template defaults, and ObjC protocol/property details.

## `sources/llvm-project/clang/lib/AST/ODRHash.cpp`
- Purpose: computes stable cross-run hashes for AST fragments so Clang can cheaply compare declarations, types, statements, template arguments, and constant values for ODR checking.
- Important symbols:
  - Front-door APIs: `AddStmt`, `AddDecl`, `AddSubDecl`, `AddType`, `AddQualType`, `AddTemplateArgument`, `AddTemplateParameterList`, `AddStructuralValue`, `CalculateHash`.
  - `ODRDeclVisitor` hashes supported declaration kinds structurally; `ODRTypeVisitor` does the same for types.
  - High-level aggregators: `AddCXXRecordDecl`, `AddRecordDecl`, `AddFunctionDecl`, `AddEnumDecl`, `AddObjCInterfaceDecl`, `AddObjCProtocolDecl`.
  - `isSubDeclToBeProcessed` defines the supported subdecl subset and filters implicit / wrong-parent decls.
  - `CalculateHash` bit-packs deferred booleans before calling `FoldingSetNodeID::computeStableHash()`.
- Dependencies: Clang AST visitors, `NestedNameSpecifier`, `TemplateArgument`, `APValue`, and LLVM folding-set hashing infrastructure.
- Integration role: provides the structural identity used by `ODRDiagsEmitter` and by AST merge logic; `FunctionDecl::getODRHash()` is explicitly preloaded for function/method comparisons.
- Risks:
  - Support is intentionally partial in places (`TODO: Support these cases`, skipped decl kinds, skipped specialization contexts).
  - Hashes are order-sensitive for subdecl lists, parameters, bases, protocol references, and template args.
  - Many special cases exist to avoid unstable pointer-based hashing (`APValue` LValues/member pointers, canonical decl use, `definitionOrSelf()`).
  - `VisitParmVarDecl` explicitly does not hash default args; those are diagnosed later in `ODRDiagsEmitter`.
- Study notes: the key distinction is `AddDecl` for identity-ish naming/canonical info versus `AddSubDecl` for full structural content. Also note the deliberate exclusions around template specializations and local/implicit decls.

## `sources/llvm-project/clang/lib/AST/OSLog.cpp`
- Purpose: analyzes constant OS log format strings and produces the serialized argument-buffer layout for `__builtin_os_log_format` and `__builtin_os_log_format_buffer_size`.
- Important symbols:
  - `OSLogFormatStringHandler`, a `FormatStringHandler` implementation that records per-specifier `ArgData`.
  - `getKind(...)` maps printf conversion kinds to `OSLogBufferItem::Kind` (`StringKind`, `WideStringKind`, `PointerKind`, `ObjCObjKind`, `ErrnoKind`, otherwise scalar).
  - `HandlePrintfSpecifier(...)` interprets precision, field width, privacy/sensitivity flags, and `%P`’s required length.
  - `computeLayout(...)` converts captured metadata into ordered `OSLogBufferItem`s, inserting mask/width/precision/count records before the payload item.
  - `computeOSLogBufferLayout(...)` selects the format-string argument based on builtin ID, parses the literal, then materializes `OSLogBufferLayout`.
- Dependencies: `FormatString` parsing, builtin IDs, `ASTContext` sizing APIs, `StringLiteral`, and `analyze_os_log` buffer item/layout types.
- Integration role: this is compile-time lowering support for Apple OS logging builtins; later codegen can serialize arguments exactly as this layout describes.
- Risks:
  - Assumes the format argument is a literal via `cast<StringLiteral>(IgnoreParenCasts())`; invalid callers trip assertions rather than recover.
  - `%P` is rejected unless a precision/count is supplied.
  - Top-level `computeOSLogBufferLayout` always returns `true`; malformed specifiers are only reflected indirectly through what the handler records.
- Study notes: the emitted layout is not just “one item per argument”; format metadata can inject extra buffer entries (`MaskKind`, width, precision, count) ahead of the actual argument.

## `sources/llvm-project/clang/lib/AST/OpenACCClause.cpp`
- Purpose: implements AST-side construction, RTTI helpers, equality, child traversal, and pretty-printing for OpenACC clause nodes declared in `OpenACCClause.h`.
- Important symbols:
  - `classof` group predicates for abstract clause families (`OpenACCClauseWithParams`, `...WithExprs`, `...WithVarList`, etc.).
  - `Create(...)` factory methods allocate from `ASTContext`, often with trailing storage via `totalSizeToAlloc`.
  - Constructors enforce clause invariants with `assert`, e.g. scalar/integer expressions, constant `collapse` count, matching gang kind/expression counts.
  - `OpenACCClause::children()` dispatches through `OpenACCClauses.def`.
  - `OpenACCClausePrinter` visitor methods serialize each clause back to source-like spelling.
  - `operator==` for `OpenACCBindClause` compares the textual string or identifier payload.
- Dependencies: `ASTContext`, `Expr`, `StringLiteral`, `IdentifierInfo`, LLVM trailing-object utilities, and the generated clause list from `OpenACCClauses.def`.
- Integration role: parser/sema can build compact clause AST objects here; later generic AST traversal uses `children()`, and diagnostics / pretty printers use `OpenACCClausePrinter`.
- Risks:
  - Manual trailing-allocation counts must stay exactly aligned with constructor expectations.
  - `children()` has an asserting default, so adding a new clause kind requires explicit wiring.
  - Semantic validation here is mostly assertion-based, so malformed internal states are treated as bugs, not recoverable user errors.
- Study notes: `self` is dual-form (condition expression or var-list), data-movement clauses (`copy`, `copyin`, `copyout`, `create`) share a common modifier/spelling pattern, and `reduction` precomputes flattened combiner-storage size before placement-new construction.
