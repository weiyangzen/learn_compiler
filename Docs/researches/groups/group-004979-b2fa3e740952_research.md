## `sources/llvm-project/clang/lib/Sema/SemaStmt.cpp`

This is Clang Sema’s main statement-analysis implementation. It converts parsed statement forms into AST nodes, enforces language rules, and emits targeted diagnostics for statement semantics across C, C++, ObjC, CUDA, OpenMP/OpenACC, coroutines, SEH, and newer features like `if consteval`, `defer`, range-for lifetime extension, and `musttail`.

Important symbols and flows:
- Basic builders: `ActOnExprStmt`, `ActOnDeclStmt`, `ActOnNullStmt`, `ActOnCompoundStmt`, `ActOnIfStmt`, `ActOnWhileStmt`, `ActOnDoStmt`, `ActOnForStmt`, `ActOnStartOfSwitchStmt`, `ActOnFinishSwitchStmt`, `BuildReturnStmt`.
- Unused-result diagnostics are centralized in `DiagnoseUnused`, with special handling for `[[nodiscard]]` / `warn_unused_result`, pure/const calls, comparisons, ObjC messaging, OpenMP pseudo-objects, volatile loads, and typo-prone `(void*)` casts.
- `musttail` validation is substantial: `checkAndRewriteMustTailAttr` and `checkMustTailAttr` verify the return is a direct tail-call-compatible call, check caller/callee prototypes, calling conventions, variadics, `this`-parameter shape, return/parameter similarity, forbidden destructors/constructors, and lifetime hazards in arguments.
- Switch handling is one of the densest areas: `CheckSwitchCondition`, `ActOnCaseExpr`, `ActOnFinishSwitchStmt`, `AdjustAPSInt`, `checkCaseValue`, enum exhaustiveness / duplicate / overlap checks, mixed-enum warnings, closed-enum membership checks, and unreachable `default` detection.
- Range-for support spans parsing to desugaring: `ActOnCXXForRangeStmt`, `BuildCXXForRangeStmt`, `BuildNonArrayForRange`, `FinishForRangeVarDecl`, and copy/reference diagnostics. It handles arrays, member/non-member `begin/end`, `co_await`, Objective-C collection fallback, C++17 begin/end type relaxation, and C++23 temporary lifetime extension.
- Return semantics cover NRVO / implicit move / deduced return types: `getNamedReturnInfo`, `getCopyElisionCandidate`, `PerformMoveOrCopyInitialization`, `DeduceFunctionTypeFromReturnExpr`, `ActOnCapScopeReturnStmt`, `BuildReturnStmt`.

Dependencies and integration role:
- Heavily coupled to AST node creation (`Stmt`, `Expr`, `Decl` families), type system utilities, diagnostics, and `FunctionScopeInfo` / `Scope`.
- Uses feature-specific Sema helpers such as `SemaCUDA`, `SemaObjC`, `SemaOpenMP`, ARC lifetime inference, and `checkExprLifetimeMustTailArg`.
- This file is the semantic bridge between parser-produced statement forms and a semantically valid AST that later analysis/codegen depends on.

Risks and tricky areas:
- Many code paths are language-mode gated; behavior changes materially across C89/C99/C++11/C++17/C++23, ObjC ARC, OpenACC/OpenMP, CUDA, and MSVC compatibility.
- `musttail` checking is fragile by nature: small type/calling-convention mismatches or hidden cleanups can invalidate it, and the code rewrites return expressions after validation.
- Switch diagnostics normalize values through promotions and sign/width adjustment; bugs here can surface as false duplicate/missing-case warnings.
- Range-for desugaring has multiple recovery paths, including speculative dereference rebuilding; template-instantiation behavior is intentionally deferred in places.
- Return-type deduction and implicit-move logic are intertwined with recovery and compatibility workarounds, especially C++23 simpler implicit moves and MSVC STL suppression.

Study notes:
- Read this file by feature cluster, not top-to-bottom: unused diagnostics, control-flow statements, switch, loops/range-for, returns, exceptions/captured regions.
- `FunctionScopeInfo` state mutation is a recurring theme: switch stack, branch-protected scope flags, first return location, coroutine state, compound-scope FP options.
- Many “ActOn…” entry points build partially validated AST first, then perform deeper semantic checks during corresponding “Finish…” functions.

## `sources/llvm-project/clang/lib/Sema/SemaStmtAsm.cpp`

This file performs semantic validation for inline assembly statements. It covers GNU-style extended asm, MS asm, asm-string folding, operand lookup, constraint validation, register/clobber checks, and AST construction for `GCCAsmStmt` and `MSAsmStmt`.

