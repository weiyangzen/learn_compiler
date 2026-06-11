## `sources/llvm-project/llvm/lib/Target/X86/X86TargetTransformInfo.h`
Defines `X86TTIImpl`, the X86 `TargetTransformInfo` implementation layered on `BasicTTIImplBase<X86TTIImpl>`. It exposes the target-specific cost model surface used by vectorization, inlining, instruction combining, reduction planning, masked-memory legality, address-cost modeling, and intrinsic simplification.

Important state is `ST` (`X86Subtarget`), `TLI` (`X86TargetLowering`), and `InlineFeatureIgnoreList`, a curated `FeatureBitset` of subtarget/tuning bits ignored for inline-compatibility decisions because they do not change ABI/intrinsic surface or are only performance knobs.

Dependencies are deep into LLVM IR and codegen cost infrastructure: `TargetTransformInfo`, `BasicTTIImpl`, `X86TargetMachine`, `X86Subtarget`, `X86TargetLowering`, `InstCombiner`, `ScalarEvolution`, `FastMathFlags`, and vector/type utilities. Integration role is central: many X86 optimization heuristics are declared here and defined elsewhere against this API contract.

Risk/study notes: this header is only declarations, so behavior depends on `.cpp` definitions not shown. The inline-compatibility ignore list is especially sensitive: if a feature with ABI or semantic impact is mistakenly ignored, cross-function inlining decisions can become unsound.

## `sources/llvm-project/llvm/lib/Target/X86/X86TileConfig.cpp`
Implements the post-register-allocation X86 AMX tile configuration pass. Its job is to materialize actual tile shape bytes into the stack-resident tile config object after physical tile register assignment is known.

Core flow is `tileConfig(MachineFunction&, GetLIs, GetVRM)`: it early-exits unless AMX managed-RA mode is active, finds the `PLDTILECFGV` stack slot, finds the earlier constant write used as an insertion anchor, maps physical `TMM*` registers back to one representative virtual tile register, then emits `MOV8mi/MOV16mi` or `MOV8mr/MOV16mr` stores for tile row/column fields. It updates `LiveIntervals` for inserted instructions and extends live ranges when reading dynamic shape registers.

Dependencies include `VirtRegMap`, `LiveIntervals`, `TileShapeInfo`, `MachineRegisterInfo`, `X86MachineFunctionInfo`, `X86Subtarget`, and register classes (`TILERegClassID`, `TMM0`). Integration role: this pass bridges a pre-RA placeholder (`PLDTILECFGV`) with post-RA concrete AMX config layout required by hardware.

Risks/study notes: the code assumes a single insertion point can be found via `MOV8mi` to the same stack slot and asserts if not; multiple inconsistent immediate defs for a shape also assert. There is a `FIXME` around handling multiple non-identical shape initializations, so unusual SSA/RA patterns could still be under-supported.

## `sources/llvm-project/llvm/lib/Target/X86/X86WinEHState.cpp`
Implements the IR pass that inserts Win32 x86 exception-registration records and explicit EH state stores for MSVC-style funclet personalities. It mutates functions so runtime handlers can track current EH state through the stack registration node chained at `fs:00`.

Main logic lives in `WinEHStateFnPassImpl`. `emitExceptionRegistrationRecord` builds personality-specific stack structs for C++ (`CXXExceptionRegistration`) or SEH (`SEHExceptionRegistration`), initializes saved ESP/state/LSDA/cookie data, links the node into `fs:00`, and emits unlink code before returns. `addStateStores` computes state numbers (`calculateSEHStateNumbers` / `calculateWinCXXEHStateNumbers`), infers block entry/exit states, inserts only needed state writes, and rewrites `_setjmp3` calls with personality-specific unwind restore parameters. `updateEspForInAllocas` refreshes saved ESP after dynamic allocas and `stackrestore`.

Dependencies span IR EH infrastructure (`EHPersonalities`, `WinEHFuncInfo`, funclet coloring, `Intrinsic::x86_seh_*`, `_setjmp3`, personality thunks). Integration role: this is a critical lowering step for 32-bit Windows EH correctness before later backend phases consume the annotated IR and `x86_seh_*` intrinsics.

Risks/study notes: the pass explicitly relies on IR-computed state numbering staying aligned with later machine-level EH numbering; the comment calls out unreachable-EH-pad deletion after this pass as a correctness hazard. State inference is conservative around EH pads and catch returns, so missed optimization is preferred over wrong state motion.

