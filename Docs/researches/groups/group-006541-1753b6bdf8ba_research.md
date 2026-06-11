## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXAsmPrinter.cpp`
- Purpose: final NVPTX backend emission layer from `MachineFunction`/`MachineInstr` to PTX text. It prints headers, declarations, globals, function signatures, virtual register declarations, inline asm, debug directives, aliases, and aggregate initializers.
- Important symbols/configuration: `emitInstruction`, `lowerToMCInst`, `lowerOperand`, `encodeVirtualRegister`, `emitFunctionEntryLabel`, `emitGlobals`, `printModuleLevelGV`, `emitFunctionParamList`, `lowerConstantForGV`, `AggBuffer`, `emitKernelFunctionDirectives`, `emitInlineAsm`. `DEPOTNAME` (`__local_depot`) is the synthetic per-function local stack object name.
- Dependencies: tightly coupled to `NVPTXAsmPrinter.h`, `NVPTXDwarfDebug`, `NVPTXSubtarget`, `NVPTXTargetMachine`, `NVPTXInstPrinter`, NVVM property helpers (`getReqNTID`, `getMaxNTID`, `getClusterDim`, etc.), and LLVM `AsmPrinter`/MC/DWARF infrastructure.
- Integration role: consumes machine IR after instruction selection/lowering, enforces PTX syntax restrictions, emits PTX-specific linkage/address-space directives, and bridges LLVM debug info into PTX `.loc`/DWARF behavior.
- Risks: many fatal-error paths encode PTX feature gates and unsupported constructs (`.alias` versioning, managed globals, circular global dependencies, unsupported constant expressions, unsupported initializers, bad register classes/address spaces). Output correctness depends on exact agreement with `NVPTXInstPrinter::printRegName` and PTX ISA feature checks.
- Study notes: global emission is def-use ordered because `ptxas` rejects forward global references; shared globals can be demoted into per-function declarations; aggregate initialization has complex pointer/symbol handling with `generic(...)` and PTX `mask()` forms; inline asm gets per-line `.loc` emission only for PTX-looking instruction lines.

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXAsmPrinter.h`
- Purpose: declaration of the NVPTX-specific `AsmPrinter` subclass and its helper `AggBuffer`.
- Important symbols/configuration: `NVPTXAsmPrinter`, `AggBuffer`, `VRegMapping`, `localDecls`, `EmitGeneric`, overrides for `emitStartOfAsmFile`, `emitFunctionEntryLabel`, `emitInlineAsm`, `PrintAsmOperand`, `PrintAsmMemoryOperand`, `createDwarfDebug`, `runOnMachineFunction`.
- Dependencies: includes NVPTX target headers, LLVM codegen/IR/MC interfaces, and exposes linkage with `NVPTXTargetStreamer` plus `DwarfDebug`.
- Integration role: defines the printer API used by pass registration and the rest of the backend; `EmitGeneric` captures CUDA-vs-OpenCL style generic-pointer emission policy at construction time.
- Risks: state is partly module-global (`GlobalsEmitted`, `localDecls`) and partly per-function (`MRI`, `VRegMapping`), so lifecycle assumptions matter. `emitGlobalVariable` is intentionally a no-op because NVPTX emits globals earlier than generic `AsmPrinter`.
- Study notes: `AggBuffer` documents the backend’s aggregate-initializer strategy well; header comments also explain why NVPTX bypasses normal `MCAsmStreamer` style output.

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXAssignValidGlobalNames.cpp`
- Purpose: module pass that sanitizes names of certain globals/functions so illegal PTX identifier characters never reach MC/`ptxas`.
- Important symbols/configuration: `NVPTXAssignValidGlobalNames`, `runOnModule`, `createNVPTXAssignValidGlobalNamesPass`, use of `NVPTX::getValidPTXIdentifier`.
- Dependencies: LLVM `ModulePass`, `Function`, `GlobalVariable`, and NVPTX utility naming helper.
- Integration role: early cleanup pass protecting downstream assembly emission from backend/assembler naming mismatches.
- Risks: only renames local-linkage functions and globals, plus externally linked shared globals; externally linked non-shared symbols are intentionally left untouched, so illegal names there must be handled elsewhere.
- Study notes: the pass always returns `true`; renaming may trigger LLVM’s automatic collision suffixing, so stable output names are not guaranteed if sanitized names collide.

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXAtomicLower.cpp`
- Purpose: lowers `AtomicRMWInst` operations on local-memory pointers into simple non-atomic IR sequences.
- Important symbols/configuration: `NVPTXAtomicLower`, `runOnFunction`, `lowerAtomicRMWInst`, filter on `ADDRESS_SPACE_LOCAL`.
- Dependencies: LLVM `FunctionPass`, IR instruction iteration, `LowerAtomic.h`, and NVPTX address-space constants.
- Integration role: compensates for NVPTX local-memory atomic limitations before later backend stages.
- Risks: only handles `AtomicRMWInst`, not other atomic forms; correctness assumes local-memory atomics need no true atomic semantics in this backend context.
- Study notes: the implementation is intentionally tiny and preserves CFG; behavior is entirely delegated to generic LLVM atomic lowering once the address-space filter matches.

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXAtomicLower.h`
- Purpose: forward declaration header for constructing the NVPTX local-atomic lowering pass.
- Important symbols/configuration: `createNVPTXAtomicLowerPass`.
- Dependencies: only `FunctionPass` forward declaration.
- Integration role: pass registration/use point for the legacy pass pipeline.
- Risks: none in the header itself; all semantics live in the `.cpp`.
- Study notes: minimal ABI surface, typical of LLVM legacy pass factory headers.

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXCtorDtorLowering.cpp`
- Purpose: lowers `llvm.global_ctors` / `llvm.global_dtors` into NVPTX-compatible globals plus optional init/fini kernels because NVPTX lacks normal ELF-style section semantics.
- Important symbols/configuration: `GlobalStr` (`-nvptx-lower-global-ctor-dtor-id`), `CreateKernels` (`-nvptx-emit-init-fini-kernel`), `createInitOrFiniKernelFunction`, `createInitOrFiniCalls`, `createInitOrFiniGlobals`, `lowerCtorsAndDtors`, `NVPTXCtorDtorLoweringLegacy`, `NVPTXCtorDtorLoweringPass`.
- Dependencies: NVPTX address-space constants, NVVM attributes, LLVM IRBuilder/module utilities, MD5 for semi-unique names, pass manager support.
- Integration role: rewrites ctor/dtor metadata into explicit runtime-visible globals (`__init_array_*`, `__fini_array_*`) and synthetic PTX kernels `nvptx$device$init` / `nvptx$device$fini`.
- Risks: kernel creation is skipped if names already exist; hashing uses source filename unless overridden; destructor traversal is reversed manually; comments note section names are mostly documentary because NVIDIA tooling ignores them.
- Study notes: created globals live in global address space and are appended to `llvm.used`; kernel attrs force single-thread-style launch geometry via `MaxClusterRank=1`, `MaxNTID=1`, and PTX kernel calling convention.

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXCtorDtorLowering.h`
- Purpose: declaration of the new-pass-manager entry point for ctor/dtor lowering.
- Important symbols/configuration: `NVPTXCtorDtorLoweringPass::run`.
- Dependencies: `llvm/IR/PassManager.h`, forward declarations for `Module`.
- Integration role: exposes the modern pass form parallel to the legacy factory in the `.cpp`.
- Risks: none in the header itself.
- Study notes: comment explicitly defines the pass contract as lowering global ctors/dtors to special kernels.

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXDwarfDebug.cpp`
- Purpose: NVPTX-specific DWARF/debug-line customization, especially PTX enhanced lineinfo and cuda-gdb compatibility.
- Important symbols/configuration: hidden flag `-line-info-inlined-at`, constructor settings (`inline strings`, `no ranges`, `sections as references`, DWARF v2, no accel tables), `isEnhancedLineinfo`, `recordTargetSourceLine`, `initializeTargetDebugInfo`, `shouldAttachCompileUnitRanges`, `shouldResetBaseAddress`, `adjustExpressionForTarget`, `addTargetVariableAttributes`.
- Dependencies: base `DwarfDebug`, `NVPTXSubtarget`, MC streamer/context, debug metadata classes, NVPTX DWARF address-space constants.
- Integration role: called by `NVPTXAsmPrinter::createDwarfDebug`; emits PTX `.loc` directives, including `inlined_at`/`function_name` extensions when PTX ISA and emission mode allow.
- Risks: behavior depends on `tuneForGDB()`, PTX version >= 7.2 for enhanced lineinfo, and exact debug emission kind. Address-class extraction mutates DI expressions only for cuda-gdb mode.
- Study notes: the `EmittedInlinedAtLocs` cache prevents repeated parent-chain `.loc` emission; the file comments explain the mapping from PTX enhanced lineinfo to conceptual DWARF inline-context encoding.

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXDwarfDebug.h`
- Purpose: declaration of the NVPTX `DwarfDebug` subclass.
- Important symbols/configuration: `NVPTXDwarfDebug`, `EmittedInlinedAtLocs`, overrides for `initializeTargetDebugInfo`, `recordTargetSourceLine`, `shouldAttachCompileUnitRanges`, `shouldResetBaseAddress`, `adjustExpressionForTarget`, `addTargetVariableAttributes`, `shouldEmitDwarfPubSections`.
- Dependencies: `DwarfCompileUnit`, `DenseSet`, debug metadata types via inherited API.
- Integration role: backend-specific debug policy object returned by the asm printer.
- Risks: semantics depend on consumers honoring the overridden DWARF policies; pub sections are unconditionally disabled.
- Study notes: header-level documentation is a compact map of the PTX debug customizations: DWARF v2 defaults, address classes, range/base-address handling, and enhanced `.loc`.

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXForwardParams.cpp`
- Purpose: machine-function pass that removes unnecessary local-memory parameter moves for device functions when parameters are only read through simple loads.
- Important symbols/configuration: `traverseMoveUse`, `eliminateMove`, `forwardDeviceParams`, `NVPTXForwardParamsPass`. Key opcodes: `MOV32_PARAM`, `MOV64_PARAM`, `LD_*`, `LDV_*`, `cvta_local*`, `cvta_to_local*`.
- Dependencies: `MachineFunctionPass`, `MachineRegisterInfo`, NVPTX opcode namespace.
- Integration role: post-isel cleanup that converts pessimistic “move param to local” lowering into direct `.param` loads by retargeting load operands to the parameter symbol and `DeviceParam` address space.
- Risks: logic is deliberately conservative; any non-load use aborts elimination. It hardcodes operand indices (`LDInstBasePtrOpIdx = 6`, `LDInstAddrSpaceOpIdx = 2`), so instruction format changes would silently break it.
- Study notes: only device-parameter move patterns are optimized; the pass erases both the move and any traversed `cvta_local` conversion chain once all uses are safe.

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXFrameLowering.cpp`
- Purpose: implements stack/frame lowering for NVPTX’s local-memory “depot” model rather than a conventional call stack.
- Important symbols/configuration: constructor chooses `StackGrowsUp`, `hasFPImpl` always true, `emitPrologue`, `getFrameIndexReference`, `eliminateCallFramePseudoInstr`, `getDwarfFrameBase`.
- Dependencies: `NVPTXRegisterInfo`, `NVPTXSubtarget`, `NVPTXTargetMachine`, machine frame/instr builders.
- Integration role: creates `%SP`/`%SPL` setup from the synthetic local depot object when stack objects exist, and maps frame indices relative to `NVPTX::VRDepot`.
- Risks: prologue asserts no shrink-wrapping support; frame setup is emitted only if stack objects exist and only if the relevant frame registers are used.
- Study notes: the prologue emits `MOV_DEPOT_ADDR[_64]` plus `cvta.local[_64]`; epilogue is empty because storage is modeled as a function-local PTX object rather than dynamically adjusted stack state.

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXFrameLowering.h`
- Purpose: declaration of the NVPTX frame-lowering class.
- Important symbols/configuration: overrides for prologue/epilogue, frame-index reference, call-frame pseudo elimination, DWARF frame base, `hasFPImpl`.
- Dependencies: LLVM `TargetFrameLowering`.
- Integration role: target hook surface used by codegen and debug info layers.
- Risks: none in the declaration itself.
- Study notes: compact header; notable semantic clue is that NVPTX still reports a frame pointer even with unconventional stack handling.

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXGenericToNVVM.cpp`
- Purpose: rewrites generic-address-space globals into explicit NVVM/NVPTX global-address-space globals and repairs their uses.
- Important symbols/configuration: `GenericToNVVM::runOnModule`, `GVMap`, `ConstantToValueMap`, `remapConstant`, `remapConstantVectorOrConstantAggregate`, `remapConstantExpr`, legacy/new PM pass wrappers.
- Dependencies: NVPTX base info and opaque-type helpers, LLVM IRBuilder, constant/value mapping, constant folding.
- Integration role: canonicalization pass before backend lowering so module-scope globals do not remain in generic address space.
- Risks: only clones globals in generic address space that are non-opaque and not `llvm.*`; constant-expression support is selective and `llvm_unreachable` on unsupported forms. Function bodies may gain new instructions in entry blocks due to constant rematerialization.
- Study notes: instruction operands using remapped globals become `addrspacecast` back to generic for IR correctness, while remaining initializer uses are rewritten with plain pointer casts because initializers cannot use `cvta`.

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXIRPeephole.cpp`
- Purpose: late IR peephole pass implementing FMA formation for float/double arithmetic under `allow-contract`.
- Important symbols/configuration: `tryFoldBinaryFMul`, `foldFMA`, `NVPTXIRPeephole`, `NVPTXIRPeepholePass`. Patterns cover `fadd/fsub` with one-use `fmul` operands and construct `llvm.fma`.
- Dependencies: LLVM IR instructions, `IRBuilder`, `Intrinsic::fma`, fast-math flag APIs.
- Integration role: runs just before instruction selection to expose target-friendly FMA forms without requiring earlier generic combines.
- Risks: only folds when `fmul` is single-use and has allow-contract; only float/double are handled; transformed flags are merged via a custom intersection/union combination that should be reviewed if FMF semantics change.
- Study notes: `fsub` cases create explicit `fneg` to preserve the correct algebraic form; the pass preserves CFG analyses in new PM mode.

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXISelDAGToDAG.cpp`
- Purpose: core DAG-to-DAG instruction selector for NVPTX, handling custom memory ops, atomics/fences, address-space casts, vector packing/unpacking, PTX-specific intrinsics, jump tables, and several backend-specific combines.
- Important symbols/configuration: `Select`, `tryLoad/tryStore/tryLoadVector/tryStoreVector/tryLDU/tryLDG`, `tryIntrinsicChain`, `tryIntrinsicVoid`, `SelectAddrSpaceCast`, `tryBFE`, `tryBF16ArithToFMA`, `insertMemoryInstructionFence`, `getOperationOrderings`, `getFenceOp`, `selectAtomicSwap128`, `selectBR_JT`, `NVPTXScopes`. Hidden flags: `-nvptx-rsqrt-approx-opt`, `-nvptx-mad-wide-opt`.
- Dependencies: `NVPTXISelDAGToDAG.h`, `NVPTXSubtarget`, `NVPTXTargetLowering`, NVVM/NVPTX intrinsics, LLVM SelectionDAG, syncscope/atomic ordering support, jump table info.
- Integration role: turns legalized generic DAG nodes and NVPTXISD nodes into concrete NVPTX machine nodes, while also enforcing PTX ISA feature/version rules and memory-model lowering strategy.
- Risks: many fatal-error conditions document unsupported memory-ordering/scope combinations, unsupported address-space casts, unsupported cluster/shared32 modes, and unsupported tcgen instructions on subtargets. Some logic is intentionally temporary or workaround-based (`EnableMADWide` comment).
- Study notes: memory-order lowering is a major part of this file and encodes PTX-specific semantics for volatile, relaxed, seq_cst, MMIO, and scope resolution; address selection normalizes `[base + 32-bit signed offset]`; invariant global loads can become `ld.global.nc` (`LDG` path).

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXISelDAGToDAG.h`
- Purpose: declaration of the NVPTX DAG selector classes and syncscope mapping helper.
- Important symbols/configuration: `NVPTXScopes`, `NVPTXDAGToDAGISel`, `NVPTXDAGToDAGISelLegacy`, helper APIs like `getAddrSpace`, `getFromTypeWidthForLoad`, `insertMemoryInstructionFence`, `SelectInlineAsmMemoryOperand`.
- Dependencies: NVPTX lowering/register/selection-DAG headers, LLVM `SelectionDAGISel`, inline asm and context types.
- Integration role: exposes the selector interface used by pass creation and tablegen-generated matcher inclusion (`NVPTXGenDAGISel.inc`).
- Risks: stateful members (`Subtarget`, `Scopes`) must be initialized per machine function via `runOnMachineFunction`; selector helpers are numerous and tightly coupled to opcode/tablegen definitions.
- Study notes: the header is the roadmap for the selector’s custom responsibilities: memory ops, intrinsics, addressing, atomics, vector ops, bf16 lowering, and special PTX instructions.
