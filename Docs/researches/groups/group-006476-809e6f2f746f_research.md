## `sources/llvm-project/llvm/lib/Target/ARM/ARMFrameLowering.cpp`
Purpose: implements ARM `TargetFrameLowering` behavior for prologue/epilogue emission, callee-save spill layout, frame-index resolution, emergency spill strategy, unwind metadata, and segmented-stack prologue rewriting. The file is the concrete policy layer between generic LLVM frame lowering / PEI and ARM-specific ABI, encoding, and OS unwind requirements.

Important symbols/configuration:
- `SpillAlignedNEONRegs` (`align-neon-spills`): enables a special aligned spill path for contiguous `d8+` NEON callee-saves on subtargets with only 4-byte SP alignment guarantees.
- `SpillArea` and `getSpillArea(...)`: central classification of each saved register into stack subregions (`GPRCS1/2/3`, `DPRCS1/2`, `FPStatus`, `FPCXT`) based on subtarget split mode and aligned NEON spill count.
- `needsWinCFI`, `insertSEH`, `insertSEHRange`: synthesize Windows SEH unwind pseudo-ops by pattern-matching the exact machine instructions emitted in prologue/epilogue.
- `StackAdjustingInsts`: tracks stack-adjusting instructions so DWARF CFA offsets can be emitted in the right order, especially before FP takes over CFA definition.
- `emitAligningInstructions`, `emitAlignedDPRCS2Spills`, `emitAlignedDPRCS2Restores`, `skipAlignedDPRCS2Spills`: stack realignment and special NEON spill/reload sequences.
- `WindowsRequiresStackProbe`: gates `__chkstk` probing using `stack-probe-size` / `no-stack-arg-probe`.
- `determineCalleeSaves`, `assignCalleeSavedSpillSlots`, `spillCalleeSavedRegisters`, `restoreCalleeSavedRegisters`: decide what must be saved, how extra scavenging capacity is created, and how spill code is emitted.
- `adjustForSegmentedStacks`: rewrites CFG around the function prologue to insert split-stack checks and `__morestack` call protocol.
- `alignToARMConstant`: helper for constants representable by ARM immediate encoding, used by segmented-stack lowering.

Dependencies:
- ARM backend types: `ARMSubtarget`, `ARMBaseInstrInfo`, `ARMBaseRegisterInfo`, `ARMFunctionInfo`, ARM addressing/base info, register classes and opcodes.
- Generic codegen APIs: `MachineFunction`, `MachineFrameInfo`, `MachineBasicBlock`, `CFIInstBuilder`, `RegScavenger`, PEI-facing callee-save info, target options.
- IR/ABI state: function attributes such as `NoReturn`, `NoUnwind`, `interrupt`, `save-fp`, `naked`, split-stack state, PAC/CMSE-related target features.

Integration role:
- Drives final stack layout used by PEI and frame-index elimination.
- Encodes ABI differences across ARM/Thumb/Thumb2, Windows SEH, ELF DWARF CFI, AAPCS frame records, CMSE secure entry, PAC return-address signing, and segmented stacks.
- Supplies offsets recorded into `ARMFunctionInfo`, which later ARM passes/instruction selection rely on for frame references and epilogue restoration.
- Cooperates with register scavenging by proactively forcing extra spills or emergency spill slots when offset ranges are likely to exceed instruction encodings.

Risks:
- Heavy dependence on exact instruction ordering and iterator movement; SEH generation, CFA tracking, and aligned DPRCS2 skipping all assume very specific emitted sequences.
- Many mutually interacting feature branches: Thumb1/Thumb2/ARM, Windows vs ELF, PAC, CMSE, NEON alignment, segmented stacks, stack probing. Small changes can regress unwind correctness or interrupt safety.
- Several conservative estimates (`getMaxFPOffset`, stack-size/scavenging heuristics) are asserted or used to choose spill policy; backend changes elsewhere can invalidate assumptions.
- Uses scratch registers (`R4`, `R5`, `R12`, sometimes FP/LR decisions) in many special paths, so liveness and reserved-register handling are delicate.