## `sources/llvm-project/llvm/lib/Target/X86/X86WinEHUnwindV2.cpp`
Implements machine-level analysis and pseudo-instruction emission for Windows x64 Unwind v2 metadata. It decides whether a function/funclet satisfies unwind-v2 structural rules, then inserts `SEH_UnwindVersion`, `SEH_UnwindV2Start`, and optional `SEH_SplitChainedAtEndOfBlock` markers for MC emission.

`runAnalysisOnFuncOrFunclet` is the key validator. It tracks a simplified state machine over prolog/epilog pseudo-instructions, approximates prolog unwind-code count and overall instruction count, records epilog start points, and rejects patterns that violate unwind-v2 constraints such as mismatched push/pop order, missing stack deallocation, or unexpected instructions in/after epilogs. `runX86WinEHUnwindV2` applies module-configured or forced mode, analyzes each funclet slice, and inserts split markers when distance or unwind-code thresholds are exceeded.

Dependencies include X86 SEH pseudos, `TargetFrameLowering::hasFP`, `MachineFunctionPass`, module-level `WinX64EHUnwindV2Mode`, and `Statistic`/`cl::opt` instrumentation. Integration role: it prepares machine code for downstream MC unwind-info generation rather than emitting final xdata itself.

Risks/study notes: the split heuristic uses approximate machine-instruction counts as a proxy for byte distance to the 4KB epilog limit, so it trades exactness for simplicity. In `Required` mode, incompatibilities become fatal internal errors rather than silent fallback.

## `sources/llvm-project/llvm/lib/Target/XCore/CMakeLists.txt`
Top-level build recipe for the XCore backend. It declares the `XCore` component group, runs TableGen for asm writer, calling convention, DAG isel, disassembler, instruction/register/subtarget metadata, then builds the `XCoreCodeGen` target and subdirectories.

Important configuration is `LLVM_TARGET_DEFINITIONS XCore.td`, the list of generated `.inc` outputs, and the link set for `XCoreCodeGen` (`Analysis`, `CodeGen`, `SelectionDAG`, `XCoreDesc`, `XCoreInfo`, etc.). It also exposes `XCoreCommonTableGen` as a public tablegen target.

Integration role: this file is the assembly point for the backend’s codegen, MC, disassembler, and target-info pieces. Risk/study note: the link/component lists document architectural layering; missing generated dependencies here would break a large fraction of the backend.

## `sources/llvm-project/llvm/lib/Target/XCore/Disassembler/CMakeLists.txt`
Builds the `LLVMXCoreDisassembler` component library from `XCoreDisassembler.cpp`.

Dependencies are intentionally minimal and MC-facing: `CodeGenTypes`, `MC`, `MCDisassembler`, `Support`, `XCoreInfo`. Integration role is to register the XCore disassembler into the `XCore` target component without pulling in full codegen.

Risk/study note: the narrow link set highlights that decoding depends on generated tables and MC register info, not on the DAG/codegen pipeline.

## `sources/llvm-project/llvm/lib/Target/XCore/Disassembler/XCoreDisassembler.cpp`
Implements XCore instruction decoding for both 16-bit and 32-bit encodings. The class `XCoreDisassembler` overrides `getInstruction` and delegates most pattern matching to generated decoder tables, with many custom operand/register decode helpers.

Key helpers include `readInstruction16/32`, `DecodeGRRegsRegisterClass`, `DecodeRRegsRegisterClass`, `DecodeBitpOperand`, the compact register-field unpackers `Decode2OpInstruction` and `Decode3OpInstruction`, and many format-specific decoders (`Decode3RInstruction`, `DecodeL2RUSInstruction`, `DecodeL5RInstruction`, etc.). Fallback helpers like `Decode2OpInstructionFail` and `DecodeL2OpInstructionFail` reinterpret encodings as alternate long forms when the primary compact decode fails.

Dependencies are `MCDisassembler`, `MCDecoder`, `MCRegisterInfo`, generated `XCoreGenDisassemblerTables.inc`, and XCore enum headers. Integration role: this is the custom semantic glue around TableGen’s decoder tables, especially where compressed operand packing or ambiguous encodings need hand-written logic.

Risks/study notes: many helpers assume tight operand-value ranges and return `Fail` on out-of-range values; malformed bytes will be rejected rather than partially decoded. The fallback decode paths are important to study because they encode ISA overlap rules not obvious from the generated tables alone.

