## `sources/llvm-project/llvm/include/llvm/SandboxIR/Instruction.h`
Purpose: central SandboxIR instruction wrapper hierarchy over `llvm::Instruction`, with creation helpers, insertion/move/erase APIs, opcode abstraction, and many thin delegates to LLVM IR semantics.

Important symbols/configuration: `InsertPosition` abstracts insertion sites via `BasicBlock` or `BBIterator`; `Instruction::Opcode` is generated from `ValuesDefFilesList.def`; `Instruction` stores its own `Opc` to support SandboxIR-only opcodes; `SingleLLVMInstructionImpl` is the common base for wrappers that map 1:1 to one LLVM instruction. Large portions of the file define concrete wrappers such as `LoadInst`, `StoreInst`, `CallBase`, `PHINode`, `SwitchInst`, `CmpInst`, vector shuffle helpers, EH pads, atomics, casts, and allocas.

Dependencies: heavily coupled to LLVM IR headers (`IRBuilder`, `Instructions`, `Module`, `PatternMatch`) and SandboxIR core types (`BasicBlock`, `Constant`, `User`, `Type`, `Context`). Many methods are declared `LLVM_ABI`, so behavior lives in corresponding `.cpp` files.

Integration role: this is the main façade clients use to inspect and mutate SandboxIR while preserving access to LLVM semantics. It also exposes the hooks Tracker/Region-style infrastructure likely depends on: `removeFromParent`, `eraseFromParent`, `insertInto`, `moveBefore`, flag setters, successor edits, and factory-style `create(...)` entry points.

Risks: many wrappers are thin pass-throughs to the underlying LLVM instruction, but comments explicitly warn this may become incorrect for SandboxIR-specific opcodes. Some APIs are intentionally missing or non-revertible (`LandingPadInst::addClause`, `CatchPadInst::setCatchSwitch`, parts of GEP and metadata APIs). `comesBefore` is noted as potentially linear-time. The file also relies on many friend declarations and subclass IDs, so correctness depends on tight coordination with `Context` and generated `.def` data.

Study notes: focus on the layering pattern: `Value -> User -> Instruction -> concrete wrapper`; distinguish methods that merely delegate from methods that likely require tracker-aware implementations; pay special attention to `CallBase`, `PHINode`, `SwitchInst`, and `ShuffleVectorInst`, because they expose richer iterator/adaptor APIs than most wrappers.

## `sources/llvm-project/llvm/include/llvm/SandboxIR/IntrinsicInst.h`
Purpose: adds a SandboxIR wrapper for LLVM intrinsics on top of `CallInst`.

Important symbols/configuration: `IntrinsicInst` inherits `CallInst`, narrows `Val` to `llvm::IntrinsicInst`, and exposes intrinsic-specific queries: `getIntrinsicID`, `isAssociative`, `isCommutative`, `isAssumeLikeIntrinsic`, plus static `mayLowerToFunctionCall`.

Dependencies: depends directly on `llvm/IR/IntrinsicInst.h` and indirectly on all `Instruction.h` call infrastructure.

Integration role: gives SandboxIR clients a type-safe way to detect and query intrinsic calls without special-casing plain `CallInst`.

Risks: no factory or mutator APIs are present here; behavior is inspection-only. `classof` checks the raw LLVM value type, so this wrapper relies on `Context` constructing the correct SandboxIR object elsewhere.

Study notes: this is a minimal specialization; most call semantics stay in `CallBase`/`CallInst`.

## `sources/llvm-project/llvm/include/llvm/SandboxIR/Module.h`
Purpose: thin SandboxIR module wrapper, primarily for global object lookup.

Important symbols/configuration: stores `llvm::Module &LLVMM` and `Context &Ctx`; exposes `getFunction`, `getDataLayout`, `getSourceFileName`, `getGlobalVariable`, `getNamedGlobal`, `getNamedAlias`, and `getNamedIFunc`.

Dependencies: uses LLVM `Module`, `DataLayout`, and SandboxIR wrappers for `Function`, `GlobalVariable`, `GlobalAlias`, `GlobalIFunc`, `Type`, and `Constant`.

Integration role: serves as the entry point for symbol-table style access in SandboxIR, not as a full module-editing API. Comments explicitly say global iteration and mutation APIs are still missing.

Risks: intentionally incomplete surface area; clients needing richer module edits must drop to LLVM IR or other SandboxIR facilities. Lookup semantics around internal linkage are explicit in `getGlobalVariable(Name, AllowInternal)` and matter for analyses/passes.

