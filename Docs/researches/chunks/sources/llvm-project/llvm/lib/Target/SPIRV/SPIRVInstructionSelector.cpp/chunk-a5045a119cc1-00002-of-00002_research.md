## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVInstructionSelector.cpp` Chunk Notes

**Purpose:**  
This chunk implements SPIR-V GlobalISel instruction selection helpers for several LLVM generic operations and SPIR-V intrinsics. It lowers first-bit queries, allocas/frame indices, abort/trap operations, branches, phis, global values, math intrinsics, builtin input loads, and resource handle loading into SPIR-V `MachineInstr`s.

**Important symbols/configuration:**
- `selectFirstBitLow`, visible tail of first-bit-high logic: handles 16/32/64-bit integer widths and emits `GL::FindILsb`/related extended instructions, with unsupported diagnostics for other widths.
- `selectAllocaArray`: emits `OpVariableLengthArrayINTEL`; adds `Alignment` decoration outside shader mode.
- `isConcreteSPIRVType`: local validator for `SPV_KHR_abort` message types. Accepts numeric scalars, physical pointers, vectors, matrices, arrays, structs recursively; rejects bool/void/opaque/abstract types.
- `selectAbort`: lowers `llvm.spv.abort` to `OpAbortKHR` after concrete-type validation.
- `selectTrap`: lowers `G_TRAP`/`G_UBSANTRAP` to `OpAbortKHR` only when `SPV_KHR_abort` is enabled; otherwise silently drops them.
- `selectFrameIndex`: emits function-scope `OpVariable` at the required function-entry variable position.
- `selectBranch` / `selectBranchCond`: compensate for backward selector traversal and SPIR-V’s explicit branch requirements.
- `selectPhi`: converts generic phi shape into `TargetOpcode::PHI`.
- `selectGlobalValue`: handles unnamed globals, functions-as-values, function pointer extension behavior, global variable declarations/definitions, linkage import handling, storage class selection, and AMD externally-initialized decoration via `HostAccessINTEL`.
- `selectLog10`: uses OpenCL `log10` when available; otherwise lowers through GLSL `Log2 * 0.30103`, carefully matching FP precision.
- `selectFpowi`: maps to OpenCL `pown` or GLSL `Pow(base, OpConvertSToF(exp))`.
- `selectModf`: builds OpenCL `modf` scaffolding using a function-scope `OpVariable`, returns fractional part, and loads integral part.
- `loadVec3BuiltinInputID` / `loadBuiltinInputID`: create decorated Input globals for builtins and emit loads/extracts.
- `widenTypeToVec4`: normalizes scalar/vector type to a 4-lane vector type.
- `loadHandleBeforePosition`: handles `spv_resource_handlefrombinding`, creates resource pointer, and loads/copies image or structured-buffer handles.
- `errorIfInstrOutsideShader`: central shader-only guard.
- `createSPIRVInstructionSelector`: factory returning `SPIRVInstructionSelector`.

**Dependencies and integration role:**  
This code depends heavily on target helpers and registries visible through `GR`, `STI`, `TII`, `TRI`, `RBI`, `MRI`, and `MachineIRBuilder`. It integrates LLVM GlobalISel generic opcodes and intrinsics with SPIR-V-specific opcodes, storage classes, decorations, capabilities, extended instruction sets, and target extension availability.

Important external concepts used in this chunk include:
- SPIR-V opcodes: `OpVariable`, `OpLoad`, `OpBranch`, `OpBranchConditional`, `OpAbortKHR`, `OpExtInst`, `OpConstantNull`, `OpUndef`, `OpCompositeExtract`, `OpVariableLengthArrayINTEL`.
- SPIR-V decorations/capabilities/extensions: `Alignment`, `HostAccessINTEL`, `SPV_KHR_abort`, `SPV_INTEL_function_pointers`, `RuntimeDescriptorArrayEXT`.
- Extended instruction sets: `OpenCL_std`, `GLSL_std_450`.
- LLVM machine IR concepts: `MachineInstr`, `MachineBasicBlock`, virtual registers, `G_BR`, `G_BRCOND`, `G_TRAP`, `G_UBSANTRAP`, PHIs, frame indices, globals.

**Risks and sharp edges:**
- `selectBranchCond` assumes `MBB.getNextNode()` exists when relying on fallthrough; malformed terminal blocks could be risky.
- `selectTrap` silently drops traps when `SPV_KHR_abort` is unavailable, which is intentional here but semantically lossy.
- `isConcreteSPIRVType` recursively follows aggregate element types without an explicit visited set; recursive/invalid type graphs would be problematic if possible upstream.
- `selectGlobalValue` has nuanced behavior for function operands depending on `SPV_INTEL_function_pointers`; without the extension, functions become null constants.
- `selectLog10` precision handling is important: the constant must match scalar FP semantics or SPIR-V validation can fail for narrow types.
- `selectModf` only implements the OpenCL path; the GLSL path asserts false because `GL::Modf` is deprecated.
- Builtin input helpers synthesize globals and assume operand forms, e.g. constant immediate index wrapped in a type assignment.
- Resource handle loading behavior differs for structured buffers versus images; wrong type classification would produce wrong `OpCopyObject`/`OpLoad`.

**Study notes:**  
This chunk is useful for understanding how the SPIR-V backend bridges LLVM generic operations into SPIR-V’s stricter structural model. Pay attention to places where instruction selection must also satisfy SPIR-V layout rules, such as function-scope `OpVariable` placement, explicit branch targets, type-ID operands, storage classes, and decorations. The code repeatedly uses `GR` as the central authority for SPIR-V type creation, lookup, register typing, global construction, and constants.
