## `sources/llvm-project/llvm/lib/IR/Core.cpp`
Purpose: this is the bulk of LLVM IR’s C API shim for `libLLVMCore`, translating opaque `LLVM*Ref` handles into C++ IR objects and exposing creation/query/mutation for contexts, modules, types, values, metadata, builders, passes, memory buffers, and threading.

Important symbols/configuration:
- `DEFINE_SIMPLE_CONVERSION_FUNCTIONS`, `wrap(...)`, `unwrap(...)` are the core ABI bridge.
- `initializeCore(PassRegistry&)` registers legacy core passes.
- `getGlobalContext()` and `LLVMGetGlobalContext()` provide the process-wide fallback context.
- Large enum/flag mappers convert C ABI enums to C++ enums: module flags, opcodes, GEP no-wrap flags, fast-math flags, atomic orderings/RMW ops.
- Builder entrypoints (`LLVMCreateBuilder*`, `LLVMBuild*`) are thin wrappers over `IRBuilder<>`.
- Debug-info C API now hardcodes “new debug info format” support: `LLVMIsNewDbgInfoFormat()` returns `true`; disabling it is `llvm_unreachable`.

Dependencies:
- Depends broadly on `llvm-c/*` ABI headers and most core IR classes: `Module`, `Type`, `Value`, `Instruction`, `IRBuilder`, `DebugInfoMetadata`, `Intrinsic`, `PassManager`, `MemoryBuffer`, `raw_ostream`, etc.
- Pulls in `Instruction.def` and `Value.def` for opcode/value-kind table generation.

Integration role:
- This is the stable C-facing façade used by non-C++ consumers, bindings, FFI layers, binary tooling, and frontends that must construct or inspect LLVM IR without depending on C++ APIs.
- It also centralizes several ABI-era compatibility choices, especially around opaque pointers, debug-info migration, and legacy pass-manager access.

Risks:
- Lifetime-sensitive string APIs are everywhere; callers must distinguish borrowed pointers from duplicated messages. `LLVMCreateMessage`/`LLVMDisposeMessage` define the owned-message contract.
- Several APIs hard abort on invalid state via `assert`/`llvm_unreachable`, so the C API is not fully defensive.
- Visible bug risk: `LLVMGetTarget()` returns `getTargetTriple().str().c_str()`, which is a pointer into a temporary string.
- Visible bug risk: `LLVMGetEnumAttributeValue()` returns `0` when `Attr.isEnumAttribute()` is true, which looks inverted relative to the function name.
- Opaque-pointer migration is encoded here: `LLVMPointerType()` ignores pointee type except for context selection, `LLVMPointerTypeIsOpaque()` always returns `true`, and typed pointers are rejected in `LLVMGetTypeKind()`.

Study notes:
- Read this as a taxonomy of the LLVM C API surface, not as deep IR logic.
- The most important patterns are handle conversion, enum translation, ownership/lifetime conventions, and how modern IR semantics are backported into the C ABI.
- For any specific API family, find the wrapper here, then map directly to the underlying C++ method it forwards to.

## `sources/llvm-project/llvm/lib/IR/CycleInfo.cpp`
Purpose: forces concrete instantiation of the generic IR cycle-analysis templates for SSA IR.

Important symbols/configuration:
- Explicit instantiations:
  - `GenericCycleInfo<SSAContext>`
  - `GenericCycle<SSAContext>`

Dependencies:
- `llvm/IR/CycleInfo.h` declares the SSA specialization surface.
- `llvm/ADT/GenericCycleImpl.h` provides the template implementation.
- `llvm/IR/CFG.h` supplies CFG traversal primitives used by the generic cycle machinery.

Integration role:
- Keeps template code out of headers-only instantiation at every use site and ensures the IR library exports the SSA cycle-analysis implementation.

Risks:
- Almost no local logic; behavior is entirely in the included templates.
- Any ABI or algorithm change here really comes from `GenericCycleImpl.h` or `CycleInfo.h`, not this file.

Study notes:
- Treat this as a linkage/instantiation unit.
- Real analysis behavior must be studied in the generic template implementation and the `SSAContext` traits, not here.

## `sources/llvm-project/llvm/lib/IR/DIBuilder.cpp`
Purpose: implements `DIBuilder`, LLVM’s stateful builder for debug metadata graphs and debug records, including compile units, types, scopes, imported entities, variables, macros, subprograms, and insertion of debug IR artifacts.

