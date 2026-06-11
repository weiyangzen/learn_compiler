## `sources/llvm-project/clang/lib/CIR/Dialect/IR/CIRDialect.cpp`
- Core implementation unit for the CIR dialect: dialect initialization, custom assembly aliases, constant materialization, and a large share of op-specific builders, parsers/printers, verifiers, canonicalization hooks, and folders.
- Important symbols:
  - `CIROpAsmDialectInterface` supplies readable aliases for key CIR types/attrs such as `RecordType`, `IntType`, `VoidType`, `BoolAttr`, `BitfieldInfoAttr`, `DynamicCastInfoAttr`, and `CmpThreeWayInfoAttr`.
  - `CIRDialect::initialize()` registers types, attributes, generated ops, and the asm interface; `materializeConstant()` lowers typed attributes to `cir::ConstantOp`.
  - Shared parser helpers such as `parseOptionalCIRKeyword`, `parseCIRKeyword`, `ensureRegionTerm`, `omitRegionTerm`, and call/global/region parse-print helpers centralize textual IR behavior.
  - Major semantic points are enforced in per-op methods: `verify()`/`verifySymbolUses()`/`fold()` across calls, casts, constants, globals, functions, control flow, vectors, complex numbers, EH, coroutine ops, and inline asm.
- Dependencies are heavy on MLIR core/interfaces (`OpAsm*`, region/control-flow/function interfaces, pattern matching) plus generated CIR op/type/enum code from `CIROps*.inc`; it also relies on `MissingFeatures` asserts to fence off unsupported paths.
- Integration role: this is the semantic center of CIR IR. Downstream passes depend on the invariants set here: type matching, symbol resolution, CFG/region successor modeling, folding legality, and textual round-tripping.
- Risks:
  - Very large monolithic file; parser, verifier, and fold logic for unrelated ops are co-located, raising regression risk.
  - Multiple ABI-sensitive assumptions are hardcoded or explicitly deferred (`address_space`, member pointers, coroutine structure, call conv notes, static locals, EH forms).
  - Many paths accept only narrow “currently supported” forms, often enforced with `assert(!MissingFeatures::...)`; future feature work likely lands here first.
- Study notes:
  - Read `FuncOp`, `GlobalOp`, `CallOp`/`TryCallOp`, `CastOp`, and `ConstantOp` first; they encode most cross-op invariants.
  - Region utilities (`ensureRegionTerm`, successor-region methods) are the key to CIR’s structured-control-flow conventions.
  - Folding coverage is broad but selective; useful places to inspect when debugging canonicalization are `CastOp`, `ScopeOp`, vector ops, complex ops, and bit-manipulation ops.

## `sources/llvm-project/clang/lib/CIR/Dialect/IR/CIRMemorySlot.cpp`
- Implements MemorySlot/promotion-related interfaces for CIR ops, enabling MLIR memory-to-SSA style rewrites over CIR allocas and memory users.
- Important symbols:
  - `forwardToUsers()` forwards blocking uses of op results, used by removable cast chains.
  - `AllocaOp` advertises promotable slots, synthesizes `undef` defaults, and erases itself on successful promotion completion.
  - `LoadOp`/`StoreOp` expose `loadsFrom`, `storesTo`, `canUsesBeRemoved`, and deletion behavior for slot promotion.
  - `CopyOp` models memory transfer as load/store-like behavior and can rewrite into a store of the reaching definition when removing blocking uses.
  - `CastOp` only participates when it is a `bitcast`, forwarding blocking uses through result users.
- Dependencies are the CIR dialect API plus MLIR `MemorySlot` interfaces and `DataLayout`.
- Integration role: this file is the bridge between CIR memory ops and generic MLIR promotion infrastructure; it determines which pointer-based CIR patterns can become SSA values safely.
- Risks:
  - Removal checks are intentionally strict; promotions may fail unless types and pointer identities line up exactly.
  - `CopyOp` removal depends on byte-size equality from `DataLayout`, so layout mismatches or non-trivial copies will block optimization.
  - Only `bitcast` is treated as transparent in cast cleanup.
- Study notes:
  - Promotion semantics here assume CIR `alloca/load/store/copy` are the dominant memory SSA surface.
  - Compare `canUsesBeRemoved()` vs `removeBlockingUses()` for each op; that is the actual legality/rewriting contract.