Study notes: treat this as a lookup/view object rather than a general ownership root.

## `sources/llvm-project/llvm/include/llvm/SandboxIR/Operator.h`
Purpose: utility wrappers for LLVM operator traits that apply to instructions and constant expressions.

Important symbols/configuration: `Operator` is non-instantiable and only provides `classof` plus `hasPoisonGeneratingFlags`; `OverflowingBinaryOperator` exposes `nuw/nsw` queries; `FPMathOperator` exposes fast-math and FP accuracy queries.

Dependencies: depends on LLVM `Operator.h`, plus SandboxIR `Instruction`, `User`, `ConstantExpr`, `Type`.

Integration role: lets generic code query operator-level properties independent of whether the underlying value is an instruction or constant expression, mirroring LLVM’s operator utility classes.

Risks: inspection-only API. Because `classof` delegates to LLVM on `From->Val`, correctness assumes the wrapped LLVM value is still alive and accurately typed.

Study notes: useful when writing analyses that should work on both instructions and constexprs without branching on concrete SandboxIR subclasses.

## `sources/llvm-project/llvm/include/llvm/SandboxIR/Pass.h`
Purpose: defines the SandboxIR pass abstraction and a small analysis bundle.

Important symbols/configuration: `Analyses` is an optional aggregate of `AAResults`, `ScalarEvolution`, and `TargetTransformInfo`; `Pass` owns a whitespace-free CLI-style `Name`; `FunctionPass` and `RegionPass` define `runOnFunction` / `runOnRegion`.

Dependencies: forward-declared LLVM analysis classes and SandboxIR `Function`/`Region`; debug printing uses `raw_ostream`.

Integration role: base protocol for all SandboxIR pass execution and for pass-manager composition.

Risks: `Analyses::emptyForTesting()` leaves internal pointers null, so production code must not dereference analyses unless test scaffolding guarantees safe handling. Pass names are validated only with `assert`, so invalid names are debug-only failures.

Study notes: this API is intentionally smaller than LLVM’s new PM; a pass returns only a `bool` changed flag.

## `sources/llvm-project/llvm/include/llvm/SandboxIR/PassManager.h`
Purpose: generic pass manager template plus concrete function and region pass managers.

Important symbols/configuration: `PassManager<ParentPass, ContainedPass>` stores owned pass sequence; `CreatePassFunc` builds passes from parsed pipeline components; pipeline grammar supports pass names, `<args>`, `(aux args)`, nesting, and comma delimiters. Concrete types are `FunctionPassManager` and `RegionPassManager`.

Dependencies: builds on `Pass.h`, `DenseMap`, `STLExtras`, `Debug`, `Compiler.h`.

Integration role: this is the orchestration layer for SandboxIR pipelines. It doubles as a pass itself, enabling nested pass-manager pipelines.

Risks: parser exits the process with `exit(1)` on malformed pipeline strings or unknown passes instead of returning `Error`; that is simple but hostile to library-style embedding. The state machine is subtle, especially `AuxArgsEnded`, where subsequent control flow flips to `ScanArgs` after adding the pass. All parsing is string-based and opaque to individual passes.

Study notes: understand the grammar and state transitions before changing pipeline syntax. `print()` serializes nested managers using the same tokens.

## `sources/llvm-project/llvm/include/llvm/SandboxIR/Region.h`
Purpose: represents a transformation region for SandboxIR vectorization-style workflows, grouping newly created instructions plus optional auxiliary instruction sequence.

Important symbols/configuration: `Region` stores `SetVector<Instruction *> Insts`, `SmallVector<Instruction *> Aux`, metadata markers `MDKind = "sandboxvec"`, `RegionStr = "sandboxregion"`, `AuxMDKind = "sandboxaux"`, and callback IDs for context create/erase hooks. `createRegionsFromMD` reconstructs regions from instruction metadata.

Dependencies: depends on SandboxIR `BasicBlock`, `Function`, `Instruction`, `Context`, LLVM metadata types, `SetVector`, and `iterator_range`.

Integration role: Region is the unit of horizontal transformation and rollback/profitability evaluation, especially for vectorization passes. Metadata marking is the persistence mechanism across IR materialization.

Risks: region membership is represented by LLVM metadata, so stale or partially written metadata can break reconstruction. `Aux` handling is order-sensitive and debug builds assert against gaps. Ownership semantics are nontrivial: aux instructions are tagged as members but may not count toward region-local cost accounting, per comments.

