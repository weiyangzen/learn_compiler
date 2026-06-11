## `sources/llvm-project/clang/lib/CodeGen/SwiftCallingConv.cpp`
Purpose: implements Clang CodeGen lowering for the Swift calling convention by decomposing C/C++/LLVM types into ABI-relevant storage components, then classifying returns/arguments as ignored, direct, expanded/coerced, or indirect.

Important symbols/configuration:
- `SwiftAggLowering` is the core layout builder. `addTypedData(...)` recursively decomposes records, arrays, complex numbers, atomics, member pointers, vectors, integers, and bit-fields into `Entries` covering byte ranges plus an LLVM scalar/vector type or `nullptr` for opaque storage.
- `addEntry`, `splitVectorEntry`, `finish`, `enumerateComponents`, `getCoerceAndExpandTypes`, and `shouldPassIndirectly` form the main pipeline: collect overlapping typed ranges, resolve conflicts, merge/opaque problematic regions, chunk opaque data into integer-sized units, then synthesize coercion/expansion types.
- ABI helpers defer target policy to `SwiftABIInfo` via `getSwiftABIInfo`, including `shouldPassIndirectly`, `isLegalVectorType`, and `isSwiftErrorInRegister`.
- Legality/alignment rules are centralized in `isLegalIntegerType`, `isLegalVectorType`, `splitLegalVectorType`, `legalizeVectorType`, `getMaximumVoluntaryIntegerSize`, and `getNaturalAlignment`.
- `classifyType`, `classifyReturnType`, `classifyArgumentType`, and `computeABIInfo` are the public classification entry points used to populate `CGFunctionInfo`.

Dependencies:
- Uses `CodeGenModule`, `ABIArgInfo`, `CGFunctionInfo`, `TargetCodeGenInfo`, `SwiftABIInfo`, AST layout APIs (`ASTRecordLayout`, `RecordDecl`, `FieldDecl`, `ComplexType`, etc.), and LLVM IR types/layout queries.
- Record passing decisions partially rely on semantic info from `RecordDecl::canPassInRegisters()` in `mustPassRecordIndirectly`.

Integration role:
- Sits between Clang AST type information and the final LLVM ABI argument description for Swift-call functions.
- Converts mixed-language aggregates into a stable ABI surface that target-specific Swift ABI hooks can reason about.
- Handles special cases where source-language aggregates do not map cleanly to legal LLVM register types.

Risks:
- Overlap/conflict resolution in `addEntry` is subtle; unions, misaligned fields, and mixed vector/scalar overlays can force entries opaque, which may affect register passing decisions.
- `getCommonType` intentionally merges some integer/pointer/vector cases heuristically; this is ABI-sensitive and could hide target-specific distinctions.
- `getNaturalAlignment` uses rounded-up store size rather than ABI alignment, assuming Swift’s rules tolerate that; changes in target ABI expectations could break this assumption.
- Vector legalization assumes fixed vectors and comments explicitly assume no multiple vector register sets; that is a portability constraint.

Study notes:
- Read `finish()` carefully: it is the normalization step that turns partially typed storage into chunked integer units and explains why opaque ranges can still be expanded safely.
- `getCoerceAndExpandTypes()` distinguishes a padding-preserving coercion struct from an unpadded expansion type; that dual result is central to `ABIArgInfo::getCoerceAndExpand`.
- The file’s design is “target hooks + generic aggregate decomposition”: target-specific policy is deliberately narrow, while most complexity lives in generic byte-range bookkeeping.

## `sources/llvm-project/clang/lib/CodeGen/TargetBuiltins/AMDGPU.cpp`
Purpose: lowers AMDGPU and related builtins to LLVM IR intrinsics, atomic/fence instructions, metadata, and ABI-version-dependent runtime queries for Clang CodeGen.