Important symbols and flows:
- GNU asm entry points: `ActOnGCCAsmStmtString` folds asm strings to constant expressions when possible; `ActOnGCCAsmStmt` validates outputs, inputs, clobbers, asm-string operand references, tied operands, and duplicate named operands before building `GCCAsmStmt`.
- MS asm entry point: `ActOnMSAsmStmt` validates operands and builds `MSAsmStmt`; `GetOrCreateMSAsmLabel` manages synthetic/internal label mapping for MS inline asm labels.
- Lvalue repair for GNU extension behavior is localized in `CheckAsmLValue`, `emitAndFixInvalidAsmCastLValue`, and `removeLValueToRValueCast`; this implements compatibility for “noop cast” lvalues.
- Naked-function safety: `CheckNakedParmReference` bans references to parameters or `this` inside asm within `[[naked]]` functions.
- Memory/register constraint helpers: `checkExprMemoryConstraintCompat`, `extractRegisterName`, `getClobberConflictLocation`, `isOperandMentioned`.
- Inline-asm identifier support: `FillInlineAsmIdentifierInfo`, `LookupInlineAsmIdentifier`, `LookupInlineAsmField`, `LookupInlineAsmVarDeclField`.

Dependencies and integration role:
- Strongly depends on `TargetInfo` for constraint parsing/validation, normalized register names, clobber legality, operand sizes, modifier compatibility, and target feature maps.
- Produces semantically checked asm AST nodes consumed later by codegen / backend lowering.
- Integrates with normal Sema expression machinery for placeholder resolution, lvalue conversions, constant evaluation, and complete-type checks.

Risks and tricky areas:
- Target-specific behavior dominates correctness; many validations defer to `TargetInfo`, so backend/target definition changes can alter semantics here.
- Tied operand handling is subtle: it permits some size/domain mismatches if the asm string never mentions the smaller operand, and may rewrite constant inputs with implicit casts.
- GNU compatibility repair mutates expression trees to remove `LValueToRValue` casts; this is intentionally permissive but non-obvious.
- `asm goto` interacts with branch analysis, and unwind clobbers are explicitly rejected with labels.
- MS asm field lookup walks type/field structure manually and depends on complete record layout information.

Study notes:
- The core reading path is `ActOnGCCAsmStmt`: outputs first, then inputs, then clobbers, asm-string analysis, modifier checks, tied operands, clobber conflicts, and duplicate names.
- Separate semantic layers are visible: source-string folding, expression-shape checks, target constraint legality, then final AST creation.
- If studying ABI/toolchain relevance, focus on `TargetInfo::ConstraintInfo` usage and the size/domain rules for tied operands.

## `sources/llvm-project/clang/lib/Sema/SemaStmtAttr.cpp`

This file handles statement-scoped attributes and pragma-lowered loop hints. It parses statement attributes, validates applicability, builds semantic `Attr` nodes, and checks conflicts/duplication across the attribute set attached to a statement.

Important symbols and flows:
- Main dispatcher: `ProcessStmtAttribute` routes each parsed attribute kind to a handler, checks target support and common attribute feature gating, and falls back to “invalid on statement” diagnostics.
- `ProcessStmtAttributes` accumulates semantic attrs and then runs `CheckForIncompatibleAttributes` plus duplicate `CodeAlignAttr` detection.
- Attribute handlers include:
  - control-flow intent: `handleFallThroughAttr`, `handleLikely`, `handleUnlikely`, `handleCXXAssumeAttr`, `handleMustTailAttr`
  - inlining/call behavior: `handleAlwaysInlineAttr`, `handleNoInlineAttr`, `handleNoMergeAttr`, `handleNoConvergentAttr`
  - loop transforms: `handleLoopHintAttr`, `handleOpenCLUnrollHint`, `handleHLSLLoopHintAttr`, `handleHLSLControlFlowHint`
  - misc: `handleSuppressAttr`, `handleCodeAlignAttr`, `handleMSConstexprAttr`, `handleAtomicAttr`
- `CheckStmtInlineAttr` is reusable logic that scans call expressions in a statement and warns when statement-level inline/noinline conflicts with callee attributes like `always_inline`, `noinline`, or `flatten`.
- `ActOnCXXAssumeAttr` and `BuildCXXAssumeExpr` convert the assumption expression to `bool`, full-expr-check it, and warn on side effects.

Dependencies and integration role:
- Relies on parsed attribute metadata (`ParsedAttr`), semantic `Attr` subclasses, diagnostics, and statement AST types.
- Loop hint handling is tightly tied to how pragmas are represented as synthetic attributes; this is the main Sema-side normalization point before later optimization/codegen phases consume the hints.
- `CallExprFinder` is a lightweight visitor used to validate statement attributes whose effect only makes sense around calls or asm.

Risks and tricky areas:
- Conflict logic for loop hints is nontrivial: state vs numeric forms share categories, and some pairs are legal while others are rejected, especially for unroll/unroll-and-jam.
- Statement-level inline attributes must reconcile with callee-level attributes, but template/pack-expansion cases can re-diagnose due to imperfect call-expression correspondence.
- `CodeAlignAttr` depends on integer constant evaluation and exact power-of-two range checks.
- Target gating matters: unsupported target-specific statement attrs are diagnosed here rather than later.

Study notes:
- The file is mostly dispatch plus validation helpers; the real semantic meaning of most attributes lives elsewhere in later pipeline stages.
- For loop-related work, study `handleLoopHintAttr` and `CheckForIncompatibleAttributes` together; one maps syntax to normalized `LoopHintAttr`, the other enforces compatibility rules.
- For statement attributes affecting expressions, `CallExprFinder` and `BuildCXXAssumeExpr` show the common pattern: validate statement shape first, then attach a semantic attr node.
