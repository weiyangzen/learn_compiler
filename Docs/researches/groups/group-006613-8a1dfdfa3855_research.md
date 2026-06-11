## `sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86ShuffleDecode.cpp`
- Purpose: implements a large set of helpers that translate X86 shuffle/permute/broadcast instruction semantics into LLVM’s generic integer shuffle-mask form, using element indices plus `SM_SentinelUndef`/`SM_SentinelZero`.
- Important symbols: `DecodeINSERTPSMask`, `DecodePSHUF*`, `DecodeUNPCK*`, `DecodePSHUFBMask`, `DecodeVPERMIL*`, `DecodeVPERMV*`, `DecodeEXTRQIMask`, `DecodeINSERTQIMask`; most functions append to `SmallVectorImpl<int> &ShuffleMask` rather than returning a new mask.
- Dependencies/config: relies on `APInt`, `ArrayRef`, `SmallVectorImpl`, and `MathExtras::isPowerOf2_32`; lane behavior is hard-coded in multiple places (`128-bit` lanes for many AVX shuffles, `16` byte lanes for byte-granular ops, `NumElts/2` halves for others).
- Integration role: this is decode infrastructure for target-specific shuffle recognition/canonicalization elsewhere in X86 backend/MC layers; it turns immediates or raw build-vector masks into a uniform representation other passes can reason about.
- Risks/study notes: correctness is dominated by lane sizing, masked immediates, and source-numbering conventions (`NumElts + i` means second source); several functions silently return an empty mask on undecodable patterns (`DecodeVPPERMMask`, element-misaligned `EXTRQ/INSERTQ`), so callers must distinguish “not a pure shuffle” from “valid empty result”.

## `sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86ShuffleDecode.h`
- Purpose: public declaration surface for the X86 shuffle-decoding helpers and sentinel values.
- Important symbols: `SM_SentinelUndef = -1`, `SM_SentinelZero = -2`; function declarations cover fixed-immediate, variable-mask, broadcast, extend, and scalar-move cases.
- Dependencies/config: forward-declares `APInt`, `ArrayRef`, and `SmallVectorImpl` to keep includes light; only `<cstdint>` is included directly.
- Integration role: shared interface for backend code needing to interpret X86 vector shuffle instructions as LLVM masks without depending on the `.cpp` implementation details.
- Risks/study notes: the header documents intent briefly, but contract details are implicit: masks are appended, not cleared; some functions model two-source shuffles by indexing above `NumElts`; callers need to know those conventions.

## `sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86TargetStreamer.h`
- Purpose: defines the X86-specific `MCTargetStreamer` extension point for assembly/object emission directives, especially code mode switches and Win32 FPO directives.
- Important symbols: virtual `emitCode16/32/64`, FPO-related hooks such as `emitFPOProc`, `emitFPOEndPrologue`, `emitFPOData`, `emitFPOPushReg`, `emitFPOSetFrame`; default implementations are no-ops or `false`.
- Dependencies/config: depends on `llvm/MC/MCStreamer.h`; designed for subclassing by textual and object COFF streamers.
- Integration role: lets higher layers like `X86AsmPrinter` talk to “X86 directive emitters” without knowing whether output is textual asm, COFF object state, or a null streamer.
- Risks/study notes: default behavior intentionally discards directives, so missing a COFF-specific streamer will quietly drop FPO metadata unless the call path checks return values.

## `sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86WinCOFFObjectWriter.cpp`
- Purpose: chooses WinCOFF relocation types for X86/X86-64 fixups when emitting object files.
- Important symbols: `X86WinCOFFObjectWriter`, constructor selecting `IMAGE_FILE_MACHINE_AMD64` vs `I386`, and `getRelocType(...)` mapping LLVM fixup kinds plus `MCValue` specifiers to `COFF::IMAGE_REL_*`.
- Dependencies/config: depends on X86 fixup enums, COFF constants, `MCFixup`, `MCValue`, `MCWinCOFFObjectTargetWriter`; special-cases cross-section expressions and COFF specifiers like `VK_COFF_IMGREL32` and `X86::S_COFF_SECREL`.
- Integration role: this is the target-specific relocation policy layer between MC fixups and final COFF relocation records.
- Risks/study notes: cross-section handling is deliberately restrictive; unsupported expressions emit diagnostics and fall back to placeholder relocation kinds. The 64-bit `.quad a-b` lowering hack to `REL32` is subtle and worth remembering when studying COFF limitations.

