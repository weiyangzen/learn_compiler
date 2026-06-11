## `sources/llvm-project/llvm/lib/Target/AMDGPU/Utils/AMDGPUBaseInfo.cpp`
Purpose: implementation body for AMDGPU target “base info” utilities used by asm parsing/printing, MC/lowering decisions, occupancy/resource calculations, metadata parsing, and instruction/property classification across many GPU generations.

- Core configuration entrypoint is `DefaultAMDHSACodeObjectVersion`, a hidden `cl::opt` that supplies the fallback HSA code object version when module flags or asm directives do not override it.
- A large amount of behavior is ISA-version keyed: waitcnt field packing/unpacking, depctr field widths, implicit arg offsets, VOPD encoding family selection, resource granularity, wave size, LDS size, SGPR/VGPR limits, SMRD offset legality, and feature predicates like `isGFX11Plus`.
- The file is heavily table-driven through generated includes from `AMDGPUGenInstrInfo.inc` and `AMDGPUGenSearchableTables.inc`; wrapper functions such as `getMIMGOpcode`, `getMUBUFOpcode`, `getWMMAIsXDL`, `getVOPDFull`, and divergence-format lookups expose those generated tables as stable helpers.
- `namespace IsaInfo` is the main hardware resource model: it computes wavefront size, CU/WGP interpretation, max waves/workgroups, SGPR/VGPR alloc and encoding granules, addressable register counts, occupancy, and dynamic-VGPR special cases. This is integration-critical for register allocation, occupancy tuning, and kernel descriptor emission.
- `namespace VOPD` encapsulates dual-issue operand layout/validation logic. `ComponentProps`, `ComponentLayout`, `ComponentInfo`, and `InstInfo` model how X/Y component operands map into parsed operands and MC operands, and detect bank conflicts / invalid VGPR pairing. This is subtle and highly correctness-sensitive.
- Metadata and attribute helpers are concentrated in utilities like `getIntegerPairAttribute`, `getIntegerVecAttribute`, `hasValueInRangeLikeMetadata`, `ClusterDimsAttr::get`, and argument-passing predicates such as `isArgPassedInSGPR`; these bridge LLVM IR attributes/metadata into backend policy.
- Assembly/encoding helpers include register-name parsing (`parseAsmPhysRegName`), literal-inline checks (`isInlinableLiteral*`, packed-16 variants, `encode32BitLiteral`), SMRD offset encoding, message encoding/validation (`SendMsg`), export-target parsing (`Exp`), MTBUF format conversions, and `DepCtr` symbolic encoding/decoding.
- Integration role: this is a shared utility hub used by multiple AMDGPU backend layers, so many “small” helpers here are effectively ABI/encoding policy. Changes ripple into assembler syntax acceptance, emitted instruction encodings, metadata blobs, and occupancy/resource computation.
- Risks: many branches encode hardware generation quirks with magic constants; wrong version gating can silently corrupt encodings. Several helpers assume generated tables are complete and consistent. There are many “default/fallback” paths that may mask unsupported combinations until late.
- Study notes: trace by subsystem rather than top-to-bottom. Start with `IsaInfo`, `DepCtr`/waitcnt, VOPD, SMRD offset handling, then instruction-table wrappers. The anonymous-namespace bitfield helpers (`packBits`, `unpackBits`, width/shift selectors) are foundational for the waitcnt/depctr code.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/Utils/AMDGPUBaseInfo.h`
Purpose: public declaration surface for AMDGPU base-info utilities. It defines the backend-facing API for resource calculations, instruction classification, encoding helpers, metadata parsing helpers, and target feature predicates implemented mostly in `AMDGPUBaseInfo.cpp`.

- Important API clusters are clearly visible: HSA code object helpers, `IsaInfo` occupancy/register APIs, MIMG/MUBUF/MTBUF/table-driven opcode lookup, VOPD modeling classes, waitcnt/depctr encoding APIs, PAL/MTBUF/SendMsg helpers, literal/operand utilities, and feature predicates (`isGFX*`, `has*`).
- `AMDGPUTargetID` is the main target-id abstraction. It stores xnack/sramecc state, can parse both feature strings and target-id strings, and prints canonical target IDs. This is frontend/driver integration surface, not just an internal convenience.
- The header exposes template helpers `EncodingField` and `EncodingFields`, plus `Hwreg` encoders, providing reusable bitfield encoding/decoding infrastructure for hardware register immediates.
- `VOPD` declarations are structurally important: `ComponentProps`, `ComponentLayout`, `ComponentInfo`, and `InstInfo` define the contract used to reason about operand mapping and validation for dual-issued instructions.
- Several APIs are annotated `LLVM_READONLY`/`LLVM_READNONE`, signaling they are expected to be pure query helpers and are safe for aggressive reuse.
- Integration role: this header is the shared contract across AMDGPU backend components. It centralizes feature/ISA policy so passes, asm parsers, streamers, and MC utilities do not each re-encode generation logic.
- Risks: the surface is very broad, mixing high-level policy, low-level bit encodings, and assembler conveniences. Some declarations visible here are not defined in the shown subset (`getIntegerAttribute`, `getSOPPWithRelaxation`, `hasDynamicVGPR`, `isLegalSMRDImmOffset`, `isInvalidSingleUse*`), so consumers depend on definitions outside this prompt.
- Study notes: use the namespace structure as the map. `IsaInfo`, `VOPD`, `DepCtr`, `Exp`, `MTBUFFormat`, and `SendMsg` are the main conceptual groupings; the many standalone `isGFX*`/`has*` helpers are thin policy probes.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/Utils/AMDGPUDelayedMCExpr.cpp`
Purpose: implements deferred resolution of `MCExpr` values into MsgPack document nodes when values are not immediately absolute at metadata construction time.

