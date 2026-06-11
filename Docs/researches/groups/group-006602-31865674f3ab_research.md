## `sources/llvm-project/llvm/lib/Target/VE/VEInstrVec.td`
- Purpose: main TableGen definition file for VE vector ISA coverage, including spill/restore pseudos, VM512 adaptation pseudos, core vector loads/stores/gathers/scatters, arithmetic/logical/FP/reduction/control instructions, and mask ops.
- Important symbols/configuration: `LDVMrii`/`STVMrii` and `LDVM512rii`/`STVM512rii` are spill/load pseudos; multiclasses like `VLDm`, `VSTm`, `VGTm`, `RVm`, `RVDIVm`, `RVMKm` generate large instruction families; flags such as `Uses = [VL]`, `VE_VLIndex`, `VE_VLInUse`, `VE_VLWithMask`, `isCodeGenOnly`, and `Constraints = "$vx = $base"` encode VL/masking semantics and update-in-place forms.
- Dependencies/integration: relies on base instruction classes like `RVM`, `RV`, `RR`, operand classes like `I64`, `V64`, `VM`, `VM512`, and custom encoding control bits (`cx`, `cx2`, `cs`, `cs2`, `vc`, `cy`, `cz`). It is the source for generated VE instruction enums, encodings, asm names, and pattern-visible instruction names consumed by C++ lowering and pattern files.
- Risks/study notes: heavy multiclass/meta-programming hides concrete opcode expansion; many `MnemonicAlias` definitions mean textual mnemonics do not map 1:1 to canonical instruction defs; VM512 support is partly pseudo/codegen-only, so follow-up study should trace how these pseudos are expanded in register/frame lowering.

## `sources/llvm-project/llvm/lib/Target/VE/VEMCInstLower.cpp`
- Purpose: lowers `MachineInstr` operands into `MCInst` operands for VE asm/object emission.
- Important symbols/configuration: `LowerSymbolOperand` wraps symbols in `MCSpecifierExpr` using `VE::Specifier` from `MachineOperand` target flags and conditionally adds offsets; `LowerOperand` handles register, immediates, globals, externals, JTIs, MBBs, etc.; `LowerVEMachineInstrToMCInst` copies opcode then appends valid lowered operands.
- Dependencies/integration: depends on `AsmPrinter`, `MCSymbolRefExpr`, `MCBinaryExpr`, `MCConstantExpr`, `MCSpecifierExpr`, and VE target flags. This is the bridge from MI-level VE codegen to MC-layer emission.
- Risks/study notes: unsupported operand kinds hard-fail via `report_fatal_error`; implicit registers and register masks are silently dropped; symbol-offset logic explicitly skips JTI/MBB offsets, so relocation behavior is centralized here.

## `sources/llvm-project/llvm/lib/Target/VE/VEMachineFunctionInfo.cpp`
- Purpose: out-of-line implementation for VE per-function machine info anchor and cloning.
- Important symbols/configuration: `anchor()` provides a vtable anchor; `clone` delegates to `DestMF.cloneInfo<VEMachineFunctionInfo>(*this)`.
- Dependencies/integration: paired with `VEMachineFunctionInfo.h`; used by `VETargetMachine::createMachineFunctionInfo`.
- Risks/study notes: no custom deep-copy logic beyond `cloneInfo`, so any future pointer-owning fields would need explicit audit.

## `sources/llvm-project/llvm/lib/Target/VE/VEMachineFunctionInfo.h`
- Purpose: declares VE-specific `MachineFunctionInfo` state.
- Important symbols/configuration: fields are `GlobalBaseReg`, `VarArgsFrameOffset`, and `IsLeafProc`; exposes getters/setters plus `clone`; constructors initialize varargs offset to `0` and leaf flag to `false`.
- Dependencies/integration: included by target-machine creation and any VE passes needing per-function ABI/codegen state.
- Risks/study notes: `GlobalBaseReg` is default-initialized only via `Register`’s default state; this header shows the data model but not where fields are populated, so downstream users must be checked before changing semantics.