Important symbols/configuration:
- Constructor seeds builder state from an existing `DICompileUnit` (`EnumTypes`, retained types, globals, imported modules, macros).
- `trackIfUnresolved()` and `UnresolvedNodes` manage temporary/unresolved metadata until `finalize()`.
- `finalize()` is the key lifecycle boundary: flushes accumulated arrays back into the compile unit, finalizes subprogram retained nodes, resolves temp macro files, resolves remaining cycles, then disables unresolved-node mode.
- `getNonCompileUnitScope()` normalizes scopes because many metadata nodes cannot directly use a compile unit as lexical scope.
- Type/subprogram creation uses a mix of `get`, `getDistinct`, and `getTemporary`; this file decides when uniqueness vs distinct identity matters.
- New debug-record insertion path is prominent:
  - `insertDbgVariableRecord`
  - `insertDbgValueIntrinsic`
  - `insertDeclare`
  - `insertDeclareValue`
  - `insertDbgAssign`
  - `insertLabel`

Dependencies:
- Heavy dependence on debug metadata classes from `llvm/IR/DIBuilder.h`, `DebugInfo.h`, `DebugInfoMetadata.h`, plus `LLVMContextImpl` internals.
- Uses DWARF tags/constants from `llvm/BinaryFormat/Dwarf.h`.
- Uses IR objects (`Module`, `Constant`, `IRBuilder`, `BasicBlock`, `Instruction`) when debug metadata must be tied to actual IR.

Integration role:
- This is the central construction API for frontend-generated debug info and for passes that need to synthesize or preserve source-level metadata.
- It bridges metadata graph construction with actual IR placement, especially via `DbgVariableRecord`/`DbgLabelRecord`.
- It also preserves builder-side bookkeeping that raw `MDNode::get*` calls would not handle, such as retained nodes, imported-entity tracking, and temporary-node resolution.

Risks:
- `finalize()` is semantically required; skipping it leaves retained arrays, macros, and unresolved cycles in an incomplete state.
- Many functions rely on strict scope/subprogram invariants enforced by `assert`, especially for locals and inserted debug records.
- Temporary-node replacement is subtle: `replaceVTableHolder` and `replaceArrays` explicitly guard against orphaning self-referential cycles.
- Distinct vs uniqued vs temporary node selection affects identity, deduplication, and RAUW behavior; this file encodes those policy choices.
- Global/local retention behavior is stateful: whether a node is recorded in CU arrays or subprogram retained nodes depends on scope category and `AlwaysPreserve`.

Study notes:
- The file has two big themes: metadata graph construction and delayed finalization.
- Start with `finalize()`, `createCompileUnit()`, and the various `create*Type` / `createFunction` methods to understand data ownership.
- Then study the debug-record insertion helpers to see how metadata is attached to live IR in the newer record-based model.

## `sources/llvm-project/llvm/lib/IR/DIExpressionOptimizer.cpp`
Purpose: performs small, local constant-folding and canonicalization passes over `DIExpression` DWARF op streams.

Important symbols/configuration:
- `isConstantVal()` detects `DW_OP_constu`.
- `canonicalizeDwarfOperations()` normalizes:
  - `DW_OP_plus_uconst` -> `DW_OP_constu <n> DW_OP_plus`
  - `DW_OP_lit<n>` -> `DW_OP_constu <n>`
- `foldOperationIfPossible()` implements safe folding for `plus`, `minus`, `shl`, `shr`, `mul`, `div`, returning `nullopt` on overflow/invalid cases.
- Pattern-specific folders:
  - `tryFoldNoOpMath`
  - `tryFoldConstants`
  - `tryFoldCommutativeMath`
  - `tryFoldCommutativeMathWithArgInBetween`
- `optimizeDwarfOperations()` converts normalized forms back into more compact encodings where possible.
- `DIExpression::foldConstantMath()` orchestrates the full transform.

Dependencies:
- Uses DWARF opcode constants from `llvm/BinaryFormat/Dwarf.h`.
- Uses `DIExpression`, `DIExpressionCursor`, and debug metadata helpers from `llvm/IR/DebugInfoMetadata.h`.
- Relies on LLVM math helpers like `SaturatingAdd`, `SaturatingMultiply`, `countl_zero`, `countr_zero`.

Integration role:
- This is a local peephole optimizer for debug expressions, reducing redundant or foldable DWARF operations before they are stored or emitted.
- It improves compactness and likely downstream consumer simplicity without changing semantics.

Risks:
- The optimizer is intentionally conservative; it bails out on overflow, underflow, invalid shifts, or division by zero rather than guessing.
- It only handles a narrow subset of ops and patterns; more complex expressions remain unchanged.
- Cursor location management is mutation-heavy (`erase`, restart from beginning), so correctness depends on the small helper routines staying in sync with DWARF operand sizes.

Study notes:
- The algorithm is easier to read as a rewrite system over opcode sequences than as generic expression evaluation.
- Canonicalize first, fold on normalized patterns, then re-compress back to preferred DWARF encodings.
- The presence of `DW_OP_LLVM_arg` in one fold rule shows this optimizer is aware of LLVM-specific debug-expression extensions, not just standard DWARF ops.
