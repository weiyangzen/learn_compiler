## `sources/llvm-project/clang/lib/CodeGen/CGCall.cpp`

This chunk covers the tail of call emission return handling, callee preparation for virtual calls, vararg extraction, and a small RAII helper for debug-location suppression.

Important symbols and behavior:

- `CodeGenFunction::EmitCall` return path handles `ABIArgInfo::TargetSpecific` by computing a destination address, asking target ABI code to store the coerced call result via `CGM.getABIInfo().createCoercedStore(...)`, then converting the temporary/addressed value back to an `RValue`.
- Return ABI kinds `Expand` and `IndirectAliased` are rejected for return values with `llvm_unreachable`.
- After call result materialization, scalar returns may emit assumptions for `assume_aligned` and `alloc_align` attributes through `AssumeAlignedAttrEmitter` and `AllocAlignAttrEmitter`.
- `CallLifetimeEndAfterCall` entries are emitted manually after the call, reusing cleanup-style logic without the full cleanup mechanism.
- Nontrivial C struct return values may get a destroy cleanup pushed when the return slot is not externally destructed.
- Debug info integration emits callee function declaration metadata for call-site debug info when enabled and not suppressed by `NoDebugAttr`, and records virtual call target information.
- `CGCallee::prepareConcreteCallee` resolves virtual callees through `CGM.getCXXABI().getVirtualFunctionPointer(...)`; non-virtual callees are returned unchanged.
- `CodeGenFunction::EmitVAArg` selects Microsoft or platform varargs handling, emits variably modified type metadata if needed, then delegates actual ABI lowering to `CGM.getABIInfo()`.
- `DisableDebugLocationUpdates` disables debug info updates in its constructor and restores them in its destructor.

Dependencies visible in this chunk:

- LLVM IR/call infrastructure: `llvm_unreachable`, `llvm::CallBase`-like `CI`, `llvm::DINode`.
- Clang CodeGen abstractions: `CodeGenFunction`, `CodeGenModule`, `CGCallee`, `RValue`, `Address`, `AggValueSlot`, `ABIArgInfo`, `CGDebugInfo`.
- ABI hooks: `CGM.getABIInfo()`, `CGM.getCXXABI()`.
- AST/debug inputs: `QualType`, `GlobalDecl`, `FunctionArgList`, `CallExpr`, `VAArgExpr`, `NoDebugAttr`.

Integration role:

- This is a central boundary between AST-level call semantics and target ABI-specific LLVM IR generation.
- It lets target ABI implementations control return-value coercion and varargs lowering while keeping common call lifecycle, cleanup, and debug-info behavior in `CGCall.cpp`.
- It also bridges frontend C++ virtual dispatch representation into concrete callable LLVM values before call emission.

Risks and edge cases:

- `TargetSpecific` return handling must keep `DestPtr`, `StorePtr`, volatility, and temporary allocation consistent; an invalid destination triggers a nonvolatile temp fallback.
- Incorrect ABI classification reaching `Expand` or `IndirectAliased` for returns is treated as an internal compiler error.
- Debug call-site metadata construction builds a temporary `CodeGenFunction`; mismatches between `CalleeDecl`, `CalleeGlobalDecl`, result type, and argument list could affect debug info quality.
- Varargs correctness depends entirely on selecting the right ABI path, especially for Microsoft ABI vs platform default ABI.
- `DisableDebugLocationUpdates` assumes disable/enable calls are balanced and safe under nesting according to surrounding implementation not shown here.

Study notes:

- Read this chunk as late-stage call cleanup and metadata plumbing, not initial call construction.
- The important pattern is delegation: target-specific ABI work is pushed into `ABIInfo`, C++ dispatch into `CXXABI`, and debug metadata into `CGDebugInfo`.
- The visible code is defensive around invalid ABI states using `llvm_unreachable`, indicating earlier ABI classification is expected to guarantee valid cases.
