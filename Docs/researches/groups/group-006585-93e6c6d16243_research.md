## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVSymbolicOperands.td`
Purpose: declarative SPIR-V operand database for TableGen. It defines the shared `SymbolicOperand` record shape, searchable tables (`SymbolicOperands`, `ExtensionEntries`, `CapabilityEntries`, `EnvironmentEntries`), and the multiclass pattern `SymbolicOperandWithRequirements` that emits the operand plus its extension/capability/environment requirements. The file then instantiates most core SPIR-V enums and bitmasks visible here: extensions, capabilities, source language, storage class, decorations, builtins, memory semantics/operands, cooperative matrix operands, spec-constant opcodes, and related categories.

Important symbols/configuration: `OperandCategory` is the top-level discriminator; the primary generated lookup is `lookupSymbolicOperandByCategoryAndValue`, with secondary indexes by category and by `(category,mnemonic)`. Requirement encoding is asymmetric by design: at most one required extension per symbolic operand (`assert !le(!size(reqExtensions), 1)`), but multiple capabilities/environments are allowed and are expected to be emitted as consecutive table rows. Version gates are present on the schema (`MinVersion`, `MaxVersion`) and populated selectively, especially for newer capabilities and decorations.

Dependencies/integration role: it includes `llvm/TableGen/SearchableTable.td`, so this file is a codegen source for C++ lookup helpers used by the backend’s text/binary emission and validation logic. The enum classes also inherit `Operand<i32>` where needed, exposing printable/serializable enums to generated code. The hard-coded extension/capability relationships here are the backend’s source of truth for availability checks.

Risks/study notes: this is a large hand-maintained table, so copy/paste drift is the main hazard. Visible examples worth checking are `reqCabaility` in `CapabilityEntry`, `UnsigendInt32` in `ImageChannelDataType`, and a more serious-looking inconsistency where `PackedVectorFormatsOperand` defines `def NAME : BuiltIn<NAME, value>;` instead of `PackedVectorFormats<...>`. When studying behavior elsewhere, treat this file as the canonical mapping for addressable symbolic IDs, mnemonics, and requirement metadata.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVTargetMachine.cpp`
Purpose: target bootstrap plus pass-pipeline definition for SPIR-V codegen. `LLVMInitializeSPIRVTarget()` registers the three SPIR-V targets and initializes a long list of legacy and GlobalISel-related passes; `SPIRVTargetMachine` then enables GlobalISel, disables FastISel, and installs SPIR-V-specific pass builder callbacks.

Important symbols/configuration: `SPIRVPassConfig` customizes the pipeline heavily. It disables register allocation entirely (`createTargetRegisterAllocator` returns `nullptr`), disables multiple post-regalloc passes because the backend keeps virtual registers and does not tolerate passes that assume physical regs or alter `OpPhi` structure, and uses a custom `SPIRVInstructionSelect` that explicitly drops the normal RegBankSelect requirement. `addIRPasses()` and `addISelPrepare()` are the critical ordering points: shader mode gets address-space inference, loop simplification, `reg2mem`, region-exit merging, structurization, then mem2reg; all paths then run SPIR-V legalization/preparation passes and optionally pointer-cast legalization for logical SPIR-V.

Dependencies/integration role: this file ties together nearly every SPIR-V backend pass (`Regularizer`, `EmitIntrinsics`, `PrepareFunctions`, `PrepareGlobals`, `LegalizeImplicitBinding`, `PushConstantAccess`, `CBufferAccess`, structurizer, pre/post-legalizer passes). It is the control plane that decides which LLVM generic passes are safe before SPIR-V lowering and which SPIR-V-specific transformations must happen around GlobalISel.

Risks/study notes: pass ordering is fragile here. The comments make several invariants explicit: Vulkan shaders must eliminate illegal addrspace casts before MIR lowering; shader CFG is deliberately transformed into a structurizable form; and the backend assumes vregs survive end-to-end. The deprecated `spv-emit-nonsemantic-debug-info` flag remains as compatibility surface, but the comment says real handling now lives elsewhere.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVTargetMachine.h`
Purpose: declaration of the SPIR-V `TargetMachine` subclass. It owns the `SPIRVSubtarget`, the object-file lowering object, and exposes the target-specific TTI and pass configuration hooks.