## `sources/llvm-project/llvm/lib/Target/VE/VERegisterInfo.cpp`
- Purpose: implements VE register policy and frame-index elimination, including custom expansion of wide pseudo loads/stores.
- Important symbols/configuration: reserves architectural registers (`SX8`-`SX17`, `VM0`, `VMP0`); calling-convention masks switch on `CallingConv::PreserveAll`; `offsetToDisp` handles odd operand layouts; nested `EliminateFrameIndex` helper expands `STQrii`/`LDQrii`, `STVM*`/`LDVM*` pseudos, and materializes large stack offsets with `LEAzii` + `ANDrm` + `LEASLrri`.
- Dependencies/integration: depends on `VESubtarget`, `VEFrameLowering`, generated register info, and VE instruction opcodes/subregister indices. This file is the concrete consumer of pseudo defs from `VEInstrVec.td`.
- Risks/study notes: several paths hardcode scratch regs (`SX13` for address materialization, `SX16` for VM spill temps) with FIXME comments instead of scavenging; pseudo expansion mutates the original `MachineInstr` in place and inserts surrounding instructions, so liveness/kill handling is subtle, especially for `VM512` super/subregister kills.

## `sources/llvm-project/llvm/lib/Target/VE/VERegisterInfo.h`
- Purpose: declares VE `TargetRegisterInfo` overrides.
- Important symbols/configuration: exposes callee-saved masks, reserved regs, pointer reg class, frame-index elimination, and frame register query; generated base class is `VEGenRegisterInfo`.
- Dependencies/integration: included by VE instruction/subtarget code; implementation lives in `VERegisterInfo.cpp`.
- Risks/study notes: interface is small, so most target-specific complexity is hidden in the implementation file.

## `sources/llvm-project/llvm/lib/Target/VE/VERegisterInfo.td`
- Purpose: TableGen source for VE register definitions, subregister structure, aliases, and register classes.
- Important symbols/configuration: defines scalar regs (`SW*`, `SF*`, `SX*`), 128-bit paired regs (`Q*`), vector regs (`V*`, `VIX`), mask regs (`VM*`, `VMP*`), and subreg indices like `sub_even`, `sub_odd`, `sub_vm_even`, `sub_vm_odd`; special alt names include `sl`, `fp`, `lr`, `sp`, `tp`, `got`, `plt`.
- Dependencies/integration: feeds generated register enums/classes used by `VERegisterInfo.cpp`, instruction defs, and DWARF mappings. `VM512` is modeled as paired `VM` registers through `VMP*`.
- Risks/study notes: comments expose intentional aliasing hacks, notably `SF#I` aliased to `SW#I` “temporary to avoid register allocation problem”; register allocation order is explicitly encoded in class definitions and matters for ABI-sensitive behavior.

## `sources/llvm-project/llvm/lib/Target/VE/VESelectionDAGInfo.cpp`
- Purpose: implements VE-specific SelectionDAG target-info naming and verification hooks.
- Important symbols/configuration: constructor wires generated SDNode metadata via `VEGenSDNodeInfo`; `getTargetNodeName` names `VEISD::GLOBAL_BASE_REG` and `VEISD::LEGALAVL`; `verifyTargetNode` special-cases `VEISD::GETSTACKTOP`.
- Dependencies/integration: pairs with `VESelectionDAGInfo.h`; instantiated from `VESubtarget`.
- Risks/study notes: `GETSTACKTOP` bypasses generic verification because result typing differs from the generator’s expectation, which is a good indicator that VE carries nonstandard target nodes needing care in DAG debugging.

## `sources/llvm-project/llvm/lib/Target/VE/VESelectionDAGInfo.h`
- Purpose: declares VE-specific target DAG node namespace and DAG-info class.
- Important symbols/configuration: `VEISD::NodeType` adds `GLOBAL_BASE_REG` and `LEGALAVL` after generated opcodes; `LEGALAVL` documents VE’s distinction between raw VP EVL and VE-legal VL semantics in bytes/packed lanes.
- Dependencies/integration: used by DAG lowering/legalization code and target-node verification.
- Risks/study notes: the comment on `LEGALAVL` is important for understanding later VVP legalization code; this header only names a subset of VEISD nodes visible here.