## `sources/llvm-project/llvm/lib/Target/XCore/MCTargetDesc/CMakeLists.txt`
Builds the `LLVMXCoreDesc` MC target-description library from inst-printer, target-desc registration, and asm-info sources.

Link dependencies are `MC`, `Support`, and `XCoreInfo`, reflecting its role as the MC description layer above raw target registration but below full codegen. Integration role: packages the pieces that assemblers, disassemblers, and asm printers use.

Risk/study note: this split from `XCoreCodeGen` keeps MC tools usable without linking the full backend.

## `sources/llvm-project/llvm/lib/Target/XCore/MCTargetDesc/XCoreInstPrinter.cpp`
Implements assembly printing from `MCInst` to XCore textual syntax. It relies on generated mnemonic/format routines and provides custom printing for operands and certain unsupported inline jump-table pseudo forms.

Important symbols are `printRegName` (lowercases register names), `printInst` (generated printer + annotations), `printOperand`, and `printExpr`, which assumes symbol or symbol-plus-constant expressions and emits `sym+offset` syntax. `printInlineJT` and `printInlineJT32` deliberately hard-fail via `report_fatal_error`, so these pseudo forms are not expected at pure MCInst-printing time.

Dependencies include generated `XCoreGenAsmWriter.inc`, `MCExpr` hierarchy, and `MCInstPrinter`. Integration role: it is the MC-layer pretty-printer used by assembly emission and tooling.

Risks/study notes: `printExpr` asserts a very narrow expression shape, so new relocation/expr forms would require extending this file. The fatal inline-JT hooks show that higher layers are expected to textualize those pseudos before lowering to plain `MCInst`.

## `sources/llvm-project/llvm/lib/Target/XCore/MCTargetDesc/XCoreInstPrinter.h`
Declares `XCoreInstPrinter`, the XCore `MCInstPrinter` subclass.

The interface exposes generated hooks (`getMnemonic`, `printInstruction`, `getRegisterName`) plus overrides for `printRegName` and `printInst`. Private helpers cover operand and inline jump-table printing.

Integration role: this header defines the MC text-printing contract used by `XCoreMCTargetDesc.cpp` and `XCoreAsmPrinter.cpp`. Study note: it is thin by design; nearly all semantics live in the `.cpp` and generated asm-writer output.

## `sources/llvm-project/llvm/lib/Target/XCore/MCTargetDesc/XCoreMCAsmInfo.cpp`
Defines XCore assembler syntax/properties via `XCoreMCAsmInfo`, derived from `MCAsmInfoELF`.

Configuration choices: supports DWARF CFI, 16/32-bit data directives (`.short`, `.long`), no 64-bit data directive, `.space` for zero fill, `#` comments, `.asciiz`, no ELF hidden/protected visibility attrs, `ExceptionHandling::DwarfCFI`, and `UseIntegratedAssembler = false`.

Integration role: tells generic MC/asm infrastructure how to print/objectify XCore assembly. Risk/study note: disabling the integrated assembler is a meaningful toolchain assumption; external assembler compatibility matters.

## `sources/llvm-project/llvm/lib/Target/XCore/MCTargetDesc/XCoreMCAsmInfo.h`
Declares `XCoreMCAsmInfo`, a small `MCAsmInfoELF` subclass with an out-of-line `anchor()` and target-specific constructor.

Integration role is purely type exposure for target-MC registration. Study note: the out-of-line anchor preserves a key function/RTTI anchor pattern common in LLVM MC info classes.

## `sources/llvm-project/llvm/lib/Target/XCore/MCTargetDesc/XCoreMCTargetDesc.cpp`
Registers the XCore MC layer and defines the target streamer implementation for `.cc_top` / `.cc_bottom` directives. It is the main MC bootstrap file for the backend.

Key pieces: generated `InitXCoreMCInstrInfo`, `InitXCoreMCRegisterInfo`, and `createXCoreMCSubtargetInfoImpl`; `createXCoreMCAsmInfo` also seeds initial CFA state as `SP`; `createXCoreMCInstPrinter` returns `XCoreInstPrinter`. `XCoreTargetAsmStreamer` emits target-specific section markers for data/functions, and `LLVMInitializeXCoreTargetMC` registers all factories with `TargetRegistry`.

Dependencies include target-info access (`getTheXCoreTarget()`), generated instruction/register/subtarget metadata, `MCCFIInstruction`, and `XCoreTargetStreamer`. Integration role: this is the join point between generated target metadata and LLVM’s MC registry.

