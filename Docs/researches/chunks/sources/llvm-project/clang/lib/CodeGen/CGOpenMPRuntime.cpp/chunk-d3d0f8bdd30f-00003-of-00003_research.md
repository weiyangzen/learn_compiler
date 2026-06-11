## `sources/llvm-project/clang/lib/CodeGen/CGOpenMPRuntime.cpp`

This chunk implements late-stage Clang code generation support for several OpenMP runtime features: `declare simd` metadata emission, `doacross` ordered dependencies, OpenMP allocator-backed local variables, nontemporal tracking, `lastprivate(conditional:)`, and SIMD-only runtime restrictions.

Important symbols and behavior:

- `emitDoacrossInit` builds an implicit `struct kmp_dim { i64 lo; i64 up; i64 st; }`, creates a stack array of dimensions, fills upper bounds and stride, then calls `__kmpc_doacross_init`. It pushes `DoacrossCleanupTy` so `__kmpc_doacross_fini` runs on normal and EH cleanup paths.
- `EmitDoacrossOrdered<T>` emits counter arrays for `depend(source/sink)` or `doacross(source/sink)` clauses and dispatches to `__kmpc_doacross_post` or `__kmpc_doacross_wait`.
- `emitCall` / `emitOutlinedFunctionCall` centralize runtime/outlined calls and use `EmitNounwindRuntimeCall` when the callee function is marked `doesNotThrow`.
- `getAllocatorVal`, `getAlignmentValue`, and `getAddressOfLocalVariable` implement allocation for variables with `OMPAllocateDeclAttr`, including aligned allocation, size rounding, untied-task address handling, and cleanup through `__kmpc_free`.
- `NontemporalDeclsRAII` tracks variables named in `nontemporal` clauses by pushing/popping a runtime stack of `ValueDecl`s.
- `UntiedTaskLocalDeclsRAII` maps the current LLVM function to stored local-variable addresses for untied task codegen.
- `LastprivateConditionalRAII` manages OpenMP 5.0 `lastprivate(conditional:)` analysis state, including disabling inner analysis for variables captured/private/reduced/linearized in nested target/task/private contexts.
- `emitLastprivateConditionalInit`, `checkAndEmitLastprivateConditional`, `checkAndEmitSharedLastprivateConditional`, and `emitLastprivateConditionalFinalUpdate` implement conditional lastprivate storage, update arbitration, fired-state tracking, and final copy-back.
- `CGOpenMPSIMDRuntime` overrides many full OpenMP runtime entry points with `llvm_unreachable("Not supported in SIMD-only mode")`; only simple reduction forwarding and `emitTargetGlobal` returning `false` are visible exceptions.

Dependencies and integration role:

- Heavily depends on Clang CodeGen infrastructure: `CodeGenFunction`, `CodeGenModule`, `ASTContext`, `LValue`, `Address`, `EHScopeStack`, `CapturedStmt`, and clause AST nodes.
- Uses LLVM IR APIs and OpenMP lowering support: `llvm::OpenMPIRBuilder`, `llvm::FunctionCallee`, `llvm::GlobalVariable`, `llvm::APSInt`, `llvm::omp::RuntimeFunction`.
- Integrates Clang AST OpenMP clauses with runtime ABI calls such as `__kmpc_doacross_init`, `__kmpc_doacross_fini`, `__kmpc_doacross_post`, `__kmpc_doacross_wait`, `__kmpc_alloc`, `__kmpc_aligned_alloc`, and `__kmpc_free`.
- The `declare simd` portion emits architecture-specific variants for x86 and AArch64, including SVE/NEON validation and vector-function signature data.

Risks and notable edge cases:

- Many paths rely on assertions for invariants such as parameter lookup, known lastprivate registrations, source/sink clause kind, and scalar-only handling.
- `emitLastprivateConditionalUpdate` explicitly rejects aggregate lastprivate conditional values via `llvm_unreachable`.
- Pointer/reference linear stride scaling depends on correct pointee/reference type sizing.
- SIMD-only mode is intentionally narrow; accidentally routing unsupported OpenMP constructs into `CGOpenMPSIMDRuntime` will hard-fail.
- The inner parallel-region lastprivate conditional path uses structural pointer casts and unordered volatile atomic stores to a fired flag, which is ABI/layout-sensitive.

Study notes:

- This code is a useful map of how OpenMP semantic clauses become runtime ABI calls and temporary IR data structures.
- RAII classes here are important because OpenMP codegen state is stack-scoped: nontemporal sets, untied-task locals, and lastprivate conditional metadata must be restored precisely.
- `lastprivate(conditional:)` is implemented with per-variable hidden storage plus a global “last observed iteration/value” pair guarded by a critical region unless compiling in OpenMP SIMD-only mode.
- `CGOpenMPSIMDRuntime` documents the boundary between `-fopenmp-simd` support and full OpenMP runtime support by making unsupported operations explicit unreachable paths.