## `sources/llvm-project/llvm/lib/Target/VE/VESubtarget.cpp`
- Purpose: initializes VE subtarget state and exposes subtarget services.
- Important symbols/configuration: `initializeSubtargetDependencies` defaults `EnableVPU = false`, normalizes empty CPU to `"generic"`, and calls generated `ParseSubtargetFeatures`; constructor builds `InstrInfo`, `TLInfo`, `FrameLowering`, and `TSInfo`; `getAdjustedFrameSize` adds RSA size and stack alignment; machine scheduler is enabled.
- Dependencies/integration: depends on generated subtarget info, `VESelectionDAGInfo`, `VEFrameLowering`, and `VETargetLowering`; owned by `VETargetMachine`.
- Risks/study notes: VPU/vector support is feature-gated and off by default here; frame-size adjustment bakes in ABI knowledge via `getRsaSize()` from the header.

## `sources/llvm-project/llvm/lib/Target/VE/VESubtarget.h`
- Purpose: declares VE subtarget state, feature bits, and accessors for major backend components.
- Important symbols/configuration: stores `EnableVPU`, `InstrInfo`, `TLInfo`, `TSInfo`, `FrameLowering`, `TargetTriple`; exposes `getAdjustedFrameSize`, `getRsaSize()` returning `176`, and `isTargetLinux()`.
- Dependencies/integration: central per-target-machine bundle consumed across VE codegen.
- Risks/study notes: only one feature field is visible here, so more detailed feature modeling is likely generated; `getRsaSize()` is hardcoded and should be treated as ABI policy, not an arbitrary constant.

## `sources/llvm-project/llvm/lib/Target/VE/VETargetMachine.cpp`
- Purpose: registers the VE target, configures object-file lowering and pass pipeline, and creates per-function info/TTI.
- Important symbols/configuration: `LLVMInitializeVETarget` registers target machine plus asm-printer and DAG isel passes; default relocation model is `Static`; custom `VEELFTargetObjectFile` calls `InitializeELF`; `VEPassConfig` adds atomic expansion, VE DAG isel, and a late `LVLGen` pre-emit pass.
- Dependencies/integration: ties together `VEMachineFunctionInfo`, `VETargetTransformInfo`, subtarget, pass registry, and ELF object lowering.
- Risks/study notes: `isMachineVerifierClean()` is false in the header, so pipeline/debugging may tolerate known verifier issues; `LVLGen` placement after scheduling/RA is explicitly required.

## `sources/llvm-project/llvm/lib/Target/VE/VETargetMachine.h`
- Purpose: declares the VE `TargetMachine`.
- Important symbols/configuration: owns `TLOF`, a single `VESubtarget`, and `StrList`; overrides pass-config creation, object-file lowering, per-function-info creation, TTI creation, verifier-clean flag, and SjLj data size (`64`).
- Dependencies/integration: entry point object for VE backend registration and pass construction.
- Risks/study notes: `getSubtargetImpl(const Function&)` always returns the same `Subtarget`, so there is no per-function subtarget variation in this subset.

## `sources/llvm-project/llvm/lib/Target/VE/VETargetTransformInfo.h`
- Purpose: VE-specific TTI implementation for vector legality, register widths/counts, reduction support, and misc cost/transform policy.
- Important symbols/configuration: helper predicates `getVectorElementType`, `getLaneType`, `isVectorLaneType`; `VETTIImpl` reports scalar register width `64`, but vector register counts/widths as `0` with TODOs; masked load/store/gather/scatter legality depends on supported lane types; supported reductions are limited to add/and/or/xor/smax; relative lookup tables are disabled.
- Dependencies/integration: constructed by `VETargetMachine::getTargetTransformInfo`; consults `VESubtarget` and `VETargetLowering`.
- Risks/study notes: multiple TODOs indicate vector TTI intentionally underreports hardware vector capability until vector isel is “stable”; this can materially affect mid-end vectorization decisions.