## `sources/llvm-project/clang/lib/CIR/Dialect/IR/CIRTypes.cpp`
- Defines CIR type parsing/printing, verification, and data-layout behavior, including record layout, integers/floats, vectors, complex numbers, function types, member-pointer-related types, and address spaces.
- Important symbols:
  - `CIRDialect::parseType`/`printType` delegate to generated type support first, then handle raw `RecordType`.
  - `RecordType` supports cyclic parse/print, named/incomplete/packed/padded/class|struct|union variants, completion after self-reference parsing, and layout queries such as `computeStructSize`, `computeStructAlignment`, and `getElementOffset`.
  - `IntType` parses `<s|u, width[, bitint]>`, validates width, and gives `_BitInt` a special alignment rule.
  - `FuncType` models single-return CIR functions, C-style “void means no result”, and variadic parameter parsing.
  - Address-space helpers (`parseAddressSpaceValue`, `printAddressSpaceValue`, `normalizeDefaultAddressSpace`, `toCIRAddressSpaceAttr`, `isMatchingAddressSpace`) map between Clang `LangAS` and CIR pointer attrs.
  - Many types implement `DataLayoutTypeInterface` methods directly.
- Dependencies include MLIR data-layout and ptr memory-space interfaces, CIR attrs/dialect/enums/details, Clang address-space utilities, and generated type/type-constraint files.
- Integration role: this file is the ABI-facing substrate of the CIR dialect. Any pass or lowering that needs size, alignment, offsets, pointer spaces, or textual types depends on these rules.
- Risks:
  - Pointer size/alignment are hardcoded to 64-bit/8-byte with explicit TODOs for address-space-sensitive layouts.
  - Several C++ ABI-sensitive types (`MethodType`, `DataMemberType`, `VPtrType`) use simplified or Itanium-only assumptions.
  - `VectorType::getABIAlignment()` derives alignment from total bit size via `NextPowerOf2`, which is a strong policy choice and worth validating against intended targets.
  - `RecordType` layout logic is local and not obviously cached; repeated queries may matter in heavy analyses.
- Study notes:
  - For ABI questions, start with `RecordType` layout helpers and `_BitInt` alignment in `IntType`.
  - For parser behavior, `RecordType::parse` is the most nuanced piece because of cyclic definitions and incomplete-type completion.
  - OpenACC/OpenMP extension files rely directly on `PointerType`, `RecordType`, `ArrayType`, `FuncType`, and scalar-type predicates defined/used here.

## `sources/llvm-project/clang/lib/CIR/Dialect/IR/CMakeLists.txt`
- Builds the `MLIRCIR` library from `CIRAttrs.cpp`, `CIRDialect.cpp`, `CIRMemorySlot.cpp`, `CIRTypes.cpp`, and `CIRDataLayout.cpp`.
- Important configuration:
  - Generated dependencies: `MLIRCIROpsIncGen`, `MLIRCIRTypeConstraintsIncGen`, `MLIRCIREnumsGen`, `MLIRCIROpInterfacesIncGen`, `MLIRCIRLoopOpInterfaceIncGen`.
  - Public link surface includes MLIR IR/data-layout/function/loop interfaces plus `MLIRCIRInterfaces` and `clangAST`.
- Integration role: this is the main library definition for CIR IR semantics and its generated artifacts.
- Risks:
  - Build correctness depends on generated `.inc` products being available and in sync with handwritten code.
  - `MLIRCIRInterfaces` appears in `LINK_LIBS PUBLIC` twice; harmless in many build systems, but worth noting as duplication.
- Study notes:
  - This CMake file is the concise map of what constitutes the CIR IR layer versus support libraries in sibling directories.

## `sources/llvm-project/clang/lib/CIR/Dialect/OpenACC/CIROpenACCTypeInterfaces.cpp`
- Implements CIR-side external type-interface support for OpenACC pointer-like analysis.
- Important symbols:
  - `getBaseType(mlir::Value varPtr)` peels through defining ops (`AllocaOp`, `CastOp`, `PtrStrideOp`, `GetMemberOp`) to recover the underlying pointee/base type.
  - `OpenACCPointerLikeModel<cir::PointerType>::getPointeeTypeCategory(...)` classifies the pointee as `scalar`, `array`, `composite`, `nonscalar`, or `uncategorized`.