Study notes: separate the “membership set” (`Insts`) from the ordered “auxiliary sequence” (`Aux`). The template `createRegionsFromMD` is the key restoration path.

## `sources/llvm-project/llvm/include/llvm/SandboxIR/Tracker.h`
Purpose: change-tracking and rollback infrastructure for SandboxIR mutations.

Important symbols/configuration: `Tracker` has states `Disabled`, `Record`, `Reverting`, supports nested checkpoints via `Snapshots`, and stores `IRChangeBase` objects. Change types model many specific mutations: `UseSet`, `UseSwap`, PHI add/remove, compare operand swap, erase/remove/move/insert instruction, generic setter templates, switch/catchswitch edits, shuffle mask edits, etc. Debug mode adds `IRSnapshotChecker` for structural IR equivalence checks.

Dependencies: depends on LLVM `IRBuilder`, `Instruction`, stable hashing, `PointerUnion`, and many SandboxIR instruction/value/use classes.

Integration role: this is the transaction layer enabling speculative transforms: `save()`, mutate through normal APIs, then `accept()` or `revert()`. Other SandboxIR mutators are expected to emit these change objects transparently.

Risks: correctness depends on every reversible mutation registering the right change object in the right order. Destructor enforcement means callers must resolve outstanding checkpoints. Nested snapshots and revert order are subtle. Many revert paths assume corresponding forward APIs exist and remain symmetric; comments note some operations elsewhere are intentionally not implemented because they are not revertible.

Study notes: the generic setter templates are the reusable backbone; the custom change classes mark exceptional cases where simple get/set symmetry is not enough. Debug snapshotting compares full textual IR per function, not just object identity.

## `sources/llvm-project/llvm/include/llvm/SandboxIR/Type.h`
Purpose: thin immutable SandboxIR wrapper over `llvm::Type` plus selected derived-type factories.

Important symbols/configuration: `Type` stores `llvm::Type *LLVMTy` and `Context &Ctx`; it exposes a broad set of LLVM type predicates and size queries, static factories for common integers/bytes/floats, plus conversions between “byte” and integer types. Derived wrappers include `PointerType`, `ArrayType`, `StructType`, `VectorType`, `FixedVectorType`, `ScalableVectorType`, `FunctionType`, `IntegerType`, and `ByteType`.

Dependencies: depends on LLVM `Type`, `DerivedTypes`, `APInt`, `SmallPtrSet`, and many SandboxIR classes via friend declarations.

Integration role: gives SandboxIR code a stable type façade parallel to its value/instruction façade. Instruction `create(...)` APIs use friend access to pass `LLVMTy` directly into LLVM builders.

Risks: some APIs are incomplete (`TODO: add missing functions` appears throughout). `isSized` copies a caller-provided `Visited` set into an LLVM set; callers must provide a non-null `Visited` pointer as written. There is heavy friend-based coupling. The presence of LLVM `ByteType` wrappers indicates this branch targets LLVM with byte-type support, so portability to older LLVM assumptions may be limited.

Study notes: learn the factory helpers and vector-type helpers first; most other methods are straightforward pass-throughs.

## `sources/llvm-project/llvm/include/llvm/SandboxIR/Use.h`
Purpose: SandboxIR representation of a single def-use edge.

Important symbols/configuration: `Use` holds raw `llvm::Use *LLVMUse`, owning `User *Usr`, and `Context *Ctx`; it provides `get`, `set`, `getUser`, `getOperandNo`, and `swap`. Constructors are private and only exposed to trusted friends.

Dependencies: depends on LLVM `Use`, SandboxIR `Value`, `User`, `Context`, and some instruction classes that need raw access.

Integration role: foundational edge object used by operand iterators, user iterators, replacement utilities, and Tracker change objects.

Risks: unlike `llvm::Use`, this object is not uniqued and is passed by value, so identity is “pointer plus user plus context”, not object identity. Because it stores raw pointers, lifetime safety depends on the underlying LLVM use graph and wrapper objects remaining valid.

Study notes: treat it as a lightweight view, not a persistent owning handle.

## `sources/llvm-project/llvm/include/llvm/SandboxIR/User.h`
Purpose: SandboxIR base class for values with operands.