## `sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86WinCOFFStreamer.cpp`
- Purpose: provides the X86 MC streamer implementation for WinCOFF object emission, including unwind/FPO handoff.
- Important symbols: `X86WinCOFFStreamer`, `emitInstruction` delegating to `X86_MC::emitInstruction`, `emitWinEHHandlerData`, `emitWindowsUnwindTables`, `emitCVFPOData`, `finishImpl`.
- Dependencies/config: depends on `MCWinCOFFStreamer`, `Win64EH::UnwindEmitter`, and `X86TargetStreamer`; unwind emission is tied to current `WinEH::FrameInfo`.
- Integration role: bridges generic MC streaming with X86 instruction encoding and Windows unwind metadata emission, especially section switching to `.xdata` and final unwind table flush.
- Risks/study notes: unwind info emission timing matters; `emitWinEHHandlerData` must emit immediately because the directive changes section. `emitCVFPOData` assumes target streamer is really an `X86TargetStreamer`.

## `sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86WinCOFFTargetStreamer.cpp`
- Purpose: implements X86-only COFF directives for both textual asm output and object-side CodeView FPO metadata generation.
- Important symbols: `X86WinCOFFAsmTargetStreamer` prints `.code*` and `.cv_fpo_*`; `X86WinCOFFTargetStreamer` stores `FPOData`; `FPOInstruction`, `FPOStateMachine`, `emitFrameDataRecord`, `emitFPOData` synthesize CodeView `FrameData` subsections.
- Dependencies/config: uses `MCCodeView`, `CodeViewContext`, `MCRegisterInfo`, `DenseMap`, temp labels, and X86 register enums; object streamer only activates on COFF in `createX86ObjectTargetStreamer`.
- Integration role: this is the concrete implementation behind `X86TargetStreamer` FPO hooks called from `X86AsmPrinter`/WinCOFF streamer paths, enabling debugger-consumable FPO records for x86 Windows.
- Risks/study notes: correctness depends on directive ordering and the local state machine. Prologue validation is strict, stack alignment requires a frame register, and emitted frame strings encode debugger CFA logic in a non-obvious mini-language.

## `sources/llvm-project/llvm/lib/Target/X86/TargetInfo/CMakeLists.txt`
- Purpose: builds the `LLVMX86Info` component library from `X86TargetInfo.cpp`.
- Important symbols/configuration: `add_llvm_component_library(LLVMX86Info ...)`, linked against `MC` and `Support`, added to component `X86`.
- Dependencies/config: this is the build-system entry for the target-info layer only, not the whole backend.
- Integration role: makes the target registration code available as a distinct LLVM component consumed by initialization and target registry paths.
- Risks/study notes: minimal file, but it defines the library boundary; if target-info symbols move, this component definition must move with them.

## `sources/llvm-project/llvm/lib/Target/X86/TargetInfo/X86TargetInfo.cpp`
- Purpose: registers the 32-bit and 64-bit X86 targets with LLVM’s target registry.
- Important symbols: `getTheX86_32Target()`, `getTheX86_64Target()`, and C ABI entrypoint `LLVMInitializeX86TargetInfo()`.
- Dependencies/config: uses `TargetRegistry.h`, `Triple::x86`, `Triple::x86_64`, and `RegisterTarget<..., HasJIT=true>`; exported via `LLVM_C_ABI`.
- Integration role: one of LLVM’s standard per-target initialization entrypoints; consumers call this to make X86 targets discoverable by name (`"x86"`, `"x86-64"`).
- Risks/study notes: intentionally small but foundational. The target names/descriptions here are externally visible and part of toolchain behavior.

## `sources/llvm-project/llvm/lib/Target/X86/TargetInfo/X86TargetInfo.h`
- Purpose: declares the public accessors for the singleton `Target` instances for X86-32 and X86-64.
- Important symbols: `Target &getTheX86_32Target();`, `Target &getTheX86_64Target();`.
- Dependencies/config: only forward-declares `llvm::Target`.
- Integration role: shared declaration point for code registering or referring to the X86 target objects.
- Risks/study notes: no policy here; it exists to decouple users from the concrete initialization translation unit.

## `sources/llvm-project/llvm/lib/Target/X86/X86.h`
- Purpose: top-level X86 backend interface header exposing pass declarations, target-specific helpers, and a few target constants.
- Important symbols: dozens of pass classes and legacy factory functions, `createX86ISelDag`, `createX86InstructionSelector`, legacy pass initializers, and `namespace X86AS` address-space constants.
- Dependencies/config: pulls in pass-manager APIs for IR, MachineFunction, and Module passes; mixes new-PM mixins with legacy `FunctionPass *` factories for compatibility.
- Integration role: central declaration hub for wiring the X86 backend pipeline, pass registration, and target-specific codegen transformations.
- Risks/study notes: this header is broad and ABI-sensitive inside LLVM. One visible oddity is `X86FixupVectorConstantsPass : public OptionalPassInfoMixin<X86FixupInstTuningPass>`, which looks unusual enough to verify against implementation before assuming intentionality.