Important symbols/configuration:
- `CodeGenFunction::EmitAMDGPUBuiltinExpr` is the main dispatcher. It maps many `clang::AMDGPU::BI__builtin_*` IDs to intrinsic calls, custom marshaling, metadata attachment, or explicit IR construction.
- Helper families:
  - FP helpers: `emitBinaryExpMaybeConstrainedFPBuiltin`, `emitFPIntBuiltin`.
  - ABI/runtime queries: `EmitAMDGPUDispatchPtr`, `EmitAMDGPUImplicitArgPtr`, `EmitAMDGPUWorkGroupSize`, `EmitAMDGPUGridSize`, plus `emitAMDGPUWorkGroupSizeV4/V5`.
  - Texture/image helpers: `loadTextureDescPtorAsVec8I32`, `emitAMDGCNImageOverloadedReturnType`.
  - Atomic/scope helpers: `mapCABIAtomicOrdering`, `getAMDGPUSyncScopeStr`, `emitScopeMD`, `ProcessOrderScopeAMDGCN`, `AddAMDGPUFenceAddressSpaceMMRA`.
  - SPIR-V predicate helpers: `mapScopeToSPIRV`, `GetAMDGPUPredicate`.
- Code Object ABI handling is explicit: `EmitAMDGPUWorkGroupSize` selects COV_4 vs COV_5+ layout, or emits an ABI-version global lookup when compiling ABI-agnostic libraries.
- The file also attaches optimization/codegen metadata such as `MD_range`, `MD_invariant_load`, `MD_noundef`, `MD_mmra`, `amdgpu.no.fine.grained.memory`, and `amdgpu.ignore.denormal.mode`.

Dependencies:
- Heavily depends on Clang CodeGen (`CGBuiltin.h`, `CodeGenFunction`, `CodeGenModule`), target info/options, builtin ID tables, sync scope mapping, and LLVM intrinsic namespaces for AMDGPU, R600, and SPIR-V.
- Uses LLVM IR building APIs, atomic orderings, sync scopes, metadata builders, and address-space constants (`llvm::AMDGPUAS::*`).

Integration role:
- This is the backend-facing builtin lowering layer for AMDGPU targets in Clang: frontend builtin calls are translated here into the exact LLVM IR shape expected by AMDGPU backends and optimizers.
- It also bridges source-level ABI and platform differences, such as HSA packet vs implicit-kernarg layout, string-vs-enum memory scopes, SPIR-V-specific scope names, and builtin signatures that do not match intrinsic signatures directly.
- Large builtin families (image ops, WMMA/SWMMA, matrix ops, buffer ops, atomics) are normalized here before the LLVM AMDGPU backend sees them.

Risks:
- The dispatcher is very large and manually enumerated; missing a builtin case or mismatching overload typing can silently miscompile or fall back to `nullptr`.
- Several paths assume constant arguments (`cast<ConstantInt>`, string literals for scopes/address spaces). Invalid frontend acceptance would crash or emit errors late.
- ABI-version-sensitive workgroup-size code depends on fixed struct offsets; those are brittle if runtime packet layouts evolve.
- WMMA/SWMMA lowering is especially error-prone: argument reordering, dropped negation modifiers, optional clamp/default arguments, return-type-driven intrinsic overloading, and gfx-version-specific behavior are all encoded manually.
- Some comments note intentional compromises or pending work, e.g. fat pointers not plumbed through Clang, native atomic emission depending on metadata, and `FIXME-GFX10` handling for compare masks.

Study notes:
- The best way to understand this file is by grouping cases: wave ops, FP math, atomics/fences, memory/buffer ops, image ops, matrix ops, and ABI/runtime queries.
- `EmitAMDGPUWorkGroupSize` is a compact example of the style: target-option inspection, ABI fallback logic, IR loads with metadata, and target intrinsic queries.
- The atomic/fence helpers are a key integration point: they show how Clang translates C/C++ memory model inputs into LLVM ordering, sync scopes, and AMDGPU-specific metadata requirements.
- The image and WMMA sections are notable because builtin signatures often do not match intrinsic signatures; the file explicitly repacks vectors, extracts/extends struct returns, and computes overload type lists.
