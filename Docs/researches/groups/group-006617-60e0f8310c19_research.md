## `sources/llvm-project/llvm/lib/Target/X86/X86FrameLowering.cpp`

Implements most of X86 frame lowering for LLVM `MachineFunction`s: prologue/epilogue emission, stack-pointer adjustment, callee-save layout, DWARF/Windows unwind metadata, stack probing, segmented-stack/HiPE special prologues, and frame/base-pointer recovery logic.

Important symbols and logic:
- `X86FrameLowering::X86FrameLowering` caches subtarget-derived invariants: `SlotSize`, `Is64Bit`, `IsLP64`, `Uses64BitFramePtr`, `StackPtr`.
- Frame-shape predicates drive later lowering: `hasReservedCallFrame`, `canSimplifyCallFramePseudos`, `needsFrameIndexResolution`, `hasFPImpl`, `has128ByteRedZone`, `isWin64Prologue`, `needsDwarfCFI`.
- Stack adjust helpers are central: `emitSPUpdate`, `BuildStackAdjustment`, `mergeSPUpdates`, `mergeSPAdd`, `BuildStackAlignAND`. They choose `LEA` vs `ADD/SUB`, split huge adjustments, optionally use `push/pop`, and preserve `EFLAGS` constraints.
- Stack probing is split between helper-call and inline forms: `emitStackProbe`, `emitStackProbeCall`, `emitStackProbeInline*`, including a special CFG-expanding CoreCLR Win64 path and generic block/loop probing paths.
- `emitPrologue` and `emitEpilogue` are the main integration points. They coordinate red-zone elision, Win64 SEH restrictions, DWARF CFI, stack realignment, Swift async frame tagging, interrupt handlers, funclets, tail-call reserve areas, callee-save pushes/pops, and AMX `TILERELEASE`.
- Callee-save handling is distributed across `assignCalleeSavedSpillSlots`, `spillCalleeSavedRegisters`, `restoreCalleeSavedRegisters`, with push2/pop2 support and WinEH XMM slot bookkeeping.
- Addressing and unwind helpers: `getFrameIndexReference*`, `getWin64EHFrameIndexRef`, `getPSPSlotOffsetFromSP`, `getWinEHFuncletFrameSize`, `getWinEHParentFrameOffset`, `BuildCFI`, `emitCalleeSavedFrameMoves*`.
- Late repair paths handle exceptional cases: `spillFPBP*` saves/restores FP/BP around inline asm or calls that clobber them; `restoreWin32EHStackPointers*` repairs Win32 EH parent/funclet state.

Dependencies and integration role:
- Deeply tied to `X86Subtarget`, `X86InstrInfo`, `X86RegisterInfo`, `X86MachineFunctionInfo`, `MachineFrameInfo`, `MachineBasicBlock`, `MachineRegisterInfo`, `WinEHFuncInfo`, and MC CFI/unwind instruction builders.
- This is backend glue between target ABI/subtarget policy and the generic CodeGen pipeline. Many later passes assume its stack layout and CFI side effects are correct.

Risks:
- Extremely stateful and ABI-sensitive. Small changes can silently break unwind info, Win64 legal epilogues, funclets, or stack probing.
- Many branches depend on subtle liveness/flag conditions (`EFLAGS`, live-ins, reserved-call-frame state, x32 vs LP64, Win32 vs Win64).
- CFG-mutating probe/segmented-stack/HiPE paths create and splice `MachineBasicBlock`s; correctness depends on successor/live-in recomputation.
- Comments indicate known limitations: shrink-wrapping restrictions, some unsupported large-code-model thunk combinations, and assumptions about nearby CFI placement in `mergeSPUpdates`.

Study notes:
- Read in this order: stack-adjust helpers, `emitPrologue`, `emitEpilogue`, frame-index reference helpers, then special cases (WinEH, probes, segmented stack, FP/BP spill repair).
- Track three “base” notions separately: architectural SP, FP, and optional base pointer; much of the file is choosing which one is authoritative for a given object or ABI state.
- Watch for x32: `Is64Bit` can be true while `Uses64BitFramePtr` is false.

## `sources/llvm-project/llvm/lib/Target/X86/X86FrameLowering.h`

Declares the X86-specific `TargetFrameLowering` subclass and exposes the API surface used by the X86 backend and generic frame-lowering pipeline.

Important symbols/configuration:
- Cached fields mirror subtarget invariants used across lowering: `STI`, `TII`, `TRI`, `SlotSize`, `Is64Bit`, `IsLP64`, `Uses64BitFramePtr`, `StackPtr`.
- Public overrides define the backend contract: prologue/epilogue emission, callee-save assignment/spill/restore, frame index resolution, call-frame pseudo elimination, segmented stack/HiPE hooks, shrink-wrapping checks, CFA/frame-base reporting, and pre-finalization hooks.
- Helper API shows the file’s internal decomposition: stack probing (`emitStackProbe*`), CFI emission (`BuildCFI`, `emitCalleeSavedFrameMoves*`), stack adjustment (`emitSPUpdate`, `BuildStackAdjustment`, `mergeSPUpdates`, `mergeSPAdd`, `BuildStackAlignAND`), WinEH helpers, FP/BP spill repair, and catchret materialization.