- Dependencies are on CIR ops/types plus MLIR OpenACC interfaces such as `PointerLikeType`, `MappableType`, and `VariableTypeCategory`.
- Integration role: this is how CIR pointer values participate in OpenACC data-mapping/type-category decisions without modifying the CIR core dialect.
- Risks:
  - `getBaseType` only understands a small set of def-use shapes; unfamiliar pointer-producing ops fall back to the current pointer pointee type.
  - Classification is heuristic and type-shape-based; function/vector types are grouped as `nonscalar`, and anything not recognized remains `uncategorized`.
- Study notes:
  - If OpenACC mapping behavior looks surprising, inspect the def-use chain against `getBaseType` first.
  - The logic intentionally prefers original allocation/member types over intermediate cast/stride wrappers.

## `sources/llvm-project/clang/lib/CIR/Dialect/OpenACC/CMakeLists.txt`
- Builds `CIROpenACCSupport` from `CIROpenACCTypeInterfaces.cpp` and `RegisterOpenACCExtensions.cpp`.
- Important configuration:
  - Depends on `MLIRCIRTypeConstraintsIncGen`.
  - Links against `MLIRIR`, `MLIRCIR`, and `MLIROpenACCDialect`.
- Integration role: packages CIR’s OpenACC extension layer separately from core CIR IR.
- Risks:
  - Small library with tight dependency on both CIR core and MLIR OpenACC dialect registration order.
- Study notes:
  - This file shows OpenACC support is implemented as an extension library, not embedded into `MLIRCIR`.

## `sources/llvm-project/clang/lib/CIR/Dialect/OpenACC/RegisterOpenACCExtensions.cpp`
- Registers OpenACC extensions onto the CIR dialect via MLIR’s dialect registry extension mechanism.
- Important symbols:
  - `registerOpenACCExtensions(mlir::DialectRegistry &registry)`.
  - Inside the extension callback, `cir::PointerType::attachInterface<OpenACCPointerLikeModel<cir::PointerType>>(*ctx)`.
- Dependencies are `CIRDialect`, `CIRTypes`, and the OpenACC type-interface model declared in `CIROpenACCTypeInterfaces.h`.
- Integration role: wiring layer that makes the external pointer-like model active when CIR dialect is loaded.
- Risks:
  - Extension registration attaches behavior by side effect; missing registration means the type model simply does not exist at runtime.
- Study notes:
  - The actual semantics live in `CIROpenACCTypeInterfaces.cpp`; this file is only the activation point.

## `sources/llvm-project/clang/lib/CIR/Dialect/OpenMP/CMakeLists.txt`
- Builds `CIROpenMPSupport` from `RegisterOpenMPExtensions.cpp`.
- Important configuration:
  - Depends on `MLIRCIROpsIncGen`.
  - Links `MLIRIR`, `MLIRCIR`, and `MLIROpenMPDialect`.
- Integration role: packages CIR’s OpenMP extension wiring as a separate support library.
- Risks:
  - Extension-only library; functionality is absent unless linked and registered.
- Study notes:
  - Unlike OpenACC support, this slice only shows registration, not a separate implementation file for additional models.

## `sources/llvm-project/clang/lib/CIR/Dialect/OpenMP/RegisterOpenMPExtensions.cpp`
- Registers external OpenMP interfaces for CIR function and pointer types.
- Important symbols:
  - `OpenMPPointerLikeModel` exposes `cir::PointerType`’s pointee through `mlir::omp::PointerLikeType::ExternalModel`.
  - `registerOpenMPExtensions(...)` attaches `DeclareTargetDefaultModel<cir::FuncOp>` and the pointer-like model.
- Dependencies are MLIR OpenMP dialect/interfaces plus CIR dialect/types.
- Integration role: enables OpenMP dialect utilities to treat CIR functions and pointers as OpenMP-compatible entities, notably for declare-target style handling and pointer element inspection.
- Risks:
  - The pointer model is minimal: it only returns the pointee type. Any richer OpenMP semantics would need more interface surface.
- Study notes:
  - This file is useful when tracing cross-dialect behavior rather than CIR semantics themselves.

## `sources/llvm-project/clang/lib/CIR/Dialect/Transforms/CIRCanonicalize.cpp`
- Defines a dedicated CIR canonicalization pass that applies CIR op canonicalization/folding patterns without using the generic MLIR canonicalizer directly.
- Important symbols:
  - `CIRCanonicalizePass::runOnOperation()` builds a `RewritePatternSet`, collects canonicalization patterns from all registered CIR ops, then greedily rewrites a selected op list.
  - The explicit op filter includes control flow, arithmetic, casts, scopes, vectors, complex ops, bit ops, constants, and `CleanupScopeOp`.