- `getNode` is the conversion point from an evaluated `MCValue` into a concrete `msgpack::DocNode`, supporting only `Int`, `UInt`, and `Boolean`; unsupported types produce an empty node.
- `DelayedMCExprs::assignDocNode` opportunistically resolves an expression immediately if `evaluateAsRelocatable` returns an absolute value; otherwise it records `(DocNode ref, type, expr)` in `DelayedExprs`.
- `resolveDelayedExpressions` is an all-or-nothing drain loop: it processes the queue in order and stops with `false` on the first expression that is still non-absolute. Successfully resolved nodes are overwritten in place.
- `clear` and `empty` are simple queue lifecycle helpers.
- Integration role: this is a small but important support class for metadata emitters that need to build a structured MsgPack document before MC expressions are fully resolved, notably PAL metadata.
- Risks: only absolute expressions are supported. Any relocatable/non-constant expression left at emission time causes failure to resolve. Also, the queue stores references to `DocNode`s, so node lifetime and document stability must outlive the delayed resolution pass.
- Study notes: understand this together with its only visible consumer, `AMDGPUPALMetadata`, where deferred register counts and register values are attached to metadata fields before final blob/string emission.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/Utils/AMDGPUDelayedMCExpr.h`
Purpose: declaration of the small deferred-MC-expression helper used to postpone MsgPack node assignment until `MCExpr`s become absolute.

- `DelayedMCExprs` owns a `std::deque<Expr>` where each `Expr` stores a `msgpack::DocNode&`, desired `msgpack::Type`, and `const MCExpr*`.
- Public API is intentionally tiny: `assignDocNode`, `resolveDelayedExpressions`, `clear`, and `empty`.
- The design choice to store `DocNode&` rather than copies means it mutates an already-built document in place during final resolution.
- Integration role: acts as the bridge between MC-layer symbolic expressions and the metadata document model, avoiding premature stringification or ad hoc side channels.
- Risks: reference members make object lifetime and copy/move behavior sensitive; correctness depends on referenced `DocNode`s remaining valid. There is also no partial-resolution/reporting API beyond the final boolean.
- Study notes: treat this as a stateful queue, not a general expression engine. It is specialized for metadata assembly pipelines.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/Utils/AMDGPUPALMetadata.cpp`
Purpose: implementation of PAL metadata accumulation, mutation, serialization, and deserialization for AMDGPU, supporting both legacy register-pair metadata and newer MsgPack/YAML-backed metadata.