## `sources/llvm-project/llvm/lib/Target/VE/VVPISelLowering.cpp`
- Purpose: lowers generic/VP vector DAG nodes into VE’s intermediate `VVP_*` nodes and legalizes packed-vector and AVL semantics.
- Important symbols/configuration: `lowerToVVP` maps generic or VP ops to VEISD VVP opcodes, synthesizing default mask/AVL when absent; `lowerVVP_LOAD_STORE` and `lowerVVP_GATHER_SCATTER` build explicit mask/AVL/pointer-stride forms; `splitVectorOp`, `splitPackedLoadStore`, and `legalizePackedAVL` handle dense packed vectors (`v512*`) by splitting into 256-lane halves or annotating AVL via `LEGALAVL`.
- Dependencies/integration: depends on `VECustomDAG`, `VESelectionDAGInfo`, and numerous helper queries from `VETargetLowering` such as `getVVPOpcode`, `getIdiomaticVectorType`, `getTypePacking`, `supportsPackedMode`, `getAnnotatedNodeAVL`.
- Risks/study notes: many code paths assume mask/AVL conventions are already normalized; several TODOs remain, including lower-AVL inference from mask and odd/even splitting; packed-mode legalization is central to understanding why TableGen exposes both 256-lane and 512-lane instruction families.

## `sources/llvm-project/llvm/lib/Target/VE/VVPInstrInfo.td`
- Purpose: defines the VVP SDNode layer used between generic LLVM vector DAG nodes and concrete VE instructions.
- Important symbols/configuration: SDTypeProfiles cover load/store/gather/scatter, unary/binary/ternary FP/int ops, select, setcc, and reductions; helper patfrags `vvp_commutative` and `vvp_fma_commutative` normalize operand order; declared nodes include `vvp_add`, `vvp_load`, `vvp_ffma`, `vvp_reduce_*`, `vvp_select`, `vvp_setcc`.
- Dependencies/integration: consumed by pattern files like `VVPInstrPatternsVec.td` and by C++ lowering/legalization that emits `VEISD::VVP_*` nodes.
- Risks/study notes: this layer is not the final machine instruction set; it is a target-specific legalized vector IR, so understanding it is key before studying pattern selection.

## `sources/llvm-project/llvm/lib/Target/VE/VVPInstrPatternsVec.td`
- Purpose: maps `VVP_*` SDNodes onto concrete VE vector instructions and idioms.
- Important symbols/configuration: multiclasses cover vector loads/stores/gather/scatter, binary/ternary ops, merge/select, setcc, and integer reductions; patterns use true-mask folding, passthru via `_v` forms, broadcast matching via `any_broadcast`, and explicit gather-address synthesis for masked loads using `VADDUL` + `VMULUL` + `VSEQ`.
- Dependencies/integration: bridges `VVPInstrInfo.td` nodes to instruction defs from `VEInstrVec.td`.
- Risks/study notes: masked load lowering is not a direct masked-load opcode for all cases; it may synthesize gather-based forms. Also, separate short/long and packed/unpacked multiclasses make lane-width semantics easy to misread.