- Dependencies are MLIR rewrite infrastructure, `PassDetail.h`, CIR dialect/passes, and `MissingFeatures`.
- Integration role: local cleanup pass for CIR IR, positioned as less aggressive/more controllable than the generic `CanonicalizerPass`.
- Risks:
  - The pass depends on a hardcoded whitelist of ops to visit; new foldable ops need explicit inclusion here to benefit.
  - Comments note a deliberate tradeoff against overly aggressive canonicalization for static-analysis/diagnostic use cases.
- Study notes:
  - This pass mostly activates fold/canonicalization code defined in `CIRDialect.cpp` and generated op classes rather than adding much logic of its own.

## `sources/llvm-project/clang/lib/CIR/Dialect/Transforms/CIRSimplify.cpp`
- Implements a CIR simplification pass with a few high-value structural rewrite patterns not covered by plain op folding.
- Important symbols/patterns:
  - `SimplifyTernary` rewrites simple `cir.ternary` regions into `cir.select` when both branches directly yield a value/constant.
  - `SimplifySelect` collapses boolean selects into the condition or `cir.not`.
  - `SimplifySwitch` merges cascading `cir.case equal` chains into a single `anyof` case.
  - `SimplifyVecSplat` replaces splats of scalar constants with a constant vector.
  - `CIRSimplifyPass::runOnOperation()` collects only `TernaryOp`, `SelectOp`, `SwitchOp`, and `VecSplatOp`.
- Dependencies are MLIR rewrite/pass APIs and CIR dialect/passes.
- Integration role: higher-level normalization pass for CIR constructs before later lowering or analysis.
- Risks:
  - `SimplifyTernary` is intentionally narrow; non-trivial branch bodies are ignored.
  - `SimplifySwitch` assumes a specific “cascading empty case” shape and explicitly avoids range-case folding.
  - Some rewrites inline region blocks and erase yielded ops; correctness depends on the branch-shape predicates staying tight.
- Study notes:
  - This is the main handwritten transform file for structured CIR rewrites; it complements `CIRCanonicalize` rather than replacing it.

## `sources/llvm-project/clang/lib/CIR/Dialect/Transforms/CIRTransformUtils.cpp`
- Provides shared transform helpers used by other CIR passes.
- Important symbols:
  - `collectUnreachable(...)` walks nested regions, computes CFG reachability per region with `llvm::depth_first_ext`, and collects ops in unreachable blocks.
  - `replaceCallWithTryCall(...)` converts a throwing `cir.call` into `cir.try_call`, splitting the block, wiring normal/unwind successors, copying safe attributes, replacing result uses, and erasing the original op.
- Dependencies are CIR transform utils/types, MLIR rewriter APIs, and LLVM DFS utilities.
- Integration role: reusable utilities for CFG/EH transformations, especially exception-aware lowering and cleanup passes.
- Risks:
  - `replaceCallWithTryCall` assumes `callOp.getNothrow()` is false and only handles single-result call shapes visible here.
  - Attribute-copying uses an exclusion list; newly added call attributes may need review to avoid accidental omission or invalid carry-over.
- Study notes:
  - This is a good entry point for understanding how CIR models exceptional control flow at the CFG level.

## `sources/llvm-project/clang/lib/CIR/Dialect/Transforms/CMakeLists.txt`
- Builds `MLIRCIRTransforms`, the main CIR transform/pass library, and includes a `TargetLowering` subdirectory.
- Important configuration:
  - Sources include canonicalization, simplification, EH/C++ ABI lowering, CFG flattening, alloca hoisting, lowering prep, goto solving, idiom recognition, and target lowering.
  - Depends on `MLIRCIRPassIncGen`.
  - Public links span Clang AST/basic libraries, MLIR analysis/pass/transform utilities, CIR core/interfaces/target-lowering, and OpenACC/OpenMP dialects.
- Integration role: top-level build definition for CIR’s optimization and lowering pipeline.
- Risks:
  - Broad dependency surface suggests passes here may rely on both frontend semantic info and multiple MLIR dialects; build/link churn is likely when interfaces move.
- Study notes:
  - Use this file as the map of transform-stage components and cross-dialect dependencies for the CIR pipeline.