Important symbols/configuration: `usesPhysRegsForValues()` is hardcoded `false`, matching the pipeline’s no-register-allocation design. `getSubtargetImpl()` always returns the single stored `Subtarget`, both globally and per-function, and `registerPassBuilderCallbacks()` is the new-pass-manager integration point.

Dependencies/integration role: this header sits between LLVM’s generic `CodeGenTargetMachineImpl` and SPIR-V-specific lowering/TTI/subtarget code. Other backend code uses it to query subtarget features, build pass configs, and obtain the `TargetLoweringObjectFile`.

Risks/study notes: the design is intentionally simple, but it means per-function subtarget variation is not modeled here beyond reusing the same stored `SPIRVSubtarget`. When tracing target decisions, this class is mostly a hub rather than a policy-heavy component.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVTargetObjectFile.h`
Purpose: SPIR-V-specific object-file lowering policy. It forces constants and globals into a single section.

Important symbols/configuration: all three overrides (`getSectionForConstant`, `getExplicitSectionGlobal`, `SelectSectionForGlobal`) return `TextSection`. The comment explains the rationale: except for the 5-word SPIR-V header, the module is a linear instruction stream in a required order.

Dependencies/integration role: this adapts LLVM’s object-file abstraction to SPIR-V’s module layout model, where “data” is emitted as instructions rather than into ELF/COFF-style segmented sections.

Risks/study notes: section-kind distinctions are intentionally discarded. That is correct for SPIR-V’s serialized module model, but it means any feature expecting differentiated constant/data sections must be implemented at a different layer.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVTargetTransformInfo.cpp`
Purpose: implementation of the small SPIR-V-specific TTI hooks declared in the header.

Important symbols/configuration: `collectFlatAddressOperands()` only marks operand 0 of `llvm.spv.generic.cast.to.ptr.explicit` as a flat-address operand. `rewriteIntrinsicWithAddressSpace()` rewrites that intrinsic conservatively: if the replacement pointer’s address space differs from the intrinsic result type, it returns a null pointer of the destination address space instead of the new value. `isLegalMaskedGather()` and `isLegalMaskedScatter()` are gated solely on `SPV_INTEL_masked_gather_scatter`.

Dependencies/integration role: this code informs LLVM IR transforms how to treat SPIR-V intrinsics and whether certain vector memory idioms are legal for the active subtarget.

Risks/study notes: only one intrinsic is handled, so address-space-aware rewrites are intentionally narrow. The null-pointer fallback is safe but potentially lossy, so it is worth tracing callers when debugging unexpected flat-address rewrites.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVTargetTransformInfo.h`
Purpose: declaration of the SPIR-V TTI implementation layered on `BasicTTIImplBase`.

Important symbols/configuration: `getPopcntSupport()` declares popcount fast for power-of-two integer widths up to 64 bits and software-only otherwise; `getFlatAddressSpace()` returns `0` for shader mode and `4` otherwise, matching the comment about differing Clang SPIR address-space maps. It also disables vector element indexing via GEP, exposes masked gather/scatter legality hooks, and marks partial reduction cost as invalid to discourage that transform.

Dependencies/integration role: this is the target-facing contract LLVM optimizers query before IR and late codegen transforms. It depends on `SPIRVSubtarget` and target lowering state to answer legality questions.

Risks/study notes: the header documents several semantic mismatches between generic LLVM assumptions and SPIR-V reality, especially around address spaces and legal vector/pointer behavior. If an optimization looks surprising, these overrides are the first policy layer to inspect.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVTypeInst.cpp`
Purpose: implementation of the `SPIRVTypeInst` wrapper around MIR instructions representing SPIR-V type definitions.

