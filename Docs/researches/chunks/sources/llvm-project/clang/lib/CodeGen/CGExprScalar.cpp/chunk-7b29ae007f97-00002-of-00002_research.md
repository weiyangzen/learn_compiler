## `sources/llvm-project/clang/lib/CodeGen/CGExprScalar.cpp` (chunk)

This chunk implements sanitizer-aware emission for in-bounds GEPs in Clang CodeGen. Its main purpose is to compute a pointer result plus runtime validity checks for `-fsanitize=pointer-overflow`, while falling back to ordinary `CreateGEP(..., inBounds)` when that sanitizer is disabled.

Important symbols and behavior visible here:
- `CodeGenFunction::EmitCheckedInBoundsGEP(...)` exists in two layers:
  - A lower-level form operating on raw pointer values and emitting checks before returning `GEPVal`.
  - An `Address`-based wrapper that either emits a plain GEP or routes through the checked form, then rewraps with `RawAddress(...)`.
- `SanOpts.has(SanitizerKind::PointerOverflow)` gates all extra checking.
- `PerformNullCheck` and `PerformOverflowCheck` decide which dynamic conditions are collected into `Checks`.
- `EvaluatedGEP.TotalOffset` and `EvaluatedGEP.OffsetOverflows` are central precomputed inputs; this code trusts earlier offset evaluation and only validates the final pointer arithmetic result.
- `SignedIndices` and `IsSubtraction` select the comparison strategy:
  - signed offset: compare computed/base ordering based on offset sign
  - unsigned addition: result must be `>=` base
  - unsigned subtraction: result must be `<=` base
- `llvm::GEPNoWrapFlags::inBounds()` is always used in the non-sanitized fast path, with `noUnsignedWrap()` added only for unsigned non-subtraction cases.

Dependencies visible in the chunk:
- LLVM IRBuilder operations such as `CreatePtrToInt`, `CreateAdd`, `CreateICmp*`, `CreateSelect`, `CreateAnd`, `CreateNot`.
- LLVM integer/pointer types via `IntPtrTy`, `llvm::ConstantInt::getNullValue`.
- Clang sanitizer plumbing via `SanitizerKind::PointerOverflow`, `EmitCheck`, `EmitCheckSourceLocation`, and `CheckHandler`.
- Clang address abstraction via `Address`, `RawAddress`, and `Addr.emitRawPointer(*this)`.

Integration role:
- This sits at the boundary between Clang AST/semantic intent (“inbounds GEP”) and LLVM IR generation.
- It ensures sanitizer-instrumented builds preserve source-level provenance checks without poisoning the emitted runtime arguments: the runtime receives `IntPtr` and `ComputedGEP`, not the possibly poisoned `GEPVal`.
- The wrapper preserves alignment and element-type metadata when rebuilding an `Address`.

Risks and edge cases visible here:
- Correctness depends on `EvaluatedGEP.TotalOffset` and `OffsetOverflows` being computed consistently with the eventual GEP semantics; any mismatch would invalidate the runtime check logic.
- The signed-index path is subtle: it mixes unsigned base-pointer comparison with signed offset sign tests, which is easy to misunderstand or regress.
- Null handling is intentionally strict: null base requires null result and vice versa. That matches the inbounds rule described in comments, but it is a delicate semantic contract.
- The early return for zero total offset avoids checks entirely; that is efficient, but worth remembering when tracing why some inbounds GEPs are not instrumented.

Study notes:
- Read this as “reconstruct GEP legality from integer pointer arithmetic,” not as ordinary address computation.
- The comments are part of the implementation contract; they explain why each comparison proves absence of wrap.
- The `Address` overload is the easier entry point for call-site analysis; the raw-pointer overload is where the actual sanitizer logic lives.