Important symbols/configuration: `OperandUseIterator` iterates operand `Use`s; `User` extends `Value` with virtual `getOperandUseInternal` and `getUseOperandNo`, default single-LLVM-instruction implementations, operand ranges, `getOperand`, `setOperand`, and `replaceUsesOfWith`.

Dependencies: depends on LLVM `User`/`Value`, SandboxIR `Use`, `Value`, `Context`, and generated instruction friend declarations.

Integration role: this is the abstraction boundary that allows some SandboxIR instructions to diverge from raw LLVM operand layout while keeping a uniform operand API.

Risks: subclasses that map to multiple LLVM instructions must override the default operand machinery correctly. Iterator correctness depends on `getOperandUseInternal(OpIdx == getNumOperands())` supporting end iterators. Debug verification only checks the raw LLVM value is a `llvm::User`, not higher-level invariants.

Study notes: the key design point is operand indirection; many higher-level APIs assume `User` can hide operand-layout differences.

## `sources/llvm-project/llvm/include/llvm/SandboxIR/Utils.h`
Purpose: grab-bag of analysis and inspection helpers for SandboxIR values/instructions.

Important symbols/configuration: `getExpectedType` and `getExpectedValue` normalize store/return behavior; `getMemInstructionBase` unwraps underlying objects for loads/stores; `getNumBits` overloads use `DataLayout`; `memoryLocationGetOrNone`, `getPointerDiffInBytes`, `atLowerAddress`, `aliasAnalysisGetModRefInfo`, and `verifyFunction` bridge LLVM analysis APIs.

Dependencies: relies on LLVM AliasAnalysis, LoopAccessAnalysis, MemoryLocation, ScalarEvolution, ValueTracking, Verifier; SandboxIR `Function` and `Instruction`.

Integration role: convenience layer for passes and analyses that need common LLVM analysis queries without constantly unwrapping `Val`.

Risks: templates are restricted to `LoadInst`/`StoreInst` through `static_assert`. `getPointerDiffInBytes` returns `false` when underlying objects differ, exploiting implicit conversion to `std::optional<int>`; it works but is stylistically fragile. These helpers expose LLVM analysis semantics directly, so SandboxIR-specific multi-instruction abstractions may still need special handling.

Study notes: `getExpectedType/Value` are important when writing generic width/type logic over side-effecting instructions.

## `sources/llvm-project/llvm/include/llvm/SandboxIR/Value.h`
Purpose: root SandboxIR value abstraction, wrapping LLVM values and providing use/user traversal, type lookup, and replacement.

Important symbols/configuration: `ClassID` is generated from `.def` files; `Value` stores `SubclassID`, debug `UID`, raw `llvm::Value *Val`, and `Context &Ctx`. It provides `uses()`, `users()`, `getNumUses`, `getType`, `replaceUsesWithIf`, `replaceAllUsesWith`, and debug dumping helpers. `OpaqueValue` is the fallback wrapper for `MetadataAsValue` or `InlineAsm`.

Dependencies: depends on LLVM `Metadata`, `Value`, SandboxIR `Use`, `Type`, many friend classes, and `.def` registries.

Integration role: foundational wrapper that all SandboxIR IR objects inherit from. It is also the central place where LLVM values are mapped back into SandboxIR iteration and replacement APIs.

Risks: the file is deeply friend-heavy, which simplifies wrapper implementation but increases coupling. Comments note some SandboxIR instructions may represent multiple LLVM instructions, with `Val` pointing at the bottom-most one, so any code that assumes 1:1 mapping is wrong. Lifetime and consistency rely on `Context`.

Study notes: understand `Value` before anything else; most higher layers are additive. The user-iteration path is `Value -> UserUseIterator -> Use -> User`.

## `sources/llvm-project/llvm/include/llvm/SandboxIR/Values.def`
Purpose: generated registry of SandboxIR `ClassID`s, opcode mappings, and wrapper class names.

Important symbols/configuration: defines `DEF_VALUE`, `DEF_USER`, `DEF_CONST`, `DEF_INSTR`, `OP`, and `OPCODES` entries. It lists core values/constants and all instruction classes/opcodes, including multi-opcode families like unary ops, binary ops, and casts.

Dependencies: included by multiple headers to generate enums, friends, and classof logic. It is also chained via `ValuesDefFilesList.def` with specialization-specific def files.

Integration role: single source of truth for wrapper taxonomy and opcode enumeration. Many switch statements and friend lists depend on it.

