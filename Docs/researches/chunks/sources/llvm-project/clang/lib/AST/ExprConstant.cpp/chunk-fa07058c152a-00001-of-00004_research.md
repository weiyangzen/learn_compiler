## `sources/llvm-project/clang/lib/AST/ExprConstant.cpp`

Partial view of Clang’s AST constant-expression evaluator. This chunk establishes most of the evaluator’s runtime model: symbolic lvalues/subobjects, constexpr call frames, temporary/cleanup lifetime handling, storage lookup, statement execution, and many scalar / aggregate / pointer operation helpers. It is the core machinery that later expression-specific evaluators build on.

- **Purpose**
  - Implements compile-time evaluation over `Expr` / `Stmt` trees, producing `APValue` results plus diagnostics, side-effect tracking, and “not a constant expression” notes.
  - Models C++ object identity and lifetime precisely enough for constexpr rules: subobjects, base classes, arrays, temporaries, union active members, construction/destruction phases, and dynamic allocations.
  - Supports both conformance checking and opportunistic folding via `EvaluationMode`, speculative evaluation, and “potential constant expression” paths.

- **Important symbols and configuration**
  - `EvalInfo`: central evaluation state. Tracks call stack, step/call limits, cleanup stack, current declaration under evaluation, speculative depth, heap allocations, constructor/destructor phases, and langopt-sensitive behavior such as `EnableNewConstInterp`.
  - `CallStackFrame`: constexpr frame with caller link, callee, `this`, argument mapping (`CallRef`), temporary storage, temp versioning, and lambda capture metadata.
  - `SubobjectDesignator`: symbolic path into an object (`Entries`, array/base/member navigation, one-past-end, unsized array state, most-derived metadata). Used to validate and adjust lvalues.
  - `LValue`: symbolic address = base + byte offset + `SubobjectDesignator` + null/invalid/constexpr-unknown flags. This is the main pointer/reference representation in constant eval.
  - `Cleanup`, `ScopeRAII<Block|FullExpression|Call>`: lifetime/destructor scheduling for temporaries and parameters.
  - `CompleteObject`, `findCompleteObject`, `findSubobject`, `extractSubobject`, `modifySubobject`: bridge from symbolic lvalue paths to actual `APValue` storage.
  - Statement interpreter: `EvaluateStmt`, `EvaluateSwitch`, `EvaluateLoopBody`, `EvaluateCond`, `EvaluateVarDecl`, `EvaluateDecl`.
  - Conversion / arithmetic helpers: `HandleFloatToIntCast`, `HandleIntToFloatCast`, `HandleIntToIntCast`, `handleIntIntBinOp`, `handleFloatFloatBinOp`, vector helpers, aggregate construction helpers, `handleLValueToRValueConversion`, `handleAssignment`, `handleCompoundAssignment`, `handleIncDec`.
  - Object-model operations: `HandleLValueBase`, `HandleLValueMember`, `CastToBaseClass`, `CastToDerivedClass`, `HandleDynamicCast`, `HandleVirtualDispatch`, `HandleCovariantReturnAdjustment`, `MaybeHandleUnionActiveMemberChange`.
  - Limits / safety checks:
    - `ConstexprStepLimit`, `ConstexprCallDepth`
    - array-size guards in `CheckArraySize`
    - heap allocation count via `DynamicAllocLValue::getMaxIndex`
    - memory leak note via `CheckMemoryLeaks`

- **Dependencies visible here**
  - Heavy use of Clang AST/value infrastructure: `APValue`, `ASTContext`, `Expr`, `Stmt`, `RecordLayout`, `Type`, `Decl` families, `OptionalDiagnostic`, target info, builtin IDs.
  - Uses `interp::State` / `interp::Frame` from `ByteCode/*` as the evaluator state/frame base classes.
  - Uses LLVM numerics and containers: `APSInt`, `APFloat`, `APFixedPoint`, `DenseMap`, `SmallVector`, `TimeTraceScope`, `SaveAndRestore`, etc.
  - Diagnostics are deeply integrated through `FFDiag`, `CCEDiag`, and source-location notes.

- **Integration role**
  - This file is the semantic execution engine underneath `Expr::Evaluate*`-style APIs. Other AST/Sema code can ask whether an expression is constant, fold it to `APValue`, or diagnose why it is not.
  - It sits between AST semantics and lower-level constant data representation: AST nodes drive control flow; `APValue` stores folded objects/values.
  - The file also bridges old evaluator logic with the experimental interpreter path via `EnableNewConstInterp`.

- **Notable behavior in this chunk**
  - C++ rules are version-gated throughout: C++11/14/20/23, DRs, P2280R4 constexpr-unknown references/pointers, `consteval`, `[[msvc::constexpr]]`, CUDA restrictions, OpenCL shifts, HLSL aggregate/vector casting.
  - References/pointers can be represented without material storage when only symbolic identity is needed; actual reads go through `findCompleteObject` + `findSubobject`.
  - Dynamic type / virtual dispatch are modeled using construction-phase state, but virtual-base-heavy cases are explicitly rejected here.
  - Union lifetime changes for simple assignment are modeled explicitly per C++20 union rules.
  - String literal access is optimized via direct character extraction without materializing a full array `APValue`.

- **Risks / tricky areas**
  - Very high semantic density: object lifetime, cv-qualification propagation, base/field path truncation, and pointer arithmetic all interact; small bugs here can miscompile constexpr or misdiagnose invalid code.
  - `SubobjectDesignator` invariants are subtle, especially around one-past-end, unsized arrays, virtual bases, and most-derived tracking.
  - `SpeculativeEvaluationRAII` and cleanup/version stacks are correctness-critical; leaking state across speculative paths would be hard to debug.
  - Statement evaluation and side-effect recovery (`noteFailure`, `noteSideEffect`) intentionally keep going in some cases; this makes control/data-flow reasoning nontrivial.
  - Aggregate/flattening helpers for vectors/matrices/records/arrays are shape-sensitive and easy to break when extending type support.
  - Many paths intentionally “fold but not constant-expr”; callers must distinguish folding success from language-rule success.

- **Study notes**
  - Read this chunk in layers:
    1. `EvalInfo` / `CallStackFrame`
    2. `SubobjectDesignator` + `LValue`
    3. `findCompleteObject` / `findSubobject`
    4. lvalue-to-rvalue / assignment / inc-dec / compound assign
    5. statement interpreter
    6. dynamic cast / virtual dispatch / union lifetime helpers
  - Good anchor functions for tracing behavior:
    - `handleLValueToRValueConversion`
    - `findCompleteObject`
    - `findSubobject`
    - `EvaluateStmt`
    - `EvaluateVarDeclInit`
    - `CheckLValueConstantExpression`
  - This is only chunk 1/4: many `Evaluate*` frontends are declared here but implemented later in the file.