Risks/study notes: the custom `.cc_top/.cc_bottom` directives are ABI/toolchain-significant XCore syntax; if consumers do not understand them, emitted assembly may be unusable.

## `sources/llvm-project/llvm/lib/Target/XCore/MCTargetDesc/XCoreMCTargetDesc.h`
Publishes generated XCore register, instruction, and subtarget enum declarations via `XCoreGen*.inc`.

Important macros are `GET_REGINFO_ENUM`, `GET_INSTRINFO_ENUM`, `GET_INSTRINFO_MC_HELPER_DECLS`, and `GET_SUBTARGETINFO_ENUM`. Integration role: common include point for symbolic instruction/register IDs across the backend and MC layers.

Study note: this header is generated-metadata plumbing rather than logic, but it is foundational because almost every XCore source depends on these enums.

## `sources/llvm-project/llvm/lib/Target/XCore/MCTargetDesc/XCoreTargetStreamer.h`
Declares `XCoreTargetStreamer`, an `MCTargetStreamer` subclass with virtual hooks for `.cc_top`/`.cc_bottom` emission on data and function boundaries.

The default methods are empty; `XCoreMCTargetDesc.cpp` provides the asm-streamer override that writes textual directives. Integration role: target-specific streamer interface shared between asm printer and MC target registration.

Risk/study note: there is no object-streamer specialization shown here, so these directives appear to matter mainly for textual assembly emission.

## `sources/llvm-project/llvm/lib/Target/XCore/TargetInfo/CMakeLists.txt`
Builds the `LLVMXCoreInfo` target-info library from `XCoreTargetInfo.cpp`.

Dependencies are only `MC` and `Support`, reflecting its narrow job of target registration. Integration role: this is the lowest-level XCore component consumed by MC and codegen layers.

## `sources/llvm-project/llvm/lib/Target/XCore/TargetInfo/XCoreTargetInfo.cpp`
Registers the XCore target with LLVM’s `TargetRegistry`.

`getTheXCoreTarget()` returns a process-global static `Target`, and `LLVMInitializeXCoreTargetInfo()` registers it under triple `Triple::xcore` with name/description `"xcore"` / `"XCore"`. Integration role: entry point that makes the target discoverable by triple.

Study note: very small but essential; all higher-level registration depends on this target singleton identity.

## `sources/llvm-project/llvm/lib/Target/XCore/TargetInfo/XCoreTargetInfo.h`
Declares the `Target &getTheXCoreTarget()` accessor.

Integration role: shared declaration for registration sites across target-info, MC, asm printer, and disassembler. Study note: this is simple glue, but it centralizes the singleton target handle.

## `sources/llvm-project/llvm/lib/Target/XCore/XCore.h`
Top-level public-ish backend header for XCore. It includes the generated MC target description and declares pass factory/initializer entry points.

Important exports are `createXCoreFrameToArgsOffsetEliminationPass`, `createXCoreISelDag`, `createXCoreLowerThreadLocalPass`, and pass initializers for asm printer and legacy DAG isel. Integration role: common include for other XCore backend units needing pass construction.

Study note: this header shows the backend’s major pass surface, especially that thread-local lowering and frame-to-args offset elimination are explicit custom passes.

## `sources/llvm-project/llvm/lib/Target/XCore/XCore.td`
Top-level TableGen description for the XCore target.

It includes register, instruction, and calling-convention descriptions; remaps pseudo pointer operands for `GRRegs`; defines `XCoreInstrInfo`; declares two processors (`generic`, `xs1b-generic`) with no itineraries; and defines `Target XCore` with `InstructionSet = XCoreInstrInfo`.

Integration role: root input for all generated XCore `.inc` files used across codegen/MC/disassembly. Risk/study note: subtarget modeling is intentionally light here; there are no itinerary-based scheduling descriptions in this file.

## `sources/llvm-project/llvm/lib/Target/XCore/XCoreAsmPrinter.cpp`
Implements the machine-code to textual XCore assembly printer. It owns custom emission for globals, function boundary directives, inline jump tables, and a few instruction spellings that bypass normal MC lowering.

Key behaviors: `emitGlobalVariable` emits `.cc_top/.cc_bottom`, ELF symbol attributes, optional `.globound` array-bound symbols, alignment, raw constant data, and 32-bit ABI padding for sub-32-bit scalars. `emitFunctionEntryLabel`/`emitFunctionBodyEnd` mark function boundaries through `XCoreTargetStreamer`. `emitInstruction` special-cases `ADD_2rus` with immediate zero into `mov`, and `BR_JT/BR_JT32` into `bru` plus inline jump-table text, otherwise lowering through `XCoreMCInstLower`.

