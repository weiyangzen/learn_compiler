## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVBuiltins.td`
- Purpose: declarative TableGen source for SPIR-V builtin lowering. It classifies demangled builtin names, maps them either to native SPIR-V opcodes, external instruction-set numbers, query metadata, or builtin type records, and generates lookup tables/search indices.
- Important symbols/configuration:
  - `InstructionSet`, `BuiltinGroup`, `DemangledBuiltin`, `DemangledBuiltins`, `lookupBuiltin` are the top-level taxonomy and primary name/set lookup.
  - `ExtendedBuiltin` / `NativeBuiltin` split lowering into `OpExtInst` vs direct SPIR-V instruction emission.
  - Multi-classes such as `DemangledExtendedBuiltin`, `DemangledNativeBuiltin`, `DemangledGroupBuiltin`, `DemangledConvertBuiltin`, `DemangledVectorLoadStoreBuiltin` generate large builtin families from naming patterns.
  - Derived properties are string-driven: `GroupBuiltin.GroupOperation`, `ConvertBuiltin.{IsSaturated,IsRounded,IsBfloat16,IsTF32,RoundingMode}`, `VectorLoadStoreBuiltin.ElementCount`, `IntegerDotProductBuiltin.IsSwapReq`.
  - Also defines builtin type/name bridges: `BuiltinType`, `OpenCLType`, plus OpenCL enums like `CLMemoryScope`, sampler flags, memory fences.
- Dependencies: relies on upstream TableGen support types not shown here (`GenericEnum`, `GenericTable`, `SearchIndex`, `Op`, `BuiltIn`, `FPRoundingMode`). C++ lowering code can then consume generated tables via names like `lookupNativeBuiltin`, `lookupExtendedBuiltin`, etc.
- Integration role: this is effectively the SPIR-V backend’s builtin ABI database. `SPIRVCallLowering` and other lowering/emission code can demangle a call, consult generated tables, and choose the correct lowering path.
- Risks:
  - Many semantics are inferred from substrings in builtin names; renames or spelling inconsistencies silently change behavior.
  - `minNumArgs/maxNumArgs` are part of lowering contracts; mismatches against frontend IR shapes will surface late.
  - Massive generated families make duplicate/overlapping names easy to introduce.
- Study notes: read it in layers: instruction sets/groups, demangled builtin registry, extinst/native/group/query/convert/vector-load-store/type sections. The multiclasses are the real compression mechanism.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVCBufferAccess.cpp`
- Purpose: module pass that rewrites HLSL constant-buffer member globals into SPIR-V resource-member pointers using `llvm.spv.resource.getpointer`.
- Important symbols/configuration:
  - `findHandleDef(GlobalVariable *)` scans handle global users for the store that defines the resource handle.
  - `replaceCBufferAccesses(Module &)` performs the whole transform:
    - reads `!hlsl.cbs` via `hlsl::CBufferMetadata::get`,
    - converts constant users to instructions with `convertUsersOfConstantsToInstructions`,
    - derives cbuffer layout from the handle’s `TargetExtType` parameter,
    - computes member index via `StructLayout::getElementContainingOffset`,
    - inserts `Intrinsic::spv_resource_getpointer`,
    - replaces member-global uses, then erases member globals, handle stores, handle globals, and metadata.
- Dependencies: `SPIRV.h`, HLSL cbuffer metadata support, SPIR-V intrinsics, `IRBuilder`, `ReplaceConstant`. The padding-type predicate keys on `TargetExtType` name `"spirv.Padding"`.
- Integration role: canonicalizes cbuffer access before later SPIR-V lowering passes so downstream GEP folding can emit a single `OpAccessChain`.
- Risks:
  - `findHandleDef` only recognizes handle defs stored into the handle global; alternative producer shapes are fatal.
  - Member mapping uses byte offset to pick a containing struct element, so correctness depends on frontend metadata matching LLVM layout exactly.
  - The pass deletes original globals/metadata eagerly after replacement.
- Study notes: the pass is narrow and metadata-driven; understanding `hlsl::CBufferMetadata` shape is the next step if behavior looks odd.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVCBufferAccess.h`
- Purpose: declares the new-pass-manager wrapper for the cbuffer access rewrite.
- Important symbols/configuration:
  - `class SPIRVCBufferAccess : public OptionalPassInfoMixin<...>`
  - `PreservedAnalyses run(Module &M, ModuleAnalysisManager &AM);`