Risks: there appears to be a visible inconsistency: `DEF_INSTR(ICmp, OP(ICmp), FCmpInst)` and `DEF_INSTR(FCmp, OP(FCmp), ICmpInst)` look swapped relative to class names. If intentional, it needs explanation elsewhere; if accidental, it would poison type registration and opcode/class mapping. Any edit here has broad generated impact.

Study notes: read this file alongside `Instruction::Opcode` generation and `Value::ClassID` generation to understand how wrapper identity is assigned.

## `sources/llvm-project/llvm/include/llvm/SandboxIR/ValuesDefFilesList.def`
Purpose: include list for all SandboxIR value-definition registries across specializations.

Important symbols/configuration: includes core `llvm/SandboxIR/Values.def` and vectorizer-specific `llvm/Transforms/Vectorize/SandboxVectorizer/SandboxVectorizerIRValues.def`.

Dependencies: acts purely as a registry combiner.

Integration role: lets common code generate enums/friend lists/opcode names that include both base SandboxIR and specialization extensions.

Risks: ordering matters because enum/value-generation macros consume the combined stream. Any specialization file can extend the core taxonomy globally.

Study notes: this is the extension seam for alternative SandboxIR IR specializations.

## `sources/llvm-project/llvm/include/llvm/Support/AArch64AttributeParser.h`
Purpose: declares an AArch64 ELF build-attribute parser and a compact extracted representation.

Important symbols/configuration: `AArch64AttributeParser` subclasses `ELFExtendedAttrParser`, using a shared tags-name map from `returnTagsNamesMap()`. `AArch64BuildAttrSubsections` models parsed output with nested `PauthSubSection` and `AndFeatures`. `extractBuildAttributesSubsections` extracts the compact struct from a parser instance.

Dependencies: depends on `ELFAttrParserExtended.h`, `ELFAttributes.h`, `Compiler.h`.

Integration role: support-layer parser for toolchain components that print or consume AArch64 build attributes.

Risks: parser details are out-of-line; this header only exposes shape. `returnTagsNamesMap()` returns a mutable static vector reference, so initialization/lifetime discipline matters in implementation.

Study notes: pair this with `AArch64BuildAttributes.h`; one defines parsing, the other defines vocabulary.

## `sources/llvm-project/llvm/include/llvm/Support/AArch64BuildAttributes.h`
Purpose: vocabulary header for AArch64 build attributes.

Important symbols/configuration: enums for `VendorID`, `SubsectionOptional`, `SubsectionType`, `PauthABITags`, `FeatureAndBitsTags`, and flag bits `FeatureAndBitsFlag`; each has string/id conversion declarations and “unknown” sentinel `404` values.

Dependencies: only `StringRef`.

Integration role: shared constants and conversion API used by parsers, printers, and possibly assemblers/object tools handling AArch64 build attributes.

Risks: sentinel `404` values are recognizable but ad hoc; code using raw integers must treat them carefully. No constexpr maps are visible here, so correctness depends on out-of-line implementations.

Study notes: this file is schema-like; it defines names and numeric IDs, not parsing behavior.

## `sources/llvm-project/llvm/include/llvm/Support/AMDGPUAddrSpace.h`
Purpose: AMDGPU address-space definitions and helper utilities for LLVM, DWARF mapping, and null pointer semantics.

Important symbols/configuration: `AMDGPUAS` enumerates GPU address spaces, including flat/global/local/private/constant/buffer/resource and constant buffer slots; helpers classify flat/global/constant spaces; `DWARFAS` defines DWARF encodings; `mapToDWARFAddrSpace` is constexpr table-driven; `getNullPointerValue` returns `-1` for private/local/region and `0` otherwise.

Dependencies: only `<cstdint>`.

Integration role: shared backend/tooling constants for codegen, debug info, and IR lowering decisions around address spaces.

Risks: comments note some internal spaces can be renumbered, while others must not be reordered. Several aliases intentionally overlap numerically (`PARAM_D_ADDRESS = 6`, `CONSTANT_ADDRESS_32BIT = 6`; `PARAM_I_ADDRESS = 7`, `BUFFER_FAT_POINTER = 7`), so semantic interpretation is context-dependent.

Study notes: distinguish architectural address spaces from DWARF encodings; the null-pointer convention is target-specific and not uniformly zero.

## `sources/llvm-project/llvm/include/llvm/Support/AMDGPUMetadata.h`
Purpose: schema and serialization API for AMDGPU HSA and PAL metadata.

