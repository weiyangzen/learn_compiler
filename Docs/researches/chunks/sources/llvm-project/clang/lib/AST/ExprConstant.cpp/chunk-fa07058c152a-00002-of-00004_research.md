## `sources/llvm-project/clang/lib/AST/ExprConstant.cpp`

This chunk implements a large part of Clang’s AST constant evaluator for C/C++ expressions, focused on calls, constructors/destructors, dynamic allocation, bit-casts, lvalue/pointer/member-pointer evaluation, record/temporary evaluation, and vector constexpr folding.

Important symbols and roles:

- `HandleFunctionCall`, `HandleConstructorCall`, `HandleDestructionImpl`, `HandleDestruction`: execute constexpr function bodies, constructors, destructors, and pseudo-destructors using `CallStackFrame`, `StmtResult`, `EvaluateStmt`, and APValue-backed object state.
- `handleTrivialCopy`: special-cases defaulted trivial copy/move construction and assignment by copying APValue object representation, especially for unions.
- `HandleOperatorNewCall`, `HandleOperatorDeleteCall`, `CheckDeleteKind`: model constexpr heap allocation/deallocation through `std::allocator` and C++20 `new` rules, tracking dynamic allocations in `EvalInfo`.
- `BitCastBuffer`, `APValueToBufferConverter`, `BufferToAPValueConverter`: implement constexpr `bit_cast` by converting APValues to target-layout byte buffers and back, including endian handling, arrays, records, vectors, complex values, floats, and integers.
- `ExprEvaluatorBase`: shared visitor base for expression evaluation, handling conditionals, calls, casts, cleanups, temporary scopes, member-pointer access, statement expressions, and common diagnostics.
- `LValueExprEvaluatorBase` / `LValueExprEvaluator`: evaluate lvalues, members, array subscripts, dereferences, references, lambda captures, temporaries, compound literals, typeid/uuid, assignments, and pre/post inc-dec.
- `PointerExprEvaluator`: evaluate pointer prvalues, pointer arithmetic, address-of, casts, `this`, `new`, `source_location`, `SYCLUniqueStableNameExpr`, selected builtins, and memcpy/memmove/memchr-style operations.
- `MemberPointerExprEvaluator`: evaluates member pointer constants and base/derived member-pointer casts.
- `RecordExprEvaluator`: evaluates record prvalues, aggregate initialization, constructor calls, inherited constructors, lambda closure objects, initializer lists, union initialization, and zero-initialization.
- `TemporaryExprEvaluator`: materializes record temporaries into APValue storage.
- `VectorExprEvaluator`: evaluates vector constants, vector casts, vector init lists, unary/binary vector ops, and many target-specific x86 builtin folds.

Visible dependencies:

- Clang AST types: `Expr`, `CallExpr`, `CastExpr`, `CXXConstructExpr`, `CXXNewExpr`, `CXXMethodDecl`, `CXXConstructorDecl`, `CXXDestructorDecl`, `RecordDecl`, `FieldDecl`, `VarDecl`, `QualType`, `ASTContext`.
- Constant-evaluation state: `EvalInfo`, `CallStackFrame`, `CallRef`, `APValue`, `LValue`, `MemberPtr`, `DynAlloc`, `CompleteObject`.
- RAII helpers: `CallScopeRAII`, `FullExpressionRAII`, `BlockScopeRAII`, `ThisOverrideRAII`, `TempVersionRAII`, `SpeculativeEvaluationRAII`.
- LLVM primitives: `APInt`, `APSInt`, `APFloat`, `SmallVector`, `ArrayRef`, endian utilities, arithmetic helpers such as `APIntOps`.
- Diagnostics are emitted through `Info.FFDiag`, `Info.CCEDiag`, and `Info.Note`.

Integration role:

This code is the execution engine behind Clang’s constant folding and constexpr evaluation for many AST node kinds. It bridges parsed AST constructs to APValue state, enforces language-version-specific constexpr rules, models object lifetimes, and emits diagnostics when an expression cannot be a constant expression. It also plugs target ABI details into evaluation through record layouts, alignment, endian-aware object representation, and target builtin IDs.

Risks and sharp edges:

- Lifetime modeling is subtle: construction/destruction, placement new, union active members, lambda captures, reference members, and temporary scopes all mutate APValue state.
- `Info.noteFailure()` paths intentionally keep evaluating in some modes, so changes must preserve failure-vs-diagnostic behavior.
- `bit_cast` correctness depends on target layout, endian conversion, padding/indeterminate bytes, unsupported bit-fields, and APValue kind coverage.
- Dynamic allocation support is deliberately constrained; operator new/delete handling depends on `std::allocator` caller detection and exact allocation kind checks.
- Vector builtin folding is high risk: many x86 cases encode lane widths, mask semantics, signedness, saturation, shuffle control bits, and rounding behavior by hand.
- C++ standard mode checks matter throughout: C++14 mutation, C++20 constexpr allocation/destruction, C++26 void* and placement-new relaxations, and MS constexpr behavior are all visible.

Study notes:

- Track the flow as `Evaluate*` helpers dispatch into visitor classes, which ultimately write `APValue` results or mutate an `LValue` target.
- `This`, `ResultSlot`, and `APValue &Result` are central to in-place construction and elidable temporaries.
- Constructor and destructor evaluators use RAII objects to tell `EvalInfo` which subobjects are under construction or destruction.
- APValue is both a value representation and a lifetime marker: assigning `APValue()` often means the object lifetime has ended or storage is reset.
- The evaluator repeatedly separates “is this allowed in constexpr?” from “can we still fold it for diagnostics or extension behavior,” using `FFDiag`, `CCEDiag`, and speculative evaluation.