- Dependencies: only `llvm/IR/PassManager.h`.
- Integration role: lightweight pass entry point paired with the implementation and separate legacy-pass registration in the `.cpp`.
- Risks: none in the header; behavior is entirely in the implementation.
- Study notes: this file only establishes the pass API surface.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVCallLowering.cpp`
- Purpose: GlobalISel call/return/formal-argument lowering for the SPIR-V backend, including builtin substitution, entry-point emission, function typing, and indirect-call support.
- Important symbols/configuration:
  - `lowerReturn` emits `OpReturn`/`OpReturnValue`, except for internal service functions marked by `SPIRV_BACKEND_SERVICE_FUN_NAME`.
  - `getFunctionControl` maps LLVM attributes and memory effects to SPIR-V `FunctionControl` bits, including `OptNoneEXT` when supported.
  - `fixFunctionTypeIfPtrArgs` rebuilds function types when opaque pointers would otherwise collapse distinct SPIR-V function signatures.
  - `getArgSPIRVType` is the main argument-type recovery path. It handles typed pointers, pointee attrs, `spv_assign_type`, `spv_assign_ptr_type`, and fallback typed-pointer reconstruction.
  - `getExecutionModel` maps kernel/HLSL shader entry points to SPIR-V execution models.
  - `lowerFormalArguments` emits `OpFunction`, `OpFunctionParameter`, names, decorations, entry-point/linkage metadata, and function-pointer decorations.
  - `lowerCall` handles builtin replacement via `SPIRV::lowerBuiltin`, forward-decl emission for external functions, `OpFunctionCall`, `OpFunctionPointerCallINTEL`, return-type assignment, and alias/noalias decorations.
  - `produceIndirectPtrType` constructs function-pointer types in `CodeSectionINTEL` or fallback `Function` storage class.
- Dependencies: `SPIRVGlobalRegistry`, SPIR-V target/subtarget utilities, metadata helpers, SPIR-V intrinsics, LLVM `CallLowering`, function metadata, and the generated builtin database (`SPIRVBuiltins.h`).
- Integration role: central bridge from LLVM IR call semantics into machine-level SPIR-V instructions and type records. It also front-loads enough declaration/type info for later emission/hoisting.
- Risks:
  - Pointer typing is recovered from multiple side channels; missing attrs/intrinsics leaves fallback behavior that may be less precise.
  - Several paths assume single-register args/returns.
  - Entry-point lowering hard-fails on missing or unsupported `hlsl.shader` values.
  - Indirect calls require `SPV_INTEL_function_pointers`; otherwise compilation aborts.
- Study notes: read in three passes: return lowering, formal-argument/function-definition emission, then call lowering. The `SPIRVGlobalRegistry` interactions are the backbone.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVCallLowering.h`
- Purpose: declares the SPIR-V `CallLowering` implementation and its indirect-call helper payload.
- Important symbols/configuration:
  - `SPIRVCallLowering : public CallLowering`
  - `SPIRVGlobalRegistry *GR` stores the backend type/global registry dependency.
  - `SPIRVIndirectCall` records delayed typing inputs for indirect function pointers.
  - Overrides: `lowerReturn`, `lowerFormalArguments`, `lowerCall`.