## `sources/llvm-project/llvm/lib/Target/X86/X86.td`
- Purpose: main TableGen source for the X86 target: subtarget features, tuning flags, processor models, parser/printer variants, and target declaration.
- Important symbols/configuration: `SubtargetFeature` definitions for ISA/security/tuning, `ProcessorFeatures` aggregate lists, many `Proc`/`ProcModel` CPU entries, `ATTAsmParserVariant`, `IntelAsmParserVariant`, `ATTAsmWriter`, `IntelAsmWriter`, and final `def X86 : Target`.
- Dependencies/config: includes target-independent `Target.td` plus X86 register, schedule, instruction, calling-convention, perf-counter, and combiner `.td` files; heavily uses TableGen list composition operators like `!listconcat`, `!listremove`.
- Integration role: canonical declarative source for generated X86 backend tables, subtarget feature matrices, CPU names, and asm syntax variants.
- Risks/study notes: this file carries policy load more than algorithms. Feature implication chains and processor feature lists are easy regression points; CPU aliases and tuning sets are externally user-facing via `-mcpu`, `-mattr`, and target parsing.

## `sources/llvm-project/llvm/lib/Target/X86/X86ArgumentStackSlotRebase.cpp`
- Purpose: machine-function pass that rewrites frame-index references to stack-passed arguments to use a dedicated virtual “argument base” register when the real base pointer may be clobbered by inline asm.
- Important symbols: legacy pass `X86ArgumentStackSlotLegacy`, helper `getArgBaseReg`, core transform `argumentStackSlotRebase`, and new-PM `X86ArgumentStackSlotPass::run`.
- Dependencies/config: depends on `X86RegisterInfo`, `X86Subtarget`, `X86MachineFunctionInfo`, `MachineFrameInfo`, and `eliminateFrameIndex`; gated to non-`naked`, Linux+ELF, base-pointer-using, non-x32 functions, and only when inline asm clobbers the physical base register.
- Integration role: preserves correct addressing of fixed stack arguments after base-pointer rebasing in functions where inline asm makes the normal base register unsafe.
- Risks/study notes: scope is intentionally narrow; many calling conventions are unsupported, 32-bit `regcall` is explicitly unhandled, debug instructions are skipped, and it relies on a pseudo `PLEA32r/PLEA64r` plus later register allocation/expansion behavior.

## `sources/llvm-project/llvm/lib/Target/X86/X86AsmPrinter.cpp`
- Purpose: main X86 asm/object emission implementation, lowering machine code and metadata into MC layer output for ELF/COFF/Mach-O.
- Important symbols: `X86AsmPrinter::runOnMachineFunction`, `emitFunctionBodyStart/End`, `emitKCFITypeId`, operand/memory printers, `emitStartOfAsmFile`, `emitEndOfAsmFile`, inline asm operand handlers, Mach-O ifunc stub emitters, and pass entrypoints `LLVMInitializeX86AsmPrinter`, `X86AsmPrinter*Pass`.
- Dependencies/config: depends on `AsmPrinter`, MC streamer/emitter types, `X86TargetStreamer`, subtarget info, object-format headers, profile analyses, and module flags such as `kcfi`, `kcfi-arity`, `cf-protection-*`, `import-call-optimization`, `indirect_branch_cs_prefix`.
- Integration role: central backend emission stage after MI lowering; it emits function bodies, symbol attributes, format-specific note/metadata sections, FPO directives, stackmap shadow padding, KCFI type IDs, import-call-optimization records, and Mach-O/COFF/ELF end-of-file artifacts.
- Risks/study notes: this is a high-coupling file. Output correctness depends on target triple, assembler dialect, module flags, and subtarget mitigations. Many behaviors are format-conditional and silently bypassed when predicates fail, so tracing emission often requires following both target and object-format branches.

## `sources/llvm-project/llvm/lib/Target/X86/X86AsmPrinter.h`
- Purpose: declaration of `X86AsmPrinter`, its helper state, and new-PM wrapper passes.
- Important symbols: fields for `Subtarget`, `FaultMaps`, `CodeEmitter`, FPO/import-call flags, `ImportCallKind`, `SectionToImportedFunctionCalls`, nested `StackMapShadowTracker`, and lowering/printing method declarations.
- Dependencies/config: depends on generic `AsmPrinter`, `FaultMaps`, `StackMaps`, and pass-builder APIs; forward-declares MC and X86 types to keep the interface boundary manageable.
- Integration role: defines the public/private contract for the large emission implementation in `X86AsmPrinter.cpp`, including extension points like `emitKCFITypeId`, inline asm printers, and format-specific stub emission.
- Risks/study notes: the private state shows which concerns the printer owns: stackmap shadow accounting, Windows FPO selection, import-call optimization bookkeeping, and weak Swift async flags. It is a useful map before reading the `.cpp` because many behaviors are stateful rather than purely local.
