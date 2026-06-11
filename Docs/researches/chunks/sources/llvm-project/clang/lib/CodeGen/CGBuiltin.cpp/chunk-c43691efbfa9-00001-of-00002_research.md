## `sources/llvm-project/clang/lib/CodeGen/CGBuiltin.cpp`

Partial view of Clang CodeGen’s builtin lowering implementation. This file translates Clang builtin calls into LLVM IR, LLVM intrinsics, runtime calls, inline asm, atomics, sanitizer checks, target-specific hooks, and libcalls.

**Purpose and Integration Role**

- Central dispatcher: `CodeGenFunction::EmitBuiltinExpr(...)` handles many generic, C/C++, GNU, MSVC, OpenCL, sanitizer, memory, atomic, FP, vector, matrix, coroutine, and target-adjacent builtins.
- Target dispatch: `EmitTargetBuiltinExpr(...)` routes architecture-specific builtins to emitters such as `EmitX86BuiltinExpr`, `EmitAArch64BuiltinExpr`, `EmitRISCVBuiltinExpr`, `EmitAMDGPUBuiltinExpr`, etc.
- Library fallback: `CodeGenModule::getBuiltinLibFunction(...)` maps builtin IDs to libcalls, with special PPC64 IEEE128 and AIX long-double naming behavior.
- Runtime integration appears through `CreateRuntimeFunction`, OpenCL helper calls, Objective-C runtime hooks, C++ ABI hooks, MSVC CRT setjmp handling, sanitizer emission, and LLVM intrinsic lookup via `CGM.getIntrinsic`.

**Important Symbols and Helpers**

- `shouldEmitBuiltinAsIR(...)`: decides whether selected math builtins like `logb`/`scalbn` should be emitted as IR when libcalls are unavailable and errno/exceptions are disabled.
- `initializeAlloca(...)`: applies trivial auto-var initialization to builtin dynamic allocas using zero or pattern memset, annotated as `"auto-init"`.
- Atomic helpers:
  - `CheckAtomicAlignment(...)` warns on misaligned sync operations and upgrades assumed alignment.
  - `MakeBinaryAtomicValue(...)`, `EmitBinaryAtomicPost(...)`, `MakeAtomicCmpXchgValue(...)`.
  - MSVC-specific variants: `EmitAtomicCmpXchgForMSIntrin(...)`, `EmitAtomicCmpXchg128ForMSIntrin(...)`, `EmitAtomicIncrementValue(...)`, `EmitAtomicDecrementValue(...)`.
- FP intrinsic helpers:
  - `emitUnaryMaybeConstrainedFPBuiltin`, `emitBinaryMaybeConstrainedFPBuiltin`, `emitTernaryMaybeConstrainedFPBuiltin`.
  - These respect constrained FP mode through `CGFPOptionsRAII` and `Builder.getIsFPConstrained()`.
- Object-size support:
  - `emitBuiltinObjectSize`, `evaluateOrEmitBuiltinObjectSize`.
  - Dynamic object size has special support for `counted_by` flexible array members and counted pointer fields via `emitCountedBySize`, `emitCountedByMemberSize`, `emitCountedByPointerSize`.
- Bit operations:
  - `EmitBitCountExpr`, `EmitCheckedArgForBuiltin`, stdc bit builtins, rotates via `emitRotate`, bswap/bitreverse, popcount, clz/ctz, ffs/parity.
- OS log:
  - `generateBuiltinOSLogHelperFunction(...)` builds a linkonce ODR helper that lays out an OS log buffer.
  - `emitBuiltinOSLogFormat(...)` computes layout, handles ARC lifetime extension, and calls the helper.
- Overflow builtins:
  - `EmitOverflowIntrinsic(...)`.
  - Generic and specialized lowering for `__builtin_*_overflow`, including mixed-sign multiply and unsigned multiply with signed result.