- `readFromIR` recognizes two frontend-provided IR metadata formats: new `amdgpu.pal.metadata.msgpack` blobs and old `amdgpu.pal.metadata` key/value tuples. It sets `BlobType` accordingly, defaulting to MsgPack when no legacy metadata exists.
- Blob I/O is split by format: `setFromBlob`, `setFromLegacyBlob`, `setFromMsgPackBlob`, `toLegacyBlob`, and `toMsgPackBlob`. Legacy format is linear little-endian register/value pairs; new format relies on `msgpack::Document`.
- Stage/register routing is encoded through helpers like `getStageName`, `getRsrc1Reg`, and `getScratchSizeKey`, then exposed via mutators such as `setRsrc1`, `setRsrc2`, `setNumUsedVgprs`, `setScratchSize`, `setEntryPoint`, `setWave32`, and function-level setters for stack/LDS/register counts.
- `setRegister(unsigned, const MCExpr*, MCContext&)` is the most delicate path: it OR-combines multiple symbolic writes using `MCBinaryExpr::createOr`, caches expressions in `REM`, and hands final node assignment to `DelayedExprs`.
- `toString` emits assembler directives. Legacy output is a flat `.amdgpu_pal_metadata`-style register list; MsgPack output is YAML between begin/end directives, temporarily rewriting numeric register keys into annotated `"0x... (NAME)"` strings for readability.
- Internal document-navigation helpers (`refRegisters`, `getRegisters`, `refShaderFunctions`, `refComputeRegisters`, `refGraphicsRegisters`, `refHwStage`, `getHwStage`) define the MsgPack schema shape under `amdpal.pipelines[0]`.
- Version handling is lazy: `getPALVersion` looks up `amdpal.version`, caches the node, and defaults to PAL `2.6` if missing. `setEntryPoint` changes behavior for PAL `>= 3.6`.
- Integration role: this is the backend’s PAL metadata assembler. It sits between IR metadata, backend resource computations, MC expressions, and the final `.note`/asm emission path.
- Risks: format duality adds complexity. Some writes are intentionally ignored in new format for pseudo-registers `>= 0x10000000`. `DelayedExprs.resolveDelayedExpressions()` may leave emission incomplete; `ResolvedAll` tracks that, but callers must check `resolvedAllMCExpr()` if they care. The huge register-name table is manual and can drift.
- Study notes: follow the lifecycle: `readFromIR`/`setFromBlob` -> mutation via setters -> `toString` or `toBlob`. The MsgPack schema helpers are the best place to understand how PAL metadata is organized.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/Utils/AMDGPUPALMetadata.h`
Purpose: declaration of the PAL metadata builder/serializer used by AMDGPU asm and ELF streamers.

- The class owns both format state (`BlobType`) and the mutable MsgPack document/cached subnodes (`Registers`, `HwStages`, `ShaderFunctions`, `ComputeRegisters`, `GraphicsRegisters`), plus delayed-expression state (`DelayedExprs`, `REM`, `ResolvedAll`).
- Public setters cover stage registers, resource counts, scratch sizes, entry points, function-level metadata, wave32 enablement, and direct compute/graphics register updates.
- Output surfaces are `toString` for asm directives and `toBlob` for note payload emission; input surfaces are `readFromIR`, `setFromBlob`, and `setFromString`.
- `RegisterExprMap` tracks symbolic register writes by register number so repeated `setRegister(..., MCExpr*)` calls can be OR-composed rather than overwritten.
- Version-query helpers (`getPALMajorVersion`, `getPALMinorVersion`, `getPALVersion`) and `resolvedAllMCExpr()` expose state needed by higher emitters.
- Integration role: this header defines the metadata mutation API consumed by AMDGPU printer/streamer code; it also formalizes the split between legacy PAL metadata and new AMDGPU metadata note formats.
- Risks: the class is stateful and caches document subnodes, so `reset()` is required for safe reuse. Many operations create nodes on demand, which is convenient but can hide accidental schema growth.
- Study notes: pair this header with `AMDGPUDelayedMCExpr.h` and the `.cpp` schema helper methods. The private `ref*`/`get*` methods reveal the intended tree shape of the MsgPack document.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/Utils/AMDKernelCodeTInfo.h`
Purpose: macro-generated field table for parsing and printing `amd_kernel_code_t` / `AMDGPUMCKernelCodeT` structures, including raw fields, code-property bits, and compute program resource register subfields.

- This header is not a normal API header; it is an include-time table definition controlled by macros like `RECORD`, `PRINTFIELD`, `FIELD`, `CODEPROP`, `COMPPGM1`, and `COMPPGM2`.
- It maps user-facing textual names to structure members and subfields. Examples include raw kernel-code header fields (`kernel_code_entry_byte_offset`), `code_properties` bits (`enable_wavefront_size32`, `is_xnack_enabled`), and packed `compute_pgm_resource_registers` slices (`compute_pgm_rsrc1_vgprs`, `compute_pgm_rsrc2_user_sgpr`, `lds_size`, trap/workgroup-id enables).
- `PRINTCOMP` and `PARSECOMP` generate lambdas that read/write subfields through `G_00B848_*` / `S_00B848_*` and `G_00B84C_*` / `S_00B84C_*` accessor macros, masking and shifting into the 64-bit `compute_pgm_resource_registers`.
- Integration role: this table underpins assembler/disassembler-style printing and parsing of kernel descriptor fields without duplicating the field list in multiple places.
- Risks: because behavior is macro-driven, include context matters. Misdefining `RECORD`/support macros or changing field order/names can silently affect all generated parsers/printers. The TODO comments also show incomplete semantic decomposition for some packed fields like float mode and exception bits.
- Study notes: read it as data, not control flow. The bottom “table” region is the important part; the macro prelude just defines how each row expands in different inclusion contexts.
