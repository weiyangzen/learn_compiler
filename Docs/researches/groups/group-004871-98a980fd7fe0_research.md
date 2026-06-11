## `sources/llvm-project/clang/lib/CodeGen/ABIInfoImpl.h`
Purpose: declares shared ABI-lowering helpers used by Clang IRGen, especially for return/argument classification, `va_arg` lowering, record passing, and structural emptiness/single-element queries.

Important symbols/configuration:
- `DefaultABIInfo : ABIInfo` is the fallback ABI model; it classifies args/results, fills `CGFunctionInfo`, and emits `va_arg`.
- `emitVoidPtrDirectVAArg` / `emitVoidPtrVAArg` encode the common “`void*` slot array” varargs ABI, with knobs for slot size, over-alignment, and big-endian right-adjustment.
- `getRecordArgABI`, `classifyReturnType`, `useFirstFieldIfTransparentUnion` are ABI policy helpers reused by target ABIs.
- `isEmptyField*`, `isEmptyRecord*`, `isSingleElementStruct`, `isSIMDVectorType`, `isRecordWithSIMDVectorType` are layout-sensitive predicates that feed calling convention/layout decisions.

Dependencies:
- Built on `ABIInfo`, `CGCXXABI`, `CGFunctionInfo`, `CodeGenFunction`, `ASTContext`, `QualType`, and LLVM IR types/blocks/values.
- Strongly coupled to AST record layout and C++ ABI policy.

Integration role:
- This is the declaration hub that target-specific ABI implementations depend on for common logic, especially around aggregates, transparent unions, and varargs stack slot handling.

Risks:
- ABI correctness is highly sensitive to subtle layout rules (`[[no_unique_address]]`, flexible arrays, transparent unions, endian slot adjustment).
- Many helpers are policy-heavy; a wrong emptiness/single-element classification can silently miscompile calls.

Study notes:
- Read alongside the `.cpp` definitions and target ABI subclasses.
- Follow the varargs helpers first; they expose the most reusable ABI mechanics in this header.

## `sources/llvm-project/clang/lib/CodeGen/Address.h`
Purpose: defines the core IRGen address abstractions that carry pointer, pointee IR type, alignment, non-null knowledge, and optionally pointer-authentication state.

Important symbols/configuration:
- `RawAddress` is the minimal unsigned-pointer form: pointer + element type + `CharUnits` alignment + known-nonnull bit.
- `Address` extends that with signed-pointer support via `CGPointerAuthInfo` and deferred `Offset`; `emitRawPointer` authenticates/applies offset lazily.
- `ConstantAddress` narrows `RawAddress` to constant LLVM pointers.
- Utility mutators such as `withElementType`, `withAlignment`, `withPointer`, `replaceBasePointer`, `setKnownNonNull` preserve invariants while changing one dimension.

Dependencies:
- `CGPointerAuthInfo`, `CharUnits`, LLVM `Value`, `PointerType`, `Constant`, `PointerIntPair`.
- `CodeGenFunction` is needed only when materializing signed pointers (`emitRawPointerSlow`, resigning).

Integration role:
- `Address` is a foundational CodeGen carrier used below `LValue`: loads/stores, GEPs, casts, atomics, temporaries, and pointer-auth flows all rely on it.

Risks:
- Invariants are strict: non-null pointer, non-null element type, non-zero alignment.
- `withElementType` and `setElementType` are semantically delicate for signed/offset addresses.
- Confusing base pointer vs authenticated raw pointer can produce wrong IR when pointer auth is enabled.

Study notes:
- Distinguish “base pointer” from “usable raw pointer”.
- Track where callers intentionally stay in `Address` form to delay auth and preserve alignment metadata.

## `sources/llvm-project/clang/lib/CodeGen/BackendConsumer.h`
Purpose: declares the AST consumer that owns Clang-to-LLVM backend handoff, module linking, and backend diagnostic translation.

Important symbols/configuration:
- `BackendConsumer : ASTConsumer` holds `CompilerInstance`, diagnostics/options references, output stream, VFS, timer state, `BackendAction`, `CodeGenerator`, and pending `LinkModules`.
- AST entrypoints (`HandleTopLevelDecl`, `HandleTranslationUnit`, `HandleInlineFunctionDefinition`, `HandleVTable`, etc.) define how IR generation tracks AST events.
- `ManglingFullSourceLocs` caches hashed mangled names to `FullSourceLoc` for later backend diagnostic recovery when AST context may no longer be available.
- Specialized diagnostic handlers cover inline asm, source-manager diagnostics, stack/resource limits, unsupported features, optimization remarks/failures, `dontcall`, and misexpect.

Dependencies:
- `BackendUtil.h`, `CodeGenAction.h`, LLVM diagnostic classes, timers, VFS, `CodeGenerator`.
- Tied to AST entities (`VarDecl`, `FunctionDecl`, `TagDecl`, `CXXRecordDecl`) and LLVM `Module`.

Integration role:
- This is the front-end/backend bridge used by codegen actions: it accumulates IR, links extra modules, then routes backend diagnostics back into Clang source locations.

Risks:
- Mangled-name hashing trades memory for possible source-location collisions.
- Diagnostic quality depends on preserved debug info and module context.
- Linking and AST callbacks share ownership/state; sequencing bugs would be hard to diagnose.