- Dependencies: `SPIRVGlobalRegistry.h` and LLVM GlobalISel `CallLowering`.
- Integration role: public interface used by the target’s GlobalISel pipeline.
- Risks: header reflects the implementation’s dependence on mutable global-registry state.
- Study notes: useful as a map of the main lowering responsibilities before diving into the `.cpp`.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVCombine.td`
- Purpose: defines GlobalISel combine rules for SPIR-V-specific pre-legalizer canonicalizations.
- Important symbols/configuration:
  - `vector_length_sub_to_distance_lowering`: `spv_length(X - Y)` -> `spv_distance(X, Y)`.
  - `vector_select_to_faceforward_lowering`: `select(fcmp(dot(...),0), N, -N)` -> `spv_faceforward(...)`.
  - `matrix_transpose_lowering`: lowers `matrix_transpose` intrinsic.
  - `matrix_multiply_lowering`: lowers `matrix_multiply` intrinsic.
  - `SPIRVPreLegalizerCombiner` aggregates the rules and exposes `tryCombineAllImpl`.
- Dependencies: `llvm/Target/GlobalISel/Combine.td` and helper methods implemented in `SPIRVCombinerHelper`.
- Integration role: declarative hook that connects the combiner driver to SPIR-V-specific matcher/apply routines.
- Risks: rule coverage is only as strong as helper-side pattern matching; all combines are pre-legalizer only here.
- Study notes: this file is the dispatch layer; the semantics live in `SPIRVCombinerHelper.cpp`.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVCombinerHelper.cpp`
- Purpose: implements SPIR-V-specific GlobalISel combines for vector math and matrix intrinsics.
- Important symbols/configuration:
  - `matchLengthToDistance` / `applySPIRVDistance`: replace `spv_length(g_fsub ...)` with `spv_distance`.
  - `matchSelectToFaceForward` / `applySPIRVFaceForward`: recognize `select` patterns equivalent to `faceforward`; gated to shader targets via `STI.isShader()`.
  - `matchMatrixTranspose` / `applyMatrixTranspose`: convert `matrix_transpose` intrinsic to copy or `G_SHUFFLE_VECTOR`.
  - `matchMatrixMultiply` / `applyMatrixMultiply`: lower `matrix_multiply` by extracting rows/columns, computing dot products, then rebuilding the result.
  - Helpers `extractColumns`, `extractRows`, `computeDotProduct(s)`, `getDotProductVectorType` manage matrix decomposition and SPIR-V type assignment.
- Dependencies: `SPIRVGlobalRegistry`, `SPIRVUtils`, GlobalISel pattern matching (`MIPatternMatch`), SPIR-V intrinsics, machine builder/type utilities.
- Integration role: performs target-aware IR normalization so later legalization/emission can use SPIR-V-friendly intrinsics and simpler instruction shapes.
- Risks:
  - Pattern matching is shape-sensitive; semantically equivalent but differently formed IR will miss combines.
  - `applySPIRVFaceForward` aggressively erases dependent instructions after replacement; correctness depends on the matched-use assumptions holding.
  - `computeDotProduct` chooses `spv_udot` for non-float vector cases; signedness handling is not visible here.
  - `getDotProductVectorType` depends on a `spv_assign_type` side-effect intrinsic to recover scalar result type.
- Study notes: matrix code is easiest to follow by tracking storage order assumptions in the shuffle masks; faceforward is the most brittle matcher.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVCombinerHelper.h`
- Purpose: declares the SPIR-V combiner helper and its SPIR-V-specific match/apply routines.
- Important symbols/configuration:
  - Public methods cover the four combine families: distance, faceforward, transpose, matrix multiply.
  - Private helpers expose the matrix-lowering decomposition pipeline.
  - Stores `const SPIRVSubtarget &STI` for environment-sensitive matches.
- Dependencies: `SPIRVSubtarget.h` and LLVM `CombinerHelper`.
- Integration role: shared helper API consumed by generated combiner code from `SPIRVCombine.td`.
- Risks: none in the header beyond exposing a fairly stateful helper contract.
- Study notes: use this as the index for the implementation file.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVCommandLine.cpp`
- Purpose: implements command-line parsing and validation for SPIR-V extension enable/disable controls.
- Important symbols/configuration:
  - `SPIRVExtensionMap` is the authoritative string-to-enum table for supported CLI-visible extensions.
  - `SPIRVExtensionsParser::DisabledExtensions` is a static cross-parse accumulator of explicitly disabled extensions.
  - `parse(...)` accepts comma-separated tokens, supports `+ext`, `-ext`, `all`, and a special `KHR` shorthand for all `SPV_KHR_*` extensions.
  - `checkExtensions(...)` validates plain string lists into `ExtensionSet`.
  - `getValidExtensions(const Triple &)` filters the extension map by target environment using `getSymbolicOperandAllowedEnvironments(...)` and the disabled set.
