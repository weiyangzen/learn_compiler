## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64FrameLowering.cpp`

- Purpose: AArch64 backend implementation of `TargetFrameLowering`, responsible for frame layout policy, prologue/epilogue emission, callee-save spill/restore sequencing, frame-index resolution, stack probing, unwind/CFI emission, SVE/SME stack handling, Windows SEH integration, red-zone use, and stack-tagging optimization.
- Important symbols/config:
  - CLI toggles materially affecting behavior: `aarch64-redzone`, `stack-tagging-merge-settag`, `aarch64-order-frame-objects`, `aarch64-split-sve-objects`, `homogeneous-prolog-epilog`, `aarch64-stack-hazard-remark-size`, `aarch64-stack-hazard-in-non-streaming`, `aarch64-disable-multivector-spill-fill`.
  - SVE/SME sizing and placement are centralized in `determineSVEStackSizes`, `getZPRStackSize`, `getPPRStackSize`, `requiresSaveVG`, `determineStackHazardSlot`, and `orderFrameObjects`.
  - Frame base/offset selection is concentrated in `resolveFrameOffsetReference`, `getFrameIndexReference*`, `getFPOffset`, and `getStackOffset`; these encode the core FP/BP/SP decision tree.
  - Prologue/epilogue behavior is split between this file and helper emitters via `emitPrologue`/`emitEpilogue`, while this file still owns preparatory analyses and special cases such as `emitPacRetPlusLeafHardening`, `inlineStackProbe*`, and stack-tagging merge logic.
  - Callee-save packing is modeled by local `RegPairInfo` plus `computeCalleeSaveRegisterPairs`; pairing rules differ for Mach-O compact unwind, WinCFI, frame-record requirements, split SVE objects, and hazard padding.
- Dependencies/integration:
  - Depends heavily on `AArch64FunctionInfo`, `AArch64Subtarget`, `AArch64InstrInfo`, `AArch64RegisterInfo`, `MachineFrameInfo`, `CFIInstBuilder`, `WinEHFuncInfo`, and target opcode/register definitions.
  - Integrates with PEI/shrink-wrapping through overrides such as `determineCalleeSaves`, `assignCalleeSavedSpillSlots`, `processFunctionBeforeFrameFinalized`, and `processFunctionBeforeFrameIndicesReplaced`.
  - Windows unwind support is explicit: `needsWinCFI`, `insertSEH`, Win64 fixed-object sizing, funclet handling, and `getSEHFrameIndexOffset`.
  - Memory tagging optimization is handled late, before FI elimination, by `tryMergeAdjacentSTG` and `TagStoreEdit`, which rewrites adjacent MTE stack-tag stores into shorter unrolled or loop forms.
- Risks:
  - High policy density: FP/BP/SP selection, SVE scalable offsets, Win64 layout, compact unwind, and SME hazard padding interact in many branches; regressions are likely when adding new stack object kinds or unwind modes.
  - Several comments call out unsupported or conservative cases: scalable alignments `>16`, incomplete hazard coverage around VLAs/arguments/mixed-access objects, SEH offset logic for scalable vectors, and homogeneous prologue/epilogue exclusions.
  - Multiple transformations rely on exact ordering/invariants, e.g. CSI order, adjacent frame indices for pairs, contiguous SVE callee-save slots, and dead defs for tag-store merging.