Important symbols/configuration: `definesATypeRegister()` checks that operand 0 belongs to `SPIRV::TYPERegClass`; the constructor asserts this invariant for any non-null wrapped instruction. `isTypeIntN()` recognizes `OpTypeInt` and optionally checks bit width via operand 1, while `isAnyTypeFloat()` recognizes `OpTypeFloat`.

Dependencies/integration role: it relies on `MachineInstr`, `MachineRegisterInfo`, and SPIR-V opcode/regclass definitions. The wrapper is a small safety layer used by registry/utilities that track MIR-level SPIR-V types.

Risks/study notes: the validation is intentionally shallow: it only checks result regclass and opcode/operand position assumptions. Any malformed-but-type-classed instruction will still satisfy the wrapper.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVTypeInst.h`
Purpose: header for a lightweight, hashable handle to SPIR-V type-defining `MachineInstr`s.

Important symbols/configuration: it supports pointer-like access, boolean/null checks, equality by wrapped pointer, and helpers `isTypeIntN`, `isAnyTypeFloat`, `isTypeIntOrFloat`. `UncheckedConstructor` exists solely so `DenseMapInfo<SPIRVTypeInst>` can fabricate empty/tombstone keys without tripping the constructor assertion.

Dependencies/integration role: this type is designed to move through maps/sets and utility APIs without repeatedly revalidating the underlying MIR instruction. It is part of the type-tracking interface shared with `SPIRVGlobalRegistry` and helper code.

Risks/study notes: default/null construction is allowed, so callers must not dereference before checking truthiness. The comments explicitly note the DenseMap sentinel bypass; that invariant matters if this wrapper is extended.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVUtils.cpp`
Purpose: large utility implementation file covering metadata recovery, string/immediate encoding, decoration/instruction builders, address-space and memory mapping, builtin-name handling, CFG ordering, type/register helpers, and several lowering-specific helpers.

Important symbols/configuration: metadata recovery comes from `extractFunctionTypeFromMetadata`, `extractAsmConstraintsFromMetadata`, `getOriginalFunctionType`, and `getOriginalAsmConstraints`, keyed off named metadata like `spv.cloned_funcs` and `spv.mutated_callsites`. Emission helpers include `addStringImm`, `addNumImm`, `buildOpName`, `buildOpDecorate`, `buildOpMemberDecorate`, and `buildOpSpirvDecorations`; the latter explicitly ignores FP-related decoration metadata (`NoContraction`, `FPFastMathMode`). Lowering helpers include `addressSpaceToStorageClass`, `getMemSemantics*`, `getMemScope`, `setRegClassType`, `createVirtualRegister`, `createContinuedInstructions`, `getSpirvLoopControlOperandsFromLoopMetadata`, `reconstitutePeeledArrayType`, `getSpirvLinkageTypeFor`, and `getOrCreateBackendServiceFunction`.

Dependencies/integration role: this file touches nearly every backend layer: LLVM IR metadata and intrinsics, GlobalISel MIR builders, SPIR-V opcode/enum tables, subtarget feature checks, demangling, dominator/loop analysis, and SPIR-V global type/registry services. `PartialOrderingVisitor` and `sortBlocks()` are especially important for SPIR-V CFG/order requirements; other helpers encode the backend’s hard-coded mappings between LLVM constructs and SPIR-V storage classes, memory semantics, and builtins.

