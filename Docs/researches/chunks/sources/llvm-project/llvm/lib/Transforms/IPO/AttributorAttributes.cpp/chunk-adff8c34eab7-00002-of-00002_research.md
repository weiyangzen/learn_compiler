## `sources/llvm-project/llvm/lib/Transforms/IPO/AttributorAttributes.cpp` chunk

**Purpose:** This chunk implements many LLVM Attributor abstract attributes used by interprocedural optimization: heap-to-stack conversion, pointer privatization, memory behavior/location inference, value/range simplification, call-edge discovery, indirect-call specialization, address-space refinement, invariant-load tagging, and allocation-size shrinking. It is a dense implementation layer for deriving facts, recording Attributor dependencies, and manifesting those facts back into IR.

**Important symbols and behavior:**
- `AAHeapToStackFunction::updateImpl` validates malloc-like allocations for stack promotion using allocation size/alignment, use tracking, matching free calls, liveness, loop placement, `MustBeExecutedContextExplorer`, `TargetLibraryInfo`, and `LoopInfo`.
- `AAPrivatizablePtr*` identifies pointer arguments/call-site arguments that can be replaced by scalar/function-argument values. It checks byval, alloca-backed values, ABI compatibility via `TargetTransformInfo`, callback/direct-call compatibility, then registers function signature rewrites.
- `AAMemoryBehavior*` derives `readnone`, `readonly`, and `writeonly`, using instruction memory effects, call-site argument behavior, and function/call-site propagation.
- `AAMemoryLocation*` derives memory location restrictions such as no local/global/argument/inaccessible/malloced/unknown memory access. It records concrete `AccessInfo` entries for later queries.
- `AADenormalFPMathFunction` propagates denormal FP environment from callers and manifests `denormal-fp-math` attributes.
- `AAValueConstantRange*` computes integer `ConstantRange` facts using SCEV, LazyValueInfo, constants, binary ops, casts, compares, PHIs/selects, and manifests `range` metadata/attributes when better than existing facts.
- `AAPotentialConstantValues*` tracks finite sets of possible integer constants, including careful handling of `undef`, integer casts, comparisons, selects, PHIs, loads, and binary operators.
- `AAPotentialValues*` tracks possible LLVM values and simplifications across scopes, including load-origin analysis, PHI/select recursion, returned-value propagation, and manifest-time value replacement.
- `AANoUndef*` and `AANoFPClass*` infer and manifest `noundef` / `nofpclass`-related facts, consulting simplification, known FP class analysis, and must-be-executed-context use following.
- `AACallEdges*` builds optimistic call-edge sets for call sites/functions, including callback uses, indirect-call AA integration, and inline asm handling.
- `AAInterFnReachabilityFunction` answers whether an instruction may reach a target function through call edges and intra-function reachability.
- `AAUnderlyingObjects*` tracks underlying pointer objects in intra/interprocedural scopes, looking through simplifications, PHIs, selects, allocas, globals, and nested underlying-object AAs.
- `AAGlobalValueInfoFloating` tracks transitive uses of a global value and filters acceptable comparisons, returns, direct calls, and IPO-amendable argument forwarding.
- `AAIndirectCallInfoCallSite` specializes or eliminates indirect calls using `!callees` metadata, closed-world module info, simplified callee values, `AAGlobalValueInfo`, `noundef` checks, promotion legality, fallback indirect calls, and metadata repair.
- `AAInvariantLoadPointer*` determines whether loads through a pointer can be tagged `!invariant.load`, relying on noalias, readonly/noeffect, underlying-object invariance, callable calling convention constraints, and intrinsic behavior.
- `AAAddressSpace*` infers non-flat address spaces for pointer values and rewrites memory instruction operands with original values or `addrspacecast`.
- `AANoAliasAddrSpace*` derives `!noalias.addrspace` metadata ranges for flat-address-space pointers that cannot alias specific non-flat address spaces.
- `AAAllocationInfo*` currently handles shrinking `alloca` size using `AAPointerInfo` offset-bin data, no-capture facts, and allocation-size replacement with `i8` alloca.
- The final macro block registers concrete `createForPosition` factories for each AA kind and declares static `ID` fields.

**Dependencies:** This code depends heavily on LLVM IR classes (`Instruction`, `CallBase`, `AllocaInst`, `PHINode`, `LoadInst`, `StoreInst`, `Function`, `Argument`), analyses (`LoopInfo`, `ScalarEvolution`, `LazyValueInfo`, `DominatorTree`, `AssumptionCache`, `TargetIRAnalysis`, `CycleAnalysis`), Attributor infrastructure (`IRPosition`, `AbstractAttribute`, dependency classes, manifest/change APIs), and utility abstractions such as `ConstantRange`, `MemoryEffects`, `DataLayout`, `ObjectSizeOffsetEvaluator`, `AbstractCallSite`, and `SmallSetVector`.

**Integration role:** The chunk is a central Attributor attribute implementation registry. Each AA computes a conservative lattice state, records dependencies on other AAs or analyses, and optionally manifests facts as IR attributes, metadata, call rewrites, value replacements, allocas, or control-flow changes. The factory macros connect IR position kinds to concrete implementation classes, so Attributor can instantiate the right attribute for functions, arguments, returns, call sites, and floating values.

**Risks and sharp edges:**
- Many paths intentionally fall back to pessimistic fixpoints when information is missing; precision depends strongly on other AAs being available and valid.
- Several TODOs mark incomplete support: malloc allocation-size shrinking, multi-bin pointer info, richer privatizable type mapping, atomics/side effects, more precise memory locations, and signature rewrites for address-space/allocation cases.
- Manifesting transformations mutate IR substantially: indirect-call specialization splits blocks, heap-to-stack replaces calls with allocas, privatization rewrites signatures, and allocation info replaces allocas. Incorrect preconditions can produce invalid IR or ABI mismatches.
- Value/range reasoning has explicit cycle and iteration limits; recursive or widening cases may conservatively give up.
- Address-space and noalias-address-space logic assumes a known flat address space and target support for volatile variants.
- Several comments mention conservative workarounds for CGSCC/module scope, internal-linkage handling, and call-site knowledge; these are important for avoiding unsound IPO changes.

**Study notes:**
- Read this chunk by attribute family, not linearly. Each family follows the pattern: state initialization, `updateImpl`, optional `manifest`, statistics, and concrete subclasses by `IRPosition`.
- The Attributor model is optimistic but must become conservative when required information is missing; watch for `indicatePessimisticFixpoint`, `indicateOptimisticFixpoint`, `recordDependence`, and `DepClassTy`.
- Manifest methods are where analysis becomes transformation. These are the highest-risk sections for correctness.
- The factory macro section is a useful map of which AAs are valid for which IR positions.