Study notes:
- Read in this order: `determineCalleeSaves` -> `spillCalleeSavedRegisters` -> `emitPrologue` -> `ResolveFrameIndexReference` -> `emitEpilogue`.
- Track `PushPopSplitVariation`; it changes not just spill grouping, but FP placement, SEH behavior, and PAC-compatible CSR ordering.
- For unwind behavior, distinguish DWARF CFA emission (`StackAdjustingInsts`, `CFIInstBuilder`) from Windows SEH pseudo-op insertion; they are parallel mechanisms with different assumptions.
- The special aligned NEON path effectively creates a second callee-save region after realignment; offsets and restore behavior are therefore split between normal spill areas and `DPRCS2`.

## `sources/llvm-project/llvm/lib/Target/ARM/ARMFrameLowering.h`
Purpose: declares the ARM-specific `TargetFrameLowering` subclass and its override surface. It is the public contract for the implementation in `ARMFrameLowering.cpp`.

Important symbols/configuration:
- `ARMFrameLowering : public TargetFrameLowering` with stored `const ARMSubtarget &STI`.
- Core overrides: `emitPrologue`, `emitEpilogue`, `spillCalleeSavedRegisters`, `restoreCalleeSavedRegisters`, `determineCalleeSaves`, `adjustForSegmentedStacks`, `enableShrinkWrapping`, `assignCalleeSavedSpillSlots`, `getCalleeSavedSpillSlots`, `eliminateCallFramePseudoInstr`.
- ARM-specific helpers exposed on the class: `keepFramePointer`, `isFPReserved`, `requiresAAPCSFrameRecord`, `ResolveFrameIndexReference`, `updateLRRestored`.
- `isProfitableForNoCSROpt` is hardcoded false, documenting an ARM code-size tradeoff: PUSH/POP can save many registers cheaply, so generic “no CSR” optimization is not desirable.

Dependencies:
- Depends on LLVM frame lowering interfaces plus forward declarations for ARM subtarget, machine function, and callee-save info.
- Private helper declarations mirror the implementation split for grouped push/pop and FP status save/restore emission.

Integration role:
- Establishes which frame-lowering decisions are ARM-target overrides versus inherited generic behavior.
- Signals that ARM owns both low-level emission and higher-level policy such as shrink wrapping support, spill slot assignment, and split-stack adjustment.

Risks:
- The header is thin, so behavioral coupling is mostly implicit; callers must know many helper methods have target-specific invariants not visible here.
- `ResolveFrameIndexReference` is ARM-specific API beyond the generic override surface, so backend-local users may depend on details that are easy to break during refactors.

Study notes:
- Use this file as an index for the implementation: overrides correspond closely to PEI/frame-lowering extension points.
- The private helper names reveal the main decomposition: grouped CSR pushes/pops and FP status register handling are treated specially from ordinary GPR/DPR saves.

## `sources/llvm-project/llvm/lib/Target/ARM/ARMHazardRecognizer.cpp`
Purpose: implements two post-RA scheduling hazard recognizers for ARM: one for floating-point multiply-accumulate latency hazards, and one for data-bank conflicts between nearby loads.

Important symbols/configuration:
- Hidden command-line knobs:
  - `arm-data-bank-mask`: overrides CPU-provided data-bank mask used in bank-conflict detection.
  - `arm-assume-itcm-bankconflict`: forces constant-pool accesses to be treated as bank-conflicting, assuming ITCM placement.
