## `sources/llvm-project/llvm/lib/Target/NVPTX/NVVMIntrRange.cpp`
- Purpose: function pass that annotates selected NVVM/PTX special-register intrinsics with return `!range` metadata so later optimizations can constant-fold or tighten value ranges for kernel code.
- Important symbols: `NVVMIntrRange`, `addRangeAttr`, `runNVVMIntrRange`, and the intrinsic switch over `tid.*`, `ntid.*`, `cluster_*`. It derives bounds from `getReqNTID`, `getOverallMaxNTID`, `getClusterDim`, and `getMaxClusterRank`.
- Integration: depends on `NVVMProperties.h` for kernel/launch metadata queries and emits both legacy and new-pass-manager entry points. It only runs on `CallingConv::PTX_Kernel`.
- Risks: range bounds are hardware-capped with fixed constants (`1024`, `64`, cluster caps), so correctness depends on those architectural assumptions matching the backend contract. Existing range metadata is intersected, which is good for monotonic refinement.
- Study notes: `reqntid`/`cluster_dim` produce single-value ranges via `[N, N+1)`, intentionally enabling InstCombine to fold reads like `ntid.x` or `cluster_nctaid.x` to constants later.

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVVMProperties.cpp`
- Purpose: central utility layer for reading NVVM function attributes and legacy `nvvm.annotations` metadata, including kernel launch dimensions, opaque texture/surface/sampler markers, managed globals, argument lowering flags, and call alignment metadata.
- Important symbols: `AnnotationCache`, `findOneNVVMAnnotation`, `findAllNVVMAnnotation`, `getFnAttrParsedInt`, `getFnAttrParsedVector`, `getOverall*` helpers, `isParamGridConstant`, and `getAlign(const CallInst&, unsigned)`.
- Dependencies: LLVM IR metadata/attribute APIs, `NVVMAttributes.h` string constants, and `ModRef` capture analysis helpers used to justify `grid_constant` lowering for `byval` args.
- Integration: this file is the query surface consumed by NVPTX passes such as `NVVMIntrRange`, plus lowering code that needs NVVM-specific semantic flags without directly parsing metadata.
- Risks: locking is subtle. Cache lookup helpers acquire `AC.Lock` and then call cache-fill helpers that also lock the same mutex, so correctness depends on `sys::Mutex` reentrancy/behavior. Attribute parsing emits hard context errors on malformed integer lists.
- Study notes: `getOverallMaxNTID`/`getOverallReqNTID` intentionally model PTX’s “product-only” semantics, not per-dimension guarantees. `getAlign(CallInst)` preserves compatibility with legacy `"callalign"` metadata after first checking proper stack-alignment attributes.

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVVMProperties.h`
- Purpose: declaration surface for NVVM property queries used across the NVPTX backend.
- Important symbols: `isKernelFunction`, `PTXOpaqueType`, launch-dimension accessors (`getMaxNTID`, `getReqNTID`, `getClusterDim`, `getOverall*`), resource queries (`getPTXOpaqueType`, `isManaged`), and ABI helpers (`isParamGridConstant`, `getAlign`).
- Integration: lightweight header wrapping LLVM IR types; callers can ask for NVVM semantics without depending on metadata parsing details.
- Risks: the inline `getAlign(const Function&, unsigned)` only checks stack-alignment attributes; callers needing legacy metadata must use the `CallInst` overload.
- Study notes: `isKernelFunction` is purely calling-convention based, so any earlier pass that fails to set `PTX_Kernel` will disable all downstream kernel-only logic here.

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVVMReflect.cpp`
- Purpose: module pass that replaces `__nvvm_reflect`, `__nvvm_reflect_ocl`, and `llvm.nvvm.reflect` calls with concrete integers for NVVM-style conditional compilation.
- Important symbols: `NVVMReflect::ReflectMap`, `populateReflectMap`, `handleReflectFunction`, `foldReflectCall`, CLI flags `-nvvm-reflect-enable` and `-nvvm-reflect-add`.
- Dependencies: LLVM constant folding utilities, module flags, intrinsic naming, and pass infrastructure. It recognizes `__CUDA_ARCH` from constructor `SmVersion * 10` and `__CUDA_FTZ` from `"nvvm-reflect-ftz"` module metadata.
- Integration: the pass rewrites IR before later scalar optimizations; `foldReflectCall` aggressively replaces dependent instructions and folds terminators to maximize dead-code elimination.
- Risks: `runOnModule` initializes `Changed = true`, so when reflection is enabled it reports modification even if nothing was rewritten; that over-invalidates analyses. Malformed reflect calls trigger `report_fatal_error` rather than graceful rejection.
- Study notes: unknown reflect keys intentionally become `0`, and command-line key/value pairs override both module metadata and the default SM-derived arch value.

## `sources/llvm-project/llvm/lib/Target/NVPTX/TargetInfo/CMakeLists.txt`
- Purpose: builds the `LLVMNVPTXInfo` component from `NVPTXTargetInfo.cpp`.
- Important configuration: links only `MC` and `Support`, and adds the library to the `NVPTX` component group.
- Integration: this is the lightweight target-registration layer used before the full codegen stack is pulled in.
- Study notes: keeping `TargetInfo` separate from codegen matches LLVM’s standard target decomposition and reduces dependency surface for tools that only need target discovery.

## `sources/llvm-project/llvm/lib/Target/NVPTX/TargetInfo/NVPTXTargetInfo.cpp`
- Purpose: registers the 32-bit and 64-bit NVPTX targets with LLVM’s target registry.
- Important symbols: `getTheNVPTXTarget32`, `getTheNVPTXTarget64`, and `LLVMInitializeNVPTXTargetInfo`.
- Dependencies: `TargetRegistry` and `Triple::{nvptx,nvptx64}`.
- Integration: this is the entry point looked up by LLVM target initialization; without it, the backend exists in source but cannot be discovered by tools.
- Study notes: both targets share the backend name string `"NVPTX"` while exposing distinct triples and user-visible target names `"nvptx"` / `"nvptx64"`.

## `sources/llvm-project/llvm/lib/Target/NVPTX/TargetInfo/NVPTXTargetInfo.h`
- Purpose: declares the global `Target` accessors used by initialization and other NVPTX registration code.
- Important symbols: `getTheNVPTXTarget32()` and `getTheNVPTXTarget64()`.
- Integration: minimal target-info header, intentionally decoupled from codegen internals.
- Study notes: this file follows the usual LLVM pattern where `TargetInfo` owns the stable global `Target` singletons.

## `sources/llvm-project/llvm/lib/Target/NVPTX/cl_common_defines.h`
- Purpose: shared OpenCL-style constants consumed by both kernel code and the NVPTX backend, especially image format, sampler encoding, and fence flags.
- Important symbols: channel-order enum values (`CLK_R`, `CLK_RGBA`, etc.), `clk_channel_type`, `clk_sampler_type`, and fence macros `CLK_LOCAL_MEM_FENCE` / `CLK_GLOBAL_MEM_FENCE`.
- Integration: acts like an ABI contract header. Numeric values and bit layouts must stay stable because generated code and runtime-facing kernel code both interpret them.
- Risks: behavior varies by `__NV_CL_C_VERSION` preprocessor gates, and the file uses global enums/macros without namespacing, so collisions are possible in mixed include environments.
- Study notes: sampler encoding is explicitly bitfield-based, with `__CLK_*_BASE`, `*_MASK`, and `*_BITS` constants documenting how address/filter/mip/normalization bits pack into a single value.

## `sources/llvm-project/llvm/lib/Target/PowerPC/AsmParser/CMakeLists.txt`
- Purpose: builds the `LLVMPowerPCAsmParser` component from `PPCAsmParser.cpp`.
- Important configuration: links `MC`, `MCParser`, `PowerPCDesc`, `PowerPCInfo`, and `Support`; adds the library to the `PowerPC` component.
- Integration: this is the integrated-assembler frontend for PowerPC textual assembly.
- Study notes: dependency on both `PowerPCDesc` and `PowerPCInfo` reflects the split between instruction descriptions/MC plumbing and bare target registration.

## `sources/llvm-project/llvm/lib/Target/PowerPC/AsmParser/PPCAsmParser.cpp`
- Purpose: parses PowerPC assembly syntax into `MCInst`s, including operands, relocation specifiers, directives, TLS call forms, D-form memory syntax, and many extended mnemonics.
- Important symbols: `PPCAsmParser`, `PPCOperand`, `EvaluateCRExpr`, `extractSpecifier`, `parseOperand`, `processInstruction`, `matchAndEmitInstruction`, and auto-generated `PPCGenAsmMatcher.inc`.
- Dependencies: MC parser infrastructure, PowerPC target streamer and MC expr types, generated register/matcher tables, and `PPCInstrInfo` for memri validation.
- Integration: this is the main assembler frontend. It normalizes syntax, lowers aliases like `SUBI` to real opcodes, rewrites rotate/mask mnemonics, parses target directives (`.machine`, `.abiversion`, `.localentry`, `.gnu_attribute`), and emits target-streamer callbacks.
- Risks: `CreateTokenWithStringCopy` carries an in-code FIXME noting incorrect ownership/deallocation for overallocated token storage. Parser logic is heavily feature- and mode-dependent, especially around BookE `dcbt`, TLS forms, register spellings, and context immediates.
- Study notes: operand kinds deliberately blur immediates and symbolic expressions so the matcher can accept relocatable forms. `EvaluateCRExpr` supports symbolic CR aliases (`lt`, `eq`, `cr0`…`cr7`) plus simple add/mul expressions, which is specific and non-general by design.

## `sources/llvm-project/llvm/lib/Target/PowerPC/CMakeLists.txt`
- Purpose: top-level PowerPC backend build script covering TableGen outputs, the main `PowerPCCodeGen` target, and subdirectories for parser/disassembler/MC/target-info.
- Important configuration: generates many backend tables (`PPCGenAsmMatcher.inc`, `PPCGenInstrInfo.inc`, `PPCGenGlobalISel.inc`, etc.) from `PPC.td`, defines `PowerPCCommonTableGen`, and links the codegen target against the expected LLVM codegen stack.
- Integration: this file expresses the backend’s internal layering and what is generated versus hand-written.
- Study notes: the presence of dedicated GlobalISel tablegen outputs alongside classic DAG ISel outputs shows the backend is maintaining both selection pipelines in parallel.

## `sources/llvm-project/llvm/lib/Target/PowerPC/Disassembler/CMakeLists.txt`
- Purpose: builds the `LLVMPowerPCDisassembler` component from `PPCDisassembler.cpp`.
- Important configuration: links `MCDisassembler`, `MC`, `PowerPCInfo`, and `Support`.
- Integration: this is the binary-to-`MCInst` half of the MC toolchain, complementing the asm parser and printer.
- Study notes: the disassembler does not need `PowerPCDesc` here because generated decode tables and info registration are enough.

## `sources/llvm-project/llvm/lib/Target/PowerPC/Disassembler/PPCDisassembler.cpp`
- Purpose: decodes PowerPC machine code bytes into `MCInst`s, handling endianness, prefixed 8-byte instructions, SPE variants, register classes, branch immediates, and specialized displacement encodings.
- Important symbols: `PPCDisassembler`, `getInstruction`, `decodeRegisterClass`, `Decode*RegisterClass` helpers, `decodeDisp*`, `decodeCRBitMOperand`, and generated `PPCGenDisassemblerTables.inc`.
- Dependencies: `PPCMCTargetDesc.h` register arrays/macros, `MCDecoder`, `MCDisassembler`, `MCDecoderOps`, and subtarget feature checks.
- Integration: `LLVMInitializePowerPCDisassembler` registers BE and LE creators for all four PowerPC targets. `getInstruction` chooses the correct decoder table based on prefix support and SPE support.
- Risks: decoder ordering matters: prefixed decode is tried first, then SPE, then generic 32-bit. Many helper functions assume exact encoding conventions, so table/encoding mismatches would surface as silent misdecodes rather than parser-like diagnostics.
- Study notes: prefixed instructions are reconstructed from two 32-bit words because the architectural prefix/base layout is semantically one 8-byte instruction even though memory layout is split.

## `sources/llvm-project/llvm/lib/Target/PowerPC/GISel/PPCCallLowering.cpp`
- Purpose: partial GlobalISel call-lowering implementation for PowerPC, currently covering returns and formal arguments more than outgoing calls.
- Important symbols: `OutgoingArgHandler`, `PPCCallLowering::lowerReturn`, `lowerFormalArguments`, `PPCIncomingValueHandler::assignValueToAddress`, and `getStackAddress`.
- Dependencies: GlobalISel `CallLowering`, PowerPC calling convention helpers (`RetCC_PPC`, `ccAssignFnForCall`), `MachineIRBuilder`, and frame-info/memoperand utilities.
- Integration: return values are assigned with `OutgoingValueAssigner`; incoming arguments use `IncomingValueAssigner` plus fixed-stack objects and loads when args arrive on the stack.
- Risks: outgoing stack passing is explicitly unimplemented (`assignValueToAddress` and `getStackAddress` `llvm_unreachable`), and `lowerCall` simply returns `false`, so call support is incomplete. `PPCIncomingValueHandler::StackUsed` is declared but not initialized here.
- Study notes: the code is clearly bootstrapping GlobalISel support around the simpler cases first; the actual lowering of call sites is the major missing piece.

## `sources/llvm-project/llvm/lib/Target/PowerPC/GISel/PPCCallLowering.h`
- Purpose: declares the PowerPC GlobalISel call-lowering classes.
- Important symbols: `PPCCallLowering`, abstract helper `PPCIncomingValueHandler`, and concrete `FormalArgHandler`.
- Integration: wraps target-specific behavior around LLVM’s generic `CallLowering` framework and isolates the “mark physical register live-in” policy.
- Risks: `StackUsed` is an exposed data member with no constructor initialization in this header, so consumers must be careful about initialization discipline in the implementation.
- Study notes: `PPCIncomingValueHandler` is structured for reuse beyond formal args, which suggests future expansion to call-result handling or other incoming-value contexts.

## `sources/llvm-project/llvm/lib/Target/PowerPC/GISel/PPCInstructionSelector.cpp`
- Purpose: PowerPC GlobalISel instruction selector, combining generated pattern matching with custom C++ selection for copies, loads/stores, conversions, zero-extend, constant materialization, and constant-pool addressing.
- Important symbols: `PPCInstructionSelector`, `selectImpl`, `selectCopy`, `selectLoadStoreOp`, `selectIntToFP`, `selectFPToInt`, `selectZExt`, `selectI64ImmDirect`, `selectI64Imm`, `selectConstantPool`.
- Dependencies: PowerPC subtarget/instr/register-bank info, `PPCGenGlobalISel.inc`, `MachineIRBuilder`, and `PPCFunctionInfo` for TOC-base tracking.
- Integration: generated matcher handles straightforward patterns; the manual switch in `select()` handles operations with ABI/subtarget-sensitive lowering. Constant-pool selection is explicitly tied to PPC64 little-endian TOC-based code models.
- Risks: support is intentionally narrow. Loads/stores only accept pointer type `p0:64`, constant-pool selection rejects 32-bit and big-endian, and 64-bit immediate materialization still lacks prefixed-instruction support.
- Study notes: the immediate materializer is the richest part here. It enumerates pattern families that fit into 1, 2, or 3 instructions and mirrors classic DAG selector logic rather than relying on generic legalization.

## `sources/llvm-project/llvm/lib/Target/PowerPC/GISel/PPCLegalizerInfo.cpp`
- Purpose: defines which generic GlobalISel operations/types are legal on PowerPC and how illegal ones should be mutated or lowered.
- Important symbols: `isRegisterType` predicate and the `PPCLegalizerInfo` constructor’s `getActionDefinitionsBuilder` chains for constants, extensions, integer/FP arithmetic, loads/stores, bitcasts, branches, intrinsics, and constant pools.
- Dependencies: GlobalISel legality DSL (`LegalizeActions`, `LegalizeMutations`, `LegalityPredicates`) and PowerPC subtarget context.
- Integration: this is the target legality contract consumed before instruction selection.
- Risks: the legality model is clearly PPC64-oriented: pointer type is fixed to `LLT::pointer(0, 64)` and only 32/64-bit scalar mem ops are declared. Unsupported operations will fall out quickly.
- Study notes: vector legality is narrow but explicit: legal fixed vectors are `v16i8`, `v8i16`, `v4i32`, `v2i64`, and `G_BITCAST` is broadly allowed then lowered.

## `sources/llvm-project/llvm/lib/Target/PowerPC/GISel/PPCLegalizerInfo.h`
- Purpose: declares the `PPCLegalizerInfo` class.
- Important symbols: the class itself and its constructor taking `const PPCSubtarget &`.
- Integration: tiny header that exposes the target legalizer to the rest of the PowerPC GlobalISel pipeline.
- Study notes: there is no extra API surface here; all policy lives in the constructor implementation.

## `sources/llvm-project/llvm/lib/Target/PowerPC/GISel/PPCRegisterBankInfo.cpp`
- Purpose: maps generic GlobalISel instructions and register classes onto PowerPC register banks, with special heuristics for FP/GPR/vector/CR placement.
- Important symbols: `getRegBankFromRegClass`, `getInstrMapping`, `hasFPConstraints`, `onlyUsesFP`, `onlyDefinesFP`, and the generated register-bank tables.
- Dependencies: generated `PPCGenRegisterBank.inc`, `PPCGenRegisterBankInfo.def`, generic machine-instr utilities, and target register info.
- Integration: this is the bank-selection policy between legalization and final selection. It chooses operand mappings for arithmetic, FP ops, loads/stores, casts, constants, and intrinsics.
- Risks: several areas are incomplete or heuristic-heavy. `isFPIntrinsic` is a TODO returning `false`; `G_INTRINSIC_W_SIDE_EFFECTS` builds an all-`nullptr` operand mapping placeholder; alternative mappings are unimplemented; `G_BITCAST` only distinguishes GPR vs vector banks, not FPR.
- Study notes: load/store bank choice uses dataflow heuristics, inspecting uses/defs to guess whether a memory op should land in FPRs. That is pragmatic but non-local, so it is worth tracing when studying unexpected bank assignments.

## `sources/llvm-project/llvm/lib/Target/PowerPC/GISel/PPCRegisterBankInfo.h`
- Purpose: declares the PowerPC register-bank model and helper APIs around generated bank metadata.
- Important symbols: `PPCGenRegisterBankInfo`, `PartialMappingIdx`, `getValueMapping`, `getCopyMapping`, and the final `PPCRegisterBankInfo` overrides.
- Integration: bridges TableGen-produced bank structures with handwritten mapping heuristics.
- Study notes: the private helpers around FP-constraint inference show that bank choice sometimes depends on recursive use/def inspection, not just operand type.

## `sources/llvm-project/llvm/lib/Target/PowerPC/GISel/PPCRegisterBanks.td`
- Purpose: TableGen source defining the GlobalISel register banks for PowerPC.
- Important symbols: `GPRRegBank`, `FPRRegBank`, `VECRegBank`, and `CRRegBank`.
- Integration: feeds `PPCGenRegisterBank.inc` and related generated bank metadata used by the register-bank info class.
- Risks: the bank-class coverage is intentionally sparse in `.td` form, with some extra class-to-bank mapping patched in C++ (`getRegBankFromRegClass`), so the authoritative picture is split between generated and handwritten code.
- Study notes: `FPRRegBank` is defined from `VSSRC`, which reflects PowerPC’s overlapping VSX/FPR register view rather than a simple scalar-FPR-only model.

## `sources/llvm-project/llvm/lib/Target/PowerPC/MCTargetDesc/CMakeLists.txt`
- Purpose: builds the `LLVMPowerPCDesc` MC/target-description component.
- Important configuration: sources include asm backend, inst printer, MC target desc, asm info, code emitter, predicates, ELF/XCOFF object writers, and ELF/XCOFF streamers; links `BinaryFormat`, `CodeGenTypes`, `MC`, `PowerPCInfo`, `Support`, `TargetParser`.
- Integration: this is the core MC layer supporting assembly, disassembly, printing, fixups, relocations, and object emission.
- Study notes: both ELF and XCOFF object emission live in the same component, which explains the large number of format-specific branches in the source files below.

## `sources/llvm-project/llvm/lib/Target/PowerPC/MCTargetDesc/PPCAsmBackend.cpp`
- Purpose: PowerPC MC assembler backend for fixup description, fixup application, relocation-forcing policy, nop emission, and object-writer selection for ELF/XCOFF.
- Important symbols: `adjustFixupValue`, `getFixupKindNumBytes`, `PPCAsmBackend`, `shouldForceRelocation`, `getFixupKindInfo`, `applyFixup`, `ELFPPCAsmBackend::getFixupKind`, and `createPPCAsmBackend`.
- Dependencies: PowerPC fixup enums, ELF/Mach-O/XCOFF symbol metadata, target triple, and object-writer factories.
- Integration: sits between encoded instructions and object emission. It decides how abstract fixups map into bitfields, when to emit relocations even for resolved expressions, and how to lay down nop padding.
- Risks: `applyFixup` ORs bytes into the existing encoding, so it assumes instruction fields are already zeroed where reloc bits go. The relocation-forcing logic is format-specific and subtle, especially around PPC64 local entry points and `@specifier` handling.
- Study notes: endianness affects fixup bit offsets, so the file carries separate `InfosBE`/`InfosLE` tables rather than trying to derive offsets algorithmically.

## `sources/llvm-project/llvm/lib/Target/PowerPC/MCTargetDesc/PPCELFObjectWriter.cpp`
- Purpose: maps PowerPC fixups and specifiers onto ELF relocation types and decides when relocations must stay symbol-based.
- Important symbols: `PPCELFObjectWriter`, `getRelocType`, `needsRelocateWithSymbol`, and `createPPCELFObjectWriter`.
- Dependencies: PowerPC fixup/specifier enums, ELF relocation constants, `MCValue`, `MCSymbolELF`, and `reportError`.
- Integration: this is the ELF-specific half of object emission, encoding the large relocation matrix for branches, half16 forms, DS/DQ forms, TLS/GOT/TOC variants, PC-relative 34-bit forms, and raw data relocations.
- Risks: the switch matrix is large and sparse; unsupported combinations report errors at assembly time. A lot of behavior is 64-bit-only or relies on PowerPC-specific ELF conventions such as repurposing DS relocations for aligned GOT offsets.
- Study notes: TLS specifiers proactively retag the referenced symbol as `STT_TLS`, which is easy to miss but important for correct ELF symbol semantics.

## `sources/llvm-project/llvm/lib/Target/PowerPC/MCTargetDesc/PPCELFStreamer.cpp`
- Purpose: custom `MCELFStreamer` that enforces prefixed-instruction alignment rules and emits helper labels/relocs for GOT-to-PC-relative link-time optimizations.
- Important symbols: `PPCELFStreamer`, `emitPrefixedInstruction`, `emitInstruction`, `emitLabel`, `emitGOTToPCRelReloc`, `emitGOTToPCRelLabel`, `isPartOfGOTToPCRelPair`, and `createPPCELFStreamer`.
- Dependencies: assembler/code-emitter infrastructure, PowerPC MC emitter predicates, ELF relocation constants, and source-location tracking.
- Integration: this hooks the emission path after assembly parsing/encoding but before final object writing. It can inject a nop via `emitCodeAlignment(Align(64), ..., 4)` so 8-byte prefixed instructions never straddle 64-byte boundaries.
- Risks: label handling tracks only the last emitted label, so correctness depends on the expected local emission pattern around aligned prefixed instructions. GOT-to-PCREL pair detection assumes the last operand is a symbol-ref expr with `S_PCREL_OPT`.
- Study notes: the special relocation sequence is intentionally split: the prefixed producer gets a label immediately after it, and the consumer gets a `.reloc label-8, R_PPC64_PCREL_OPT, .-(label-8)` entry.

## `sources/llvm-project/llvm/lib/Target/PowerPC/MCTargetDesc/PPCELFStreamer.h`
- Purpose: declares the custom ELF streamer and the GOT-to-PCREL pair helper.
- Important symbols: `PPCELFStreamer`, `isPartOfGOTToPCRelPair`, and `createPPCELFStreamer`.
- Integration: exposes the PowerPC-specific ELF streamer to target initialization code.
- Study notes: the header comments explain the `LastLabel` mechanism, which is central to keeping same-line labels attached to the real aligned instruction fragment rather than an inserted nop.

## `sources/llvm-project/llvm/lib/Target/PowerPC/MCTargetDesc/PPCFixupKinds.h`
- Purpose: defines the PowerPC target-specific fixup enum used throughout assembly encoding and relocation mapping.
- Important symbols: branch fixups (`fixup_ppc_br24`, `fixup_ppc_brcond14`, abs/notoc variants), half16/DS/DQ fixups, PCREL/IMM 32/34-bit fixups, and `fixup_ppc_nofixup`.
- Integration: shared contract across the assembler parser, MC code emitter/backend, and ELF/XCOFF object writers.
- Study notes: `fixup_ppc_nofixup` is intentionally “not a true fixup”; it is used to bind TLS-related semantic information without modifying instruction bits.

## `sources/llvm-project/llvm/lib/Target/PowerPC/MCTargetDesc/PPCInstPrinter.cpp`
- Purpose: prints `MCInst`s back to PowerPC assembly, including aliases, custom branch formatting, special relocation syntax, register naming policy, and several hand-printed extended mnemonics.
- Important symbols: command-line toggles `ppc-asm-full-reg-names`, `ppc-vsr-nums-as-vr`, `ppc-reg-with-percent-prefix`; `printInst`; `printOperand`; `printPredicateOperand`; memory/branch/TLS printers; and generated `PPCGenAsmWriter.inc`.
- Dependencies: PowerPC predicates/specifiers, MC asm info, instruction/register info, target triple, and alias writer tables.
- Integration: this is the textual-output half of the MC layer and must mirror parser expectations, especially for `dcbt`, `dcbf`, `slwi/srwi`, TLS calls, and the `R_PPC64_PCREL_OPT` sequence.
- Risks: several custom paths rely on strong type assumptions about expression operands. `printNegS32ImmOperand` does not negate immediate values despite its name, which is worth checking at call sites. AIX-specific and linker-optimization-specific printing adds format-dependent complexity.
- Study notes: `S_PCREL_OPT` deliberately prints as `"<<invalid>>"` in generic specifier tables, then this printer/streamer pair reconstruct the intended `.reloc` syntax manually.

## `sources/llvm-project/llvm/lib/Target/PowerPC/MCTargetDesc/PPCInstPrinter.h`
- Purpose: declares the PowerPC instruction printer and all target-specific operand-print helpers.
- Important symbols: `PPCInstPrinter`, `printInst`, `printOperand`, predicate/branch/memory/TLS helpers, and template immediate printers.
- Integration: pairs with the generated asm writer and the implementation’s hand-written special cases.
- Study notes: the public helper surface is broad because TableGen-generated printer code calls back into many named custom print methods.

## `sources/llvm-project/llvm/lib/Target/PowerPC/MCTargetDesc/PPCMCAsmInfo.cpp`
- Purpose: defines PowerPC ELF/XCOFF asm-info properties, specifier spellings, and constant/relocatable evaluation for `MCSpecifierExpr`.
- Important symbols: `elfAtSpecifiers`, `xcoffAtSpecifiers`, `evaluateAsInt64`, `PPC::evaluateAsConstant`, `evaluateAsRelocatable`, `PPCELFMCAsmInfo`, and `PPCXCOFFMCAsmInfo`.
- Dependencies: MC asm-info base classes, MC expr/value evaluation, target triple, and raw_ostream printing.
- Integration: this is where target-specific `@specifier` syntax becomes printable/evaluable MC behavior. It also sets many assembly defaults such as pointer size, endianness, comment syntax, exception style, and directive forms.
- Risks: constant folding for specifier expressions is intentionally limited; when signedness depends on instruction context and there is no assembler context, folding is disabled. XCOFF rejects little-endian targets outright with `report_fatal_error`.
- Study notes: `evaluateAsRelocatable` folds absolute expressions through selected specifiers like `@l`, `@ha`, `@higher`, etc., but otherwise preserves the specifier on the `MCValue` for later relocation selection.

## `sources/llvm-project/llvm/lib/Target/PowerPC/MCTargetDesc/PPCMCAsmInfo.h`
- Purpose: declares the PowerPC ELF/XCOFF asm-info classes and the target’s specifier enum/API.
- Important symbols: `PPCELFMCAsmInfo`, `PPCXCOFFMCAsmInfo`, `namespace PPC::Specifier`, `PPC::evaluateAsConstant`, `PPCMCExpr::Specifier`, and `getSpecifier(const MCSymbolRefExpr *)`.
- Integration: shared header tying together asm printing, parsing, relocation selection, and MC expr evaluation.
- Risks: the specifier enum is the canonical namespace for many ELF/XCOFF/TLS/TOC relocation flavors, so additions here ripple across parser, printer, object writer, and streamer code.
- Study notes: `S_PCREL_OPT` is part of the same enum even though it is not a normal textual relocation suffix; later code treats it as an internal marker for a synthesized `.reloc` optimization flow.