Dependencies include `AsmPrinter`, `XCoreTargetStreamer`, `XCoreInstPrinter`, `XCoreMCInstLower`, `MachineJumpTableInfo`, and ELF/object-file support. Integration role: final textual assembly emission for the target.

Risks/study notes: several features are hard-failed rather than degraded (`AppendingLinkage`, TLS). The manual `emitRawText` paths mean some instruction spellings are not purely driven by MC tables and must be studied here for exact assembly syntax.

## `sources/llvm-project/llvm/lib/Target/XCore/XCoreCallingConv.td`
Defines XCore calling conventions in TableGen.

`RetCC_XCore` returns `i32` values in `R0`-`R3`, then spills excess return values to 4-byte aligned stack slots. `CC_XCore` promotes `i8/i16` arguments to `i32`, reserves `R11` for `nest`, uses `R0`-`R3` for the first four integer arguments, and spills remaining `i32` arguments to 4-byte aligned stack slots.

Integration role: drives generated calling-convention lowering consumed in `XCoreISelLowering.cpp`. Study note: only 32-bit integer-focused rules are visible here; aggregate/other-type behavior relies on generic legalization or byval handling elsewhere.

## `sources/llvm-project/llvm/lib/Target/XCore/XCoreFrameLowering.cpp`
Implements stack-frame setup/teardown, CFA generation, callee-save handling, EH spill support, and call-frame pseudo elimination for XCore.

Important mechanics:
- Stack grows down in 4-byte words; large adjustments are chunked via `EXTSP_*`/`LDAWSP_*`.
- `emitPrologue` optionally uses `ENTSP` to fuse LR save with stack allocation, spills LR/FP manually, sets FP to `R10`, and emits DWARF CFI when needed.
- `emitEpilogue` mirrors restoration, handles `EH_RETURN` specially by restoring unwinder-provided exception state and branching to handler.
- `determineCalleeSaves` forces LR spill for efficiency or EH needs and creates special spill slots through `XCoreFunctionInfo`.
- `processFunctionBeforeFrameFinalized` reserves scavenger spill slots depending on large-frame/FP usage.

Dependencies include `XCoreInstrInfo`, `XCoreMachineFunctionInfo`, `MachineFrameInfo`, `RegisterScavenging`, target options, and DWARF CFI machinery. Integration role: this is the core ABI stack-frame implementation for the backend.

Risks/study notes: the code assumes no shrink-wrapping (`assert(&MF.front() == &MBB)`), fixed 4-byte alignment granularity, and hard size limits around immediate encodings. Large-frame handling is careful but intricate; `IfNeededExtSP`/`IfNeededLDAWSP` are worth studying first.

## `sources/llvm-project/llvm/lib/Target/XCore/XCoreFrameLowering.h`
Declares `XCoreFrameLowering`, the target `TargetFrameLowering` subclass.

It exposes prologue/epilogue emission, callee-save spill/restore hooks, call-frame pseudo elimination, callee-save determination, pre-finalization scavenger setup, `stackSlotSize() == 4`, and `hasFPImpl`. Integration role: ABI frame contract surface for the rest of the backend.

Study note: the header makes clear that XCore owns its own spill/restore and call-frame pseudo lowering rather than using default implementations.

## `sources/llvm-project/llvm/lib/Target/XCore/XCoreFrameToArgsOffsetElim.cpp`
Implements a late machine pass that replaces the pseudo-instruction `FRAME_TO_ARGS_OFFSET` with a materialized immediate equal to final `MachineFrameInfo::getStackSize()`.

`XCoreFTAOElim::runOnMachineFunction` scans all machine instructions, finds the pseudo, and uses `XCoreInstrInfo::loadImmediate` to load the computed stack size into the destination register before erasing the pseudo. It requires `NoVRegs`.

Integration role: this closes the gap left by earlier lowering (`LowerFRAME_TO_ARGS_OFFSET`) that could not know final frame size until frame layout finished. Risk/study note: the replacement is whole-stack-size based, so its correctness depends on the backend’s definition of frame-to-args distance matching final stack layout conventions.

## `sources/llvm-project/llvm/lib/Target/XCore/XCoreISelDAGToDAG.cpp`
Implements XCore DAG-to-DAG instruction selection on top of generated patterns, with a few custom selectors.