- Study notes:
  - Read the top-of-file frame-layout commentary first; the later offset code mirrors those diagrams closely.
  - Good entry path: `determineCalleeSaves` -> `assignCalleeSavedSpillSlots` -> `determineSVEStackSizes` -> `resolveFrameOffsetReference` -> `spillCalleeSavedRegisters`/`restoreCalleeSavedRegisters`.
  - For platform-specific behavior, isolate Darwin/Mach-O compact unwind, Windows SEH/funclets, and SME/SVE paths separately; the file is easier to follow by those feature slices than top-to-bottom.

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64FrameLowering.h`

- Purpose: Declares the AArch64-specific `TargetFrameLowering` interface and exposes the backend’s frame-layout, unwind, spill, stack-probing, and SVE-stack APIs used by prologue/epilogue emission and PEI.
- Important symbols/config:
  - `SVEStackSizes` is the visible size carrier for split scalable vector/predicate regions.
  - Public overrides cover the full PEI lifecycle: pseudo call-frame elimination, prologue/epilogue emission, callee-save discovery/slot assignment, frame-index reference queries, shrink-wrapping support, pre-finalization hooks, and remark emission.
  - Public AArch64-specific queries include `canUseRedZone`, `needsWinCFI`, `requiresSaveVG`, `isFPReserved`, `getSEHFrameIndexOffset`, `getWinEHFuncletFrameSize`, and SVE size getters.
  - `isSupportedStackID` and `isStackIdSafeForLocalArea` make scalable vector and scalable predicate stacks first-class but exclude them from the preallocated local area.
  - Private helpers show the main internal structure: homogeneous prolog/epilog selection, hazard-slot determination, inline stack probing, SEH emission, scratch-register selection, and fixed-object sizing.
- Dependencies/integration:
  - Inherits from `TargetFrameLowering` and plugs into LLVM codegen hooks.
  - Couples directly to `AArch64FunctionInfo`, `AArch64InstrInfo`, and dedicated emitter classes through forward declarations and `friend` access.
  - The declaration surface makes clear that Windows unwind, SVE scalable objects, pointer authentication, MTE tagging remarks, and shrink-wrapping are all first-class responsibilities of this component.
- Risks:
  - API surface is broad and semantically dense; callers must respect distinctions between ordinary FI resolution, SP-preferred resolution, non-local/SEH resolution, and scalable-stack sizing.
  - Several helpers are intentionally target-policy heavy rather than generic; refactors that move behavior across `.cpp` helpers must preserve friend/private boundaries and PEI callback sequencing.
- Study notes:
  - Use this header as a map of the `.cpp`: public overrides roughly match LLVM frame-lowering phases, while private methods identify the specialized policy centers.
  - The comments on `hasSVECalleeSavesAboveFrameRecord` are especially useful for understanding why Windows changes spill order and FP placement.

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64GenRegisterBankInfo.def`

- Purpose: Defines static register-bank mapping tables and lookup helpers for AArch64 GlobalISel register-bank assignment; despite the name, this is hand-written table data plus helper logic, not generated TableGen output.
- Important symbols/config:
  - `PartMappings[]` enumerates canonical bank/bitwidth fragments: FPR 16/32/64/128/256/512 and GPR 32/64/128.
  - `ValMappings[]` encodes operand-bank breakdowns for common three-operand ops, cross-bank copies, FP extensions, and a special scalar shift case with 64-bit shift immediates.
  - `BankIDToCopyMapIdx[]` maps logical bank IDs to mapping families for copy lowering.
  - Key helpers: `getRegBankBaseIdxOffset`, `getValueMapping`, `getCopyMapping`, and `getFPExtMapping`; validation helpers (`checkPartialMap`, `checkValueMapImpl`, `checkPartialMappingIdx`) appear intended for internal consistency checks.
- Dependencies/integration:
  - Relies on `RegisterBankInfo`, `RegisterBank`, `TypeSize`, AArch64 bank IDs (`CCR`, `FPR`, `GPR`), and enum constants such as `PMI_*`, `First3OpsIdx`, `FirstCrossRegCpyIdx`, and `FPExt*Idx` that must stay synchronized with the surrounding class definition.
  - Serves as static data for `AArch64RegisterBankInfo` decision-making during GlobalISel bank selection/copy mapping rather than frame lowering or instruction emission directly.
- Risks:
  - Index arithmetic is fragile: correctness depends on table ordering matching comments and enum ranges exactly.
  - Size handling is intentionally limited: GPR copy mappings assert `Size <= 64` for cross-bank cases, and scalable types are only accepted on the FPR side with minimum size assumptions.
  - “Invalid” entries are represented by `{nullptr, 1}`, so downstream code must not treat every nonzero `NumBreakDowns` as usable without checking `BreakDown`.
- Study notes:
  - Read this as encoded policy tables plus thin index math, not as algorithmic logic.
  - The comments “must match” specific sentinel indices are critical; if modifying entries, verify all corresponding enum constants and offset formulas stay aligned.