Risks/study notes: many helpers assume exact metadata or MIR shapes and call `report_fatal_error`/`assert` on mismatch, so malformed IR is expected to fail fast rather than degrade. Several tables are stringly-typed and hand-maintained: builtin name recognition, sync-scope names, address-space mappings, and linkage policy are all easy drift points. The reducible-graph assumption in `PartialOrderingVisitor` is explicit and central; if structurization/order logic fails, start there.

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVUtils.h`
Purpose: declarations and inline helpers for the SPIR-V backend utility layer.

Important symbols/configuration: this header exposes the public surface of `SPIRVUtils.cpp` and adds many inline type helpers. The pointer/type utilities are a major theme: `storageClassToAddressSpace`, `isGenericCastablePtr`, typed-pointer wrapper helpers (`getTypedPointerWrapper`, `isTypedPointerWrapper`, `applyWrappers`, `toTypedPointer`, `toTypedFunPointer`, `unifyPtrType`), and normalization helpers for `<1 x T>` vectors. It also declares `PartialOrderingVisitor`, `FPFastMathDefaultInfo`, `buildIntrWithMD`, MIR constant-folding helpers (`passCopy`, `getImm`, `foldImm`), and backend service/linkage utilities.

Dependencies/integration role: this header bridges LLVM IR, MIR, metadata, and SPIR-V enum/type abstractions, so it is included broadly across the target. The inline functions encode representation choices that other passes must share consistently, especially around typed-pointer wrappers and address-space/storage-class translation.

Risks/study notes: many helpers are policy, not mere convenience. The wrapper-based typed-pointer scheme and the “normalize illegal `<1 x T>` to scalar” behavior are backend-wide contracts; any pass that inspects types directly needs to respect them. Fatal-error defaults in inline mapping functions make unsupported storage classes or bit widths immediately visible.

## `sources/llvm-project/llvm/lib/Target/SPIRV/TargetInfo/CMakeLists.txt`
Purpose: build definition for the `LLVMSPIRVInfo` component library.

Important symbols/configuration: it compiles only `SPIRVTargetInfo.cpp`, links against `MC` and `Support`, and attaches the result to the `SPIRV` LLVM component.

Dependencies/integration role: this is the minimal target-info layer used to register SPIR-V triples with LLVM before the fuller backend is pulled in.

Risks/study notes: the file is intentionally small; any target-info dependency growth would show up here first.

## `sources/llvm-project/llvm/lib/Target/SPIRV/TargetInfo/SPIRVTargetInfo.cpp`
Purpose: concrete target registration for the three SPIR-V triples.

Important symbols/configuration: `getTheSPIRV32Target`, `getTheSPIRV64Target`, and `getTheSPIRVLogicalTarget` each return a singleton `Target`. `LLVMInitializeSPIRVTargetInfo()` registers them as `spirv32`, `spirv64`, and logical `spirv`, all under backend name `"SPIRV"`.

Dependencies/integration role: this is LLVM’s target-registry entry point for SPIR-V. The rest of the backend relies on these singletons for later target-machine registration.

Risks/study notes: behavior is straightforward; the main thing to remember is that logical SPIR-V is modeled as a distinct target/triple alongside 32/64-bit physical forms.

## `sources/llvm-project/llvm/lib/Target/SPIRV/TargetInfo/SPIRVTargetInfo.h`
Purpose: declarations for the SPIR-V target singleton accessors.

Important symbols/configuration: it exposes only `Target &getTheSPIRV32Target()`, `getTheSPIRV64Target()`, and `getTheSPIRVLogicalTarget()`.

Dependencies/integration role: this header is the narrow ABI between the target-info library and backend initialization/registration code.

Risks/study notes: no policy here; it is pure declaration glue.

## `sources/llvm-project/llvm/lib/Target/Sparc/AsmParser/CMakeLists.txt`
Purpose: build definition for the Sparc assembler parser component, unrelated to SPIR-V codegen but included in this manifest subset.

Important symbols/configuration: it builds `LLVMSparcAsmParser` from `SparcAsmParser.cpp`, links `MC`, `MCParser`, `SparcDesc`, `SparcInfo`, `Support`, and `TargetParser`, and adds it to the `Sparc` component.

Dependencies/integration role: this is standard LLVM per-target CMake wiring for the Sparc frontend/parser side.

Risks/study notes: no SPIR-V interaction is visible here; treat it as separate build-system context rather than shared backend logic.