Notable custom pieces:
- `SelectADDRspii` matches frame-index plus nonnegative word offsets.
- `SelectInlineAsmMemoryOperand` lowers memory constraints for `CPRelativeWrapper` and `DPRelativeWrapper`.
- `Select` folds some constants into `MKMSK_rus`, large constants into constant-pool loads, and delegates most cases to generated code.
- `tryBRIND` recognizes `brind(int_xcore_checkevent(...))` and rewrites it into `SETSR`/`CLRSR` plus either `BRFU_lu6` or `BAU_1r`, preserving chain/glue correctly.

Dependencies include `SelectionDAGISel`, generated `XCoreGenDAGISel.inc`, XCore intrinsics, and machine memory operands. Integration role: final instruction selection after legal DAG formation.

Risks/study notes: the `checkevent` branch rewrite is very target-specific and chain-sensitive; `replaceInChain` assumes at most one token-factor layer. Constant handling is split between selection and lowering, so some materialization policy lives here rather than only in `XCoreISelLowering`.

## `sources/llvm-project/llvm/lib/Target/XCore/XCoreISelLowering.cpp`
This is the main XCore `TargetLowering` implementation. It defines legal/expand/custom actions, calling convention lowering, misaligned access lowering, address materialization, custom DAG combines, and known-bits reasoning.

Major behaviors:
- Constructor configures the target as a 32-bit integer-only core with many custom/expanded ops, no native atomics, inline jump tables, special trampolines, and custom handling for misaligned `i32` loads/stores.
- Address lowering distinguishes PC-relative function refs, CP-relative constants/local const globals, DP-relative general globals, and large-object constant-pool indirection.
- `LowerLOAD`/`LowerSTORE` split aligned-by-2 cases into halfword ops, use paired aligned word loads when possible, otherwise call `__misaligned_load`/`__misaligned_store`.
- Call/return lowering uses generated `CC_XCore` / `RetCC_XCore`, reserves one callee stack slot for LR, handles varargs by saving unused arg regs to a fixed frame area, and supports return-in-memory for non-vararg cases.
- EH lowering uses `FRAME_TO_ARGS_OFFSET`, fixed exception regs `R0/R1`, and a target-specific `EH_RETURN`.
- DAG combines recognize XCore long-arithmetic nodes (`LADD`, `LSUB`, `LMUL`) and combine multiply-add forms into `LMUL`/`MACC*`.
- `computeKnownBitsForTargetNode` exposes narrow-result facts for long-arithmetic carry/borrow and several XCore intrinsics.

Dependencies are broad: SelectionDAG, calling-convention lowering, machine frame/function info, jump tables, XCore intrinsics/ISD nodes, and `XCoreFrameLowering`. Integration role: this file is the semantic center of lowering from legalized LLVM IR DAG operations to XCore-specific DAG operations.

Risks/study notes: there are many ABI-sensitive assumptions here, especially the LR save slot on function entry and fixed varargs layout. Misaligned-access lowering can generate libcalls, so runtime support is required. The file mixes legalization, ABI rules, and optimization hooks, making it high-value but dense study material.

## `sources/llvm-project/llvm/lib/Target/XCore/XCoreISelLowering.h`
Declares `XCoreTargetLowering` and its custom lowering/combining interface.

It exposes overrides for operation lowering, result replacement, custom inserter support, legal addressing modes, inline-asm constraints, known-bits inference, formal-arg/call/return lowering, and fixed exception registers (`R0`/`R1`). Private helpers mirror the many lowering paths implemented in the `.cpp`.

Integration role: this header defines the backend’s lowering surface and makes explicit which operations are target-owned. Study note: the declared helpers map closely to the backend’s major responsibilities, so it is a good index before reading the implementation.

## `sources/llvm-project/llvm/lib/Target/XCore/XCoreInstrFormats.td`
Defines the TableGen instruction-format hierarchy for XCore encodings.

`InstXCore` establishes common fields (`Inst`, namespace, asm string, pattern, size). Derived classes model compact and long forms (`_F3R`, `_FL3R`, `_F2RUS`, `_FRU6`, `_FLU10`, `_FL5R`, `_FL6R`, etc.), assign specific bit slices, and attach custom `DecoderMethod` names that must match the hand-written disassembler helpers.

Integration role: this is the encoding schema that drives instruction generation, assembly writing, and disassembly table generation. Risks/study notes: many formats encode operand-role conventions such as source/destination duplication in the format class itself (`SrcDst` variants), so semantic operand ordering is partly embedded in these format definitions rather than only in instruction records.