- `hasRAWHazard(...)`: limited RAW dependency detector for VFP/NEON consumers following FP MLx instructions.
- `ARMHazardRecognizerFPMLx::getHazardType`: flags a 4-cycle hazard after `VMLA/VMLS`-like defs when the next FP/NEON instruction can stall, optionally skipping over one general-domain instruction.
- `getBaseOffset(...)`: decodes selected ARM/Thumb load addressing modes into base operand plus constant offset for bank-conflict analysis.
- `ARMBankConflictHazardRecognizer::getHazardType`: compares the candidate load against recently emitted loads using one-cycle lookback. It handles:
  - same-base IR values via `GetPointerBaseWithConstantOffset`
  - fixed-stack pseudo values via `MachineFrameInfo`
  - constant-pool pseudo values
  - SP-relative accesses decoded from instruction operands
- `CheckOffsets`: bank conflict iff `(O0 ^ O1) & DataMask == 0`.

Dependencies:
- ARM scheduling metadata (`ARMII::DomainMask`, addressing mode flags, subtarget muxed-unit queries).
- LLVM machine scheduling (`ScheduleDAG`, `SUnit`, `ScheduleHazardRecognizer`).
- Alias-ish address reasoning from IR values (`GetPointerBaseWithConstantOffset`) and frame-info pseudo source values.

Integration role:
- Feeds hazard decisions to the post-RA scheduler to avoid hardware stalls that are not captured purely by generic itinerary/dependency modeling.
- Connects target-specific memory-bank topology and VFP/NEON pipeline quirks into scheduling.

Risks:
- RAW detection for FP MLx is explicitly incomplete for integer instructions and intentionally narrow.
- Bank-conflict logic only handles a subset of addressing modes and ignores large/complex memory ops; false negatives are possible outside covered patterns.
- Conflict tracking is only one-cycle lookback (`MaxLookAhead = 1`), so it models a very specific hazard window.
- Correctness depends on `MachineMemOperand` quality and on stack/object identity recovery from IR or pseudo values; missing metadata weakens detection.

Study notes:
- The FP recognizer is latency-oriented and stateful (`LastMI`, `FpMLxStalls`), while the bank recognizer is memory-pattern-oriented and compares current load against `Accesses`.
- `getBaseOffset` is the key decoder for stack/SP-relative conflict detection; extending hazard coverage likely starts there.
- The bank-conflict recognizer only considers non-store loads with one memoperand and size `<= 4`, which sharply narrows scope.

## `sources/llvm-project/llvm/lib/Target/ARM/ARMHazardRecognizer.h`
Purpose: declares the ARM hazard recognizers used by machine scheduling.

Important symbols/configuration:
- `ARMHazardRecognizerFPMLx`: stores `LastMI` and `FpMLxStalls`, overrides the standard recognizer lifecycle (`getHazardType`, `Reset`, `EmitInstruction`, `AdvanceCycle`, `RecedeCycle`).
- `ARMBankConflictHazardRecognizer`: stores recent memory accesses, `MachineFunction`, `DataLayout`, `DataMask`, and `AssumeITCMBankConflict`; exposes the same lifecycle plus private `CheckOffsets`.

Dependencies:
- Pulls in `ARMBaseInstrInfo.h` and generic scheduling APIs.
- Forward declares `DataLayout`, `MachineFunction`, `MachineInstr`, `ScheduleDAG`.

Integration role:
- Provides the target-specific recognizer types that ARM subtarget/scheduler code can instantiate with per-CPU bank-conflict parameters.
- Encapsulates hazard state so scheduling can ask for “hazard/no hazard” without embedding ARM-specific logic elsewhere.

Risks:
- Interface is minimal, so most limitations are not visible from the declaration; consumers must rely on implementation details for supported hazard scope.
- `CheckOffsets` takes `unsigned` even though stored offsets are `int64_t`, so sign/width assumptions are hidden at interface level.

Study notes:
- Treat this header as a map of state held across scheduling cycles.
- The constructor signature of `ARMBankConflictHazardRecognizer` shows the expected integration point: scheduler DAG plus CPU-provided bank-conflict parameters.