## `sources/llvm-project/llvm/lib/Target/VE/VVPNodes.def`
- Purpose: macro list defining the catalog and properties of VE `VVP_*` nodes.
- Important symbols/configuration: maps VP opcodes to VVP opcodes (`HANDLE_VP_TO_VVP`), registers packed-capable ops (`REGISTER_PACKED`), and identifies scalar reductions via `HANDLE_VVP_REDUCE_TO_SCALAR`; covers loads/stores, gathers/scatters, int/FP arithmetic, reductions, `SETCC`, and `SELECT`.
- Dependencies/integration: designed for repeated inclusion under different macro definitions to generate enums, mapping tables, and helper logic elsewhere.
- Risks/study notes: this file is declarative infrastructure, not code by itself; packed support is explicit per-op, which matters when tracing legalization decisions in `VVPISelLowering.cpp`.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/AsmParser/CMakeLists.txt`
- Purpose: builds the `LLVMWebAssemblyAsmParser` component.
- Important symbols/configuration: sources are `WebAssemblyAsmParser.cpp` and `WebAssemblyAsmTypeCheck.cpp`; links against `MC`, `MCParser`, `TargetParser`, `WebAssemblyDesc`, `WebAssemblyInfo`, and `CodeGenTypes`.
- Dependencies/integration: added to the `WebAssembly` LLVM component group.
- Risks/study notes: this is purely build wiring; useful for locating ownership of assembler parsing vs. disassembly/codegen.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/AsmParser/WebAssemblyAsmParser.cpp`
- Purpose: full WebAssembly target asm parser, translating textual `.s` into `MCInst`s while also managing wasm-specific directive semantics and structured-control parsing.
- Important symbols/configuration: `WebAssemblyOperand` models token/int/float/symbol/branch-list/catch-list/type-list operands; `WebAssemblyAsmParser` maintains a parser-state machine (`FileStart` ... `DataSection`) plus a nesting stack for `block/loop/if/try/...`; directive handlers implement `.globaltype`, `.tabletype`, `.functype`, `.local`, import/export directives, tag types, and data directives.
- Dependencies/integration: depends on `WebAssemblyAsmTypeCheck`, wasm MC asm info/streamer/types, generated asm matcher, and `MCSymbolWasm`; `matchAndEmitInstruction` runs matcher, patches default alignment and wasm64 opcodes, optionally type-checks, then emits.
- Risks/study notes: the parser is doing more than syntax, including binary-format ordering constraints and structured-control validation; instruction names with `/` need custom reconstruction; feature implications are normalized manually (`bulk-memory => bulk-memory-opt`, `reference-types => call-indirect-overlong`); `getMnemonic` later uses a linear search in generated tables.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/AsmParser/WebAssemblyAsmTypeCheck.cpp`
- Purpose: stack-machine type checker for WebAssembly assembly parsing.
- Important symbols/configuration: maintains a value `Stack`, `BlockInfoStack`, `LocalTypes`, and `LastSig`; uses variant-based `StackType` (`wasm::ValType`, `Ref`, `Any`, `Polymorphic`) to model exact, reference, wildcard, and unreachable-stack states; `typeCheck` contains opcode-specific rules for locals/globals/tables/memory/control flow/calls/throws/select plus a fallback that derives stack effects from the register-form instruction descriptor.
- Dependencies/integration: invoked from the asm parser unless `MCNoTypeCheck` or inline asm disables it; uses wasm symbol metadata (`MCSymbolWasm`) and helper APIs like `WebAssembly::getRegisterOpcode`.
- Risks/study notes: correctness depends on symbol metadata from directives (`.functype`, `.globaltype`, `.tabletype`, `.tagtype`); control-flow checking is nontrivial, especially `try_table`, polymorphic stacks, and exact-match behavior at block/function ends.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/AsmParser/WebAssemblyAsmTypeCheck.h`
- Purpose: declares the wasm asm type-checker API and its internal state model.
- Important symbols/configuration: defines `StackType` as a `std::variant`, `BlockInfo` with signature/stack-start/loop flag, and public entry points `funcDecl`, `localDecl`, `setLastSig`, `endOfFunction`, `typeCheck`, and `clear`.
- Dependencies/integration: used only by the assembler parser in this subset.
- Risks/study notes: header exposes the checker’s conceptual model clearly; exact matching is documented as not fully block-level precise yet, which matches comments in the implementation.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/CMakeLists.txt`
- Purpose: top-level build file for the WebAssembly backend.
- Important symbols/configuration: defines `WebAssembly` component group; runs extensive TableGen steps for asm matcher/writer, DAG isel, disassembler, fast isel, MC emitter, register bank/info, SD nodes, subtarget, and GlobalISel combiners; builds `WebAssemblyCodeGen` from a large source list; adds `AsmParser`, `Disassembler`, `MCTargetDesc`, `TargetInfo`, and `Utils` subdirectories.
- Dependencies/integration: this is the assembly point for the whole backend and its generated artifacts.
- Risks/study notes: useful as an index of major backend subsystems; generated includes used by the asm parser and type checker come from here.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/Disassembler/CMakeLists.txt`
- Purpose: builds the `LLVMWebAssemblyDisassembler` component.
- Important symbols/configuration: single source `WebAssemblyDisassembler.cpp`; links `MC`, `MCDisassembler`, `CodeGenTypes`, `WebAssemblyDesc`, and `WebAssemblyInfo`.
- Dependencies/integration: attached to the `WebAssembly` component group alongside the asm parser.
- Risks/study notes: minimal build-only file; mainly useful for scoping which target-side MC tools exist in this subset.