- Memory builtins lower to IR memory operations:
  - `memcpy`, `memmove`, `memset`, inline variants, checked `_chk` folds, `bcopy`, `bzero`, `mempcpy`, Objective-C collectable memmove.
- ABI/binary-tooling-relevant builtins:
  - return/frame/stack address, DWARF CFA/register table helpers, EH return, setjmp/longjmp, pointer authentication, vtable pointer access, trap/debugtrap/verbose trap, `__builtin_function_start`.

**Dependencies Visible in This Chunk**

- Clang CodeGen internals: `CodeGenFunction`, `CodeGenModule`, `CGBuilder`, `CGCallee`, `CGFunctionInfo`, `ABIArgInfo`, `TargetCodeGenInfo`, `CGOpenCLRuntime`, `CGObjCRuntime`, `CGCXXABI`, `ConstantEmitter`.
- AST/Sema data: `CallExpr`, `FunctionDecl`, `Builtin::Context`, `QualType`, `RecordDecl`, `FieldDecl`, `PassObjectSizeAttr`, `CountAttributedType`, `StrictFlexArraysLevel`.
- LLVM IR APIs: `IRBuilder`, `Intrinsic`, `Function`, `FunctionType`, `InlineAsm`, `AtomicRMWInst`, `AtomicOrdering`, `MatrixBuilder`, metadata/TBAA, constrained FP calls.
- Target and ABI config: `llvm::Triple`, target long-double format, address spaces, data layout, OpenCL address spaces, sanitizer options.

**Configuration and Behavioral Gates**

- FP lowering depends on `MathErrno`, constrained FP state, exception mode, `OptimizeNoneAttr`, optimization level, and stored FP features.
- PPC64 IEEE quad long double mutates selected `long double` math builtins to `f128` variants.
- Asm labels disable specialized builtin lowering by setting `BuiltinIDIfNoAsmLabel` to `0`.
- Sanitizer behavior affects builtin argument checks, assume checks, alignment checks, and signed-overflow handling.
- Target OS/arch changes lowering for MSVCRT `setjmp`, MSVC wide memory functions, `__fastfail`, OpenCL, pointer authentication, and target-specific builtin dispatch.
- Dynamic object size special handling is gated by `IsDynamic`.

**Risks and Sharp Edges**

- Huge switch-based dispatcher: adding a builtin risks incorrect interaction with asm-label suppression, FP constrained mode, sanitizer checks, or target-specific behavior.
- Atomic lowering is alignment-sensitive; `CheckAtomicAlignment` may silently strengthen IR alignment after warning, which affects generated code assumptions.
- Several paths intentionally fall back by `break`, relying on later generic libcall handling not visible in this chunk.
- `counted_by` object-size logic is complex and tightly coupled to AST shape; side-effecting indices and unsupported expression forms fall back conservatively.
- MSVC intrinsics encode ABI quirks directly, including volatile atomics, argument order swaps for cmpxchg, and special 128-bit compare-exchange alignment.
- Some comments mark incomplete strict-FP support, e.g. constrained `sincos`, `modf`, `exp10`, and SNaN behavior in classification helpers.
- Inline asm use for x86 bit-test and `__fastfail` is architecture-specific and constraint-sensitive.
- OpenCL enqueue and pipe lowering hardcodes runtime function names/signatures in this visible portion.

**Study Notes**

- Start with `EmitBuiltinExpr`: it is the main map from `Builtin::BI...` IDs to IR behavior.
- Builtins often prefer LLVM intrinsics when semantics are pure or optimizer-relevant, and runtime/libcalls when ABI/runtime behavior matters.
- Many helpers preserve C/C++ frontend semantics explicitly: side effects, volatile, ARC lifetimes, errno, FP exceptions, sanitizer diagnostics, address spaces, and ABI-passed object sizes.
- For compiler-backend study, trace one family end to end: memory builtins, atomics, FP math, object size, or bit operations. Each shows a different pattern of lowering from AST-level builtin to LLVM IR.