Dependencies and integration role:
- Depends on LLVM CodeGen core types (`MachineFunction`, `TargetFrameLowering`, `MachineInstrBuilder`, `MCCFIInstruction`) plus forward-declared X86 target components.
- Serves as the main interface between generic LLVM frame-lowering logic and X86-specific ABI/subtarget implementation in the `.cpp`.

Risks:
- The public/private split matters: several helpers are effectively part of backend-internal protocol, so signature changes ripple into multiple X86 lowering paths.
- Template `mergeSPUpdates` assumes callers understand nearby instruction/CFI layout; misuse would be easy.

Study notes:
- The header is a good map of responsibilities before reading the `.cpp`.
- Pay attention to which methods are `override` versus X86-only helpers; that separates generic pipeline entry points from local subroutines.

## `sources/llvm-project/llvm/lib/Target/X86/X86GenRegisterBankInfo.def`

Defines static register-bank partial mappings and value mappings for X86 GlobalISel register bank selection. It is manually maintained despite the name suggesting generated content.

Important symbols/configuration:
- `PartMappings[]` maps bit-width slices to banks: GPR (`8/16/32/64`), vector/FP register bank `VECR` (`32/64/128/256/512`), and x87-style `PSR` (`32/64/80`).
- `PartialMappingIdx` and `ValueMappingIdx` provide stable indices for clients.
- `ValMappings[]` uses `INSTR_3OP` and `BREAKDOWN` macros to create repeated 3-operand mappings, one mapping per operand, for common binary/ternary instruction forms.
- `getValueMapping` currently only supports up to 3 operands and contiguous indices from `PMI_GPR8` through `PMI_PSR80`; everything else hits `llvm_unreachable`.

Dependencies and integration role:
- Consumed by `X86RegisterBankInfo` implementation via `GET_TARGET_REGBANK_INFO_*` include patterns.
- Encodes how LLT-like value sizes are associated with X86 register banks during GlobalISel bank selection.

Risks:
- The file is hand-written and index-sensitive. The comments around `ValMappings` indices look inconsistent for the PSR entries, so changes require careful recounting.
- `getValueMapping` is intentionally narrow; new multi-operand patterns or mixed-bank instructions will need more than this table.
- Macro/include-guard style means errors surface at include sites, not here.

Study notes:
- Treat `PartialMappingIdx` ordering as ABI-like within this file; `ValueMappingIdx` depends on `Idx * 3`.
- The three-bank model here is coarse: GPR, vector/SSE/AVX, and x87 pseudo-stack registers.

## `sources/llvm-project/llvm/lib/Target/X86/X86GlobalBaseReg.cpp`

Implements the pass that materializes the PIC global base register for X86 functions that need one, mainly for 32-bit PIC and some 64-bit GOT setups.

Important symbols/configuration:
- `X86GlobalBaseRegLegacy` is the legacy `MachineFunctionPass`; `X86GlobalBaseRegPass::run` is the new-pass-manager entry point. Both forward to `initGlobalBaseReg`.
- `initGlobalBaseReg` is the real implementation. It exits unless the target is position-independent and `X86MachineFunctionInfo::getGlobalBaseReg()` is nonzero.
- 64-bit lowering:
  - Large code model: builds `LEA` of PIC base symbol, `MOV64ri` of `_GLOBAL_OFFSET_TABLE_` with `MO_PIC_BASE_OFFSET`, then `ADD64rr`.
  - Other code models: single RIP-relative `LEA64r` of `_GLOBAL_OFFSET_TABLE_`.
- 32-bit lowering:
  - Uses `MOVPC32r` to materialize PC.
  - For GOT PIC style, follows with `ADD32ri` of `_GLOBAL_OFFSET_TABLE_` using `MO_GOT_ABSOLUTE_ADDRESS`.
- The pass preserves CFG only; it inserts instructions at the start of the first MBB.

Dependencies and integration role:
- Uses `X86TargetMachine`, `X86Subtarget`, `X86InstrInfo`, `X86MachineFunctionInfo`, and `MachineRegisterInfo`.
- This is a narrow codegen-preparation pass enabling later PIC-addressed references to rely on a valid global base register.

Risks:
- Behavior is tightly coupled to PIC style, code model, and 32/64-bit mode.
- Large-code-model logic assumes specific symbol forms and temporary virtual register usage; relocation semantics are easy to break.
- The operand on `MOVPC32r` is intentionally “ignored by asm printer” and used by JIT paths, so it has hidden non-obvious consumers.

Study notes:
- Read this alongside any X86 PIC/GOT lowering that consumes `GlobalBaseReg`; this file only initializes the register, not its later uses.
- The distinction between `PC`, `GlobalBaseReg`, and temporary `PBReg`/`GOTReg` is central to understanding the generated sequences.