- Dependencies: SPIR-V base info (`ExtensionSet`, symbolic operand metadata), LLVM ADTs, `Triple`, command-line parsing.
- Integration role: frontend/backend configuration layer that determines which optional SPIR-V extensions the backend may emit for the chosen environment.
- Risks:
  - `DisabledExtensions` is static global state, so parse ordering matters.
  - The map contains a duplicated `"SPV_INTEL_int4"` entry in the visible source.
  - `all`/`KHR` expansion works by table iteration, so the map is the single source of truth.
- Study notes: separate “allowed by CLI” from “valid for target environment”; both affect the final enabled set.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVCommandLine.h`
- Purpose: declares the custom command-line parser for SPIR-V extension sets.
- Important symbols/configuration:
  - `struct SPIRVExtensionsParser : public cl::parser<ExtensionSet>`
  - API: `parse`, `checkExtensions`, `getValidExtensions`.
  - Private static `DisabledExtensions` stores globally disabled extensions.
- Dependencies: `SPIRVBaseInfo.h`, LLVM command-line support, `Triple`.
- Integration role: header surface for CLI integration elsewhere in the backend/toolchain.
- Risks: static disabled-extension state is process-global, not parser-instance-local.
- Study notes: the header cleanly separates parsing, validation, and environment filtering responsibilities.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVCtorDtorLowering.cpp`
- Purpose: module pass that lowers `llvm.global_ctors` / `llvm.global_dtors` into SPIR-V-friendly globals plus optional synthetic init/fini kernels for OpenMP device code.
- Important symbols/configuration:
  - CLI opts:
    - `spirv-lower-global-ctor-dtor-id` overrides the unique suffix used in generated globals.
    - `spirv-emit-init-fini-kernel` toggles kernel emission.
  - `getHash` generates a per-module ID from `Module::getSourceFileName()`.
  - `addKernelAttrs` marks generated functions as `SPIR_KERNEL` with `uniform-work-group-size=true`.
  - `createInitOrFiniKernelFunction` creates weak ODR kernels `spirv$device$init` / `spirv$device$fini`.
  - `createInitOrFiniCalls` synthesizes the loop that walks `__init_array_*` forward or `__fini_array_*` backward and calls each callback.
  - `createInitOrFiniGlobals` explodes ctor/dtor arrays into named globals in address space `1` with section names `.init_array.<priority>` / `.fini_array.<priority>`.
  - `lowerCtorsAndDtors` only runs for `omp::isOpenMPDevice(M)`.
- Dependencies: SPIR-V base info/constants, LLVM IR construction, OpenMP device detection, MD5, module-utils support, pass infrastructure.
- Integration role: adapts traditional ELF-style ctor/dtor arrays to the SPIR-V/offload runtime model, especially because `spirv-link` does not synthesize section boundary symbols.
- Risks:
  - Pass is OpenMP-device-only; other SPIR-V uses do not get this lowering.
  - Runtime cooperation is assumed for `__init_array_start/end` and `__fini_array_start/end`.
  - Global identity is only semi-unique unless overridden.
- Study notes: the big conceptual point is that SPIR-V cannot directly model section-based ctor/dtor machinery, so this pass converts it into explicit globals plus callable kernels.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVCtorDtorLowering.h`
- Purpose: declares the new-pass-manager wrapper for ctor/dtor lowering.
- Important symbols/configuration:
  - `SPIRVCtorDtorLoweringPass : public OptionalPassInfoMixin<...>`
  - `PreservedAnalyses run(Module &M, ModuleAnalysisManager &AM);`
- Dependencies: `llvm/IR/PassManager.h`.
- Integration role: public pass declaration paired with legacy-pass registration in the implementation.
- Risks: none visible in the header.
- Study notes: minimal API file; all substantive behavior is in the `.cpp`.