Study notes:
- Read with the `.cpp` and `BackendUtil.cpp`; this header mostly defines the control surface and persistent state.

## `sources/llvm-project/clang/lib/CodeGen/BackendUtil.cpp`
Purpose: implements backend orchestration from finished LLVM IR module to optimized IR/bitcode/assembly/object output, including target-machine creation, pass-pipeline construction, profiling/sanitizer setup, ThinLTO, and embedding helpers.

Important symbols/configuration:
- `EmitAssemblyHelper` owns `TargetMachine` creation and splits work into `RunOptimizationPipeline` and `RunCodegenPipeline`.
- `initTargetOptions` is the main translation layer from Clang `CodeGenOptions`/`LangOptions`/`TargetOptions` into LLVM `TargetOptions` and `MCOptions`.
- `addSanitizers`, `addKCFIPass`, `addLowerAllowCheckPass` register extension-point callbacks on the new pass manager.
- `RunOptimizationPipeline` constructs `PassBuilder`, PGO options, pipeline tuning options, analyses, plugin callbacks, LTO mode, instrumentation, verification, and IR/bitcode emission passes.
- `RunCodegenPipeline` still uses legacy PM for machine code emission.
- `runThinLTOBackend` handles distributed/importing ThinLTO backend execution.
- Public entrypoints: `emitBackendOutput`, `EmbedBitcode`, `EmbedObject`.

Dependencies:
- Very broad: Clang diagnostics/options/frontend state; LLVM pass manager, codegen, LTO, profiling, sanitizers, plugins, bitcode IO, target registry, VFS, timers.
- Includes extension/plugin hooks via `llvm/Support/Extension.def` and pass plugins from `CompilerInstance`.

Integration role:
- Central backend driver for Clang CodeGen: everything after IR construction funnels through here.
- Also enforces DataLayout consistency between Clang target info and LLVM target machine.

Risks:
- `setCommandLineOpts` explicitly notes non-thread-safe global `cl::opt` parsing.
- Pipeline shape depends on many flags; interactions among sanitizers, profiling, LTO, plugins, and debug instrumentation are easy regression points.
- ThinLTO path has sandbox bypass and “empty object” fallback behavior that affects distributed builds.
- Mixed new-PM optimization and legacy-PM codegen means behavior spans two pass infrastructures.

Study notes:
- Start with `emitBackendOutput -> EmitAssemblyHelper::emitAssembly`.
- Then trace `initTargetOptions`, `RunOptimizationPipeline`, and only after that the ThinLTO special case.
- The file is mostly option plumbing plus pass scheduling; separate policy decisions from mechanics while reading.

## `sources/llvm-project/clang/lib/CodeGen/CGAtomic.cpp`
Purpose: emits LLVM IR for Clang atomic expressions, atomic loads/stores/CAS/update loops, and libcall fallbacks for unsupported sizes/layouts.

Important symbols/configuration:
- `AtomicInfo` is the core helper object: it normalizes the target lvalue, computes atomic/value size and alignment, tracks evaluation kind, decides inline vs libcall, and converts between atomic-layout memory and user-visible values.
- It handles simple atomics, bit-fields, vector elements, and ext-vector elements, including padding-aware temporaries and zero-initialization requirements.
- `EmitAtomicExpr` is the frontend dispatcher for all `AtomicExpr` variants; it decodes operands/order/scope, diagnoses misalignment/oversize, selects libcall vs inline IR, and handles dynamic ordering/scope with CFG switches.
- `emitAtomicCmpXchg*`, `EmitAtomicOp`, `EmitPostAtomicMinMax` implement compare-exchange and atomicrmw families.
- `EmitAtomicLoad`, `EmitAtomicStore`, `EmitAtomicCompareExchange`, `EmitAtomicUpdate`, `EmitAtomicInit` are `CodeGenFunction` entrypoints used elsewhere in IRGen.

Dependencies:
- Heavy use of `CodeGenFunction`, `CodeGenModule`, `LValue`, `RValue`, `AggValueSlot`, `ASTContext`, `TargetInfo`, LLVM atomics (`LoadInst`, `StoreInst`, `AtomicCmpXchgInst`, `AtomicRMWInst`), and `DataLayout`.

Integration role:
- This is the atomic lowering engine for C11/C++ atomics, GNU `__atomic*`, OpenCL/HIP scoped atomics, and `/volatile:ms` inline-atomic behavior.

Risks:
- Correctness depends on exact size/alignment/layout normalization, especially for padded atomics and bit-fields.
- Dynamic ordering/scope paths duplicate CFG for each legal case; easy place for missing cases or undefined-behavior fallbacks.
- Large or non-power-of-two atomics deliberately force libcalls; backend/frontend split must match LLVM atomic libcall ABI.
- Casting through integer types for non-integer atomics is subtle, especially cmpxchg and floating-point cases.

Study notes:
- Read `AtomicInfo` first; almost every public routine is a thin strategy wrapper around it.
- Separate three cases while studying: simple inline IR, frontend libcalls, and non-simple lvalues lowered via CAS loops.
- Watch the distinction between atomic object layout and exposed value layout; much of the complexity exists to bridge that gap.