Important symbols/configuration: large nested namespace structure under `llvm::AMDGPU::HSAMD` defines version constants, assembler directives, enums for access/address/value kinds, and in-memory `Metadata` structs for kernel attributes, arguments, code properties, debug properties, kernels, and top-level metadata. It also declares `fromString`/`toString`. `PALMD` defines assembler directives and numeric metadata keys.

Dependencies: `StringRef`, `Compiler.h`, STL containers, `system_error`.

Integration role: canonical metadata model used by AMDGPU frontend/backend/object emission and parsing code. This is ABI-relevant because these structs describe emitted metadata content and required/optional fields.

Risks: many fields are marked required/optional only in comments, so validation must happen elsewhere. Some deprecated concepts remain (`ValueType`) for compatibility. `CodeProps::Metadata::notEmpty()` always returns `true`, so `empty()` is always `false`; that is intentional per required fields, but easy to misread.

Study notes: treat this as a wire-format schema header. The nested `Key` constants are useful for matching YAML/msgpack/textual serializers.

## `sources/llvm-project/llvm/include/llvm/Support/AMDGPUObjLinkingInfo.h`
Purpose: shared enums for `.amdgpu.info` object-linking metadata between LLVM AMDGPU backend and LLD.

Important symbols/configuration: `InfoKind` enumerates entry kinds with a compact binary layout contract `[kind:u8][len:u8][payload]`; entries after `INFO_FUNC` belong to that function scope. `FuncInfoFlags` is a bitmask enum with `FUNC_USES_VCC`, `FUNC_USES_FLAT_SCRATCH`, `FUNC_HAS_DYN_STACK`.

Dependencies: `BitmaskEnum.h`, `<cstdint>`.

Integration role: cross-component ABI contract for linker-visible function/resource/call graph metadata.

Risks: comments explicitly make unknown kinds forward-compatible by length-skipping, so kind numbers are format-stable. Any change here requires coordinated backend and linker updates.

Study notes: this is small but high-stakes: it defines an on-disk section protocol, not just an internal enum.

## `sources/llvm-project/llvm/include/llvm/Support/AMDHSAKernelDescriptor.h`
Purpose: defines the AMDHSA kernel descriptor layout and associated bitfield encodings.

Important symbols/configuration: bitfield macros `AMDHSA_BITS_ENUM_ENTRY`, `AMDHSA_BITS_GET`, `AMDHSA_BITS_SET`; large enum sets for `COMPUTE_PGM_RSRC1/2/3`, kernel code properties, kernarg preload, floating-point modes, and system VGPR workitem IDs. `kernel_descriptor_t` is the 64-byte ABI struct with fixed offsets and `static_assert`s validating size/offsets.

Dependencies: `<cstddef>`, `<cstdint>`.

Integration role: core ABI header for AMDGPU kernel descriptors shared across assembler, disassembler, printer, streamer, and likely runtime-facing code. The warning comment explicitly calls out companion components that must stay in sync.

Risks: ABI-sensitive. The bitfield macros use `1 << WIDTH`, which assumes widths fit the underlying integer expression; current widths do, but this macro style is fragile if widened. Any layout change requires auditing multiple backend tools.

Study notes: start with `kernel_descriptor_t` and offset asserts, then layer in the bitfield enums used to pack resource registers.

## `sources/llvm-project/llvm/include/llvm/Support/ARMAttributeParser.h`
Purpose: declares the ARM ELF attribute parser and its tag-specific handlers.

Important symbols/configuration: `ARMAttributeParser` subclasses `ELFCompactAttrParser`; `DisplayHandler` maps `ARMBuildAttrs::AttrType` to handler member functions; numerous private handler methods exist for ARM/Thumb ISA, FP ABI, PCS, PAC/BTI, compatibility, and other AEABI tags. Constructors initialize the parser with ARM attribute tags and vendor `"aeabi"`.

Dependencies: `ARMBuildAttributes.h`, `StringRef`, `ELFAttrParserCompact.h`, `Error.h`.

Integration role: support-layer parser/printer for ARM build attributes in object tooling.

Risks: dispatch is table-driven via `displayRoutines[]`, so omissions or mismatches in that table would silently skip handler coverage depending on implementation. Error-based API is better behaved than some SandboxIR parser code, but still depends on out-of-line implementations.

Study notes: compare this to the AArch64 parser: ARM uses compact attributes and a richer handler surface per tag.
