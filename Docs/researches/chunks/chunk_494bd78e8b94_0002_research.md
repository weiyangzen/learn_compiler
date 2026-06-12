# Chunk Research: chunk_494bd78e8b94_0002

Source: `sources/llvm-project/lldb/source/Plugins/Instruction/ARM/EmulateInstructionARM.cpp`
Line range: 8501-14492

## Scope Note

This chunk starts inside `EmulateUXTB`; its function signature and leading pseudocode comments are immediately before the requested range at lines 8491-8500. The chunk then covers the rest of the instruction-emulation implementation, the ARM and Thumb opcode dispatch tables, architecture/setup/read/evaluate helpers, test support, function-entry unwind creation, and ARM single-step breakpoint sizing. The file ends at line 14492, so there are no later in-file implementation chunks.

## APIs Covered

- `EmulateUXTB` tail, `EmulateUXTH`: zero-extend byte/halfword after optional ROR, write destination core register with `eContextRegisterLoad`.
- `EmulateRFE`: return-from-exception load of CPSR and PC from memory, plus optional base writeback.
- Data-processing emulators: `EmulateEORImm`, `EmulateEORReg`, `EmulateORRImm`, `EmulateORRReg`, `EmulateRSBImm`, `EmulateRSBReg`, `EmulateRSCImm`, `EmulateRSCReg`, `EmulateSBCImm`, `EmulateSBCReg`, `EmulateSUBImmThumb`, `EmulateSUBImmARM`, `EmulateSUBSPReg`, `EmulateADDRegShift`, `EmulateSUBReg`.
- Flag-only test emulators: `EmulateTEQImm`, `EmulateTEQReg`, `EmulateTSTImm`, `EmulateTSTReg`.
- Memory/exclusive/data-pair emulators: `EmulateSTREX`, `EmulateSTRBImmARM`, `EmulateSTRImmARM`, `EmulateLDRDImmediate`, `EmulateLDRDRegister`, `EmulateSTRDImm`, `EmulateSTRDReg`.
- VFP/Advanced SIMD emulators: `EmulateVLDM`, `EmulateVSTM`, `EmulateVLDR`, `EmulateVSTR`, `EmulateVLD1Multiple`, `EmulateVLD1Single`, `EmulateVST1Multiple`, `EmulateVST1Single`, `EmulateVLD1SingleAll`.
- Exception-return helper: `EmulateSUBSPcLrEtc`.
- Decode dispatch APIs: `GetARMOpcodeForInstruction`, `GetThumbOpcodeForInstruction`.
- Architecture/instruction lifecycle APIs: `SetArchitecture`, `SetInstruction`, `ReadInstruction`, `EvaluateInstruction`, `GetInstructionCondition`, `TestEmulation`.
- Architectural helpers: `ArchVersion`, `ConditionPassed`, `CurrentCond`, `InITBlock`, `LastInITBlock`, `BadMode`, `CurrentModeIsPrivileged`, `CPSRWriteByInstr`, `BranchWritePC`, `BXWritePC`, `LoadWritePC`, `ALUWritePC`, `CurrentInstrSet`, `SelectInstrSet`, `UnalignedSupport`, `AddWithCarry`, `ReadCoreReg`, `WriteCoreRegOptionalFlags`, `WriteFlags`.
- Miscellaneous exported behavior: `CreateFunctionEntryUnwind` and `ARMSingleStepBreakpointLocationsPredictor::GetBreakpointSize`.

## Control Flow

Most instruction emulators follow a common pattern: check `ConditionPassed(opcode)`, decode encoding-specific fields with `Bits32`/`Bit32`, reject invalid or unpredictable encodings with `return false`, read core/extension registers or memory, compute the architectural result, populate an `EmulateInstruction::Context`, then write registers, flags, PC, or memory. If the condition fails, they generally return `true` without state changes.

Data-processing instructions decode ARM/Thumb immediate or shifted-register operands, often redirecting architecturally aliased encodings to other emulators. Examples include EOR-to-TEQ, ORR-to-MOV, SUB-to-CMP/ADR/SUB-SP, and PC-with-S handling to `EmulateSUBSPcLrEtc`. Arithmetic results use `AddWithCarry` for carry/overflow synthesis and `WriteCoreRegOptionalFlags` for ordinary register writes, PC writes, and optional APSR updates.

Memory instructions compute `offset_addr`, effective `address`, and optional writeback according to index/add/writeback bits. Loads use `MemARead` or `MemURead`, stores use `MemAWrite` or `MemUWrite`, and contexts distinguish stack-like operations, register loads/stores, base-register adjustment, and PC adjustment. Dual-register loads/stores perform two word transfers at `address` and `address + 4`.

VFP/Advanced SIMD flows decode register lists, element sizes, alignments, and writeback modes. `VLDM`/`VSTM` and `VLDR`/`VSTR` handle single (`S`) and double (`D`) registers, assembling or splitting 64-bit values with host target byte order. `VLD1`/`VST1` variants operate lane-by-lane over `D` registers with alignment checks and optional base writeback.

The dispatch tables are linear static arrays. `GetARMOpcodeForInstruction` and `GetThumbOpcodeForInstruction` return the first entry whose mask/value matches and whose `variants` include the active `arm_isa`. Table ordering is part of decode correctness; comments call out ambiguity-sensitive entries such as branch and RFE before broader LDM patterns.

`EvaluateInstruction` selects the table by `m_opcode_mode`, sets `m_ignore_conditions`, reads CPSR when needed, optionally snapshots PC, invokes the decoded member-function callback, advances ITSTATE for Thumb IT blocks, and auto-advances PC only if the callback did not change it.

## State and Side Effects

- Core state is read/written through LLDB register callbacks using both DWARF register numbers (`dwarf_r0`, `dwarf_sp`, `dwarf_pc`, `dwarf_cpsr`, `dwarf_s0`, `dwarf_d0`) and generic register IDs (`LLDB_REGNUM_GENERIC_PC`, `SP`, `RA`, `FLAGS`).
- `m_opcode_mode`, `m_opcode_cpsr`, `m_new_inst_cpsr`, `m_ignore_conditions`, `m_it_session`, `m_arch`, and `m_arm_isa` are the main internal state variables touched in this chunk.
- `CPSRWriteByInstr` mutates `m_opcode_cpsr` directly, while `WriteFlags` stages updates in `m_new_inst_cpsr` and writes generic flags only when changed.
- PC writes are centralized through `BranchWritePC`, `BXWritePC`, `LoadWritePC`, and `ALUWritePC`; `BXWritePC` can also stage/write CPSR T-bit changes and annotate context ISA.
- Memory side effects occur through `MemAWrite`/`MemUWrite`; load side effects include register writes and optional writeback.
- `TestEmulation` swaps callbacks to `EmulationStateARM` pseudo-memory/register hooks and compares post-emulation state to test data.

## Dependencies

- Bit and immediate helpers: `Bits32`, `Bit32`, `Bits64`, `BitIsSet`, `BitIsClear`, `SetBit32`, `UnsignedBits`, `ThumbExpandImm`, `ThumbExpandImm_C`, `ThumbImm12`, `ARMExpandImm`, `ARMExpandImm_C`.
- Shift/rotate helpers and enums: `ROR`, `Shift`, `Shift_C`, `DecodeImmShiftThumb`, `DecodeImmShiftARM`, `DecodeRegShift`, `ARM_ShifterType`, `SRType_LSL`.
- Register/memory APIs inherited from `EmulateInstruction`: `ReadRegisterUnsigned`, `WriteRegisterUnsigned`, `GetRegisterInfo`, `MemARead`, `MemAWrite`, `MemURead`, `MemUWrite`, context setters.
- ARM constants/enums: `ARMEncoding`, `Mode`, `ARMOpcode`, `ARMv*` variant masks, VFP/AdvancedSIMD feature masks, CPSR masks/positions, `SP_REG`, `LR_REG`, `PC_REG`.
- LLDB/LLVM types: `ArchSpec`, `Address`, `Target`, `Opcode`, `Stream`, `OptionValueDictionary`, `OptionValueSP`, `UnwindPlan`, `llvm::StringRef`, `llvm::Expected`, `llvm::createStringError`, `llvm::AddOverflow`, `llvm::Triple`.
- Earlier chunks define many callbacks referenced by the opcode tables, including push/pop, loads/stores, shifts, compares, branch helpers, MOV/MVN/BIC/ADC/ADD/AND/CMP/CMN, and stack-specific instructions.

## Risks and Notable Behaviors

- `EmulateSTREX` models exclusive monitors as always passing and appears to write the success status to `dwarf_r0 + t` instead of `dwarf_r0 + d`. Architecturally STREX should store the status in `Rd`; this is a likely behavioral defect.
- Several ARM paths call `EmulateSUBSPcLrEtc(opcode, encoding)` without returning its result in `EmulateSUBSPReg` and `EmulateSUBReg`. If those calls are intended as decode redirections, execution continues afterward, which may cause extra writes or failure masking.
- `EmulateVLD1Single` reads memory with `MemURead(context, address, esize, ...)` where `esize` is bits, while nearby code uses byte counts (`ebytes`). It also writes the modified vector to `dwarf_r0 + d` instead of `dwarf_d0 + d`, and combines with `masked_reg & element` rather than OR-ing the inserted element into the masked register. These are high-risk lane update issues.
- In `EmulateVLD1Single` and `EmulateVST1Single`, several checks named as `index_align<n> != '0'` use `BitIsClear(...)` to reject zero bits, which appears inverted relative to the comment.
- `EmulateVLD1Multiple` decodes `n = Bits32(opcode, 19, 15)`, a five-bit field, while adjacent VLD/VST variants use `Bits32(opcode, 19, 16)`. This can select an invalid core register number and likely diverges from the ARM encoding.
- `EmulateSUBSPcLrEtc` declares `code` but only initializes it for T1 and A1. The A2 register-form path sets `register_form = true` but does not assign `code`, so the later switch may read an uninitialized value.
- `EmulateSUBSPcLrEtc` cannot access SPSR and intentionally reads CPSR as a substitute before `CPSRWriteByInstr`; this is documented in-code as an emulation compromise and is architecturally incomplete for real exception return.
- Many contexts dereference `std::optional<RegisterInfo>` from `GetRegisterInfo` without checking engagement. If register metadata is missing, these paths can crash rather than returning `false`.
- `AddWithCarry` uses signed casts in carry-out calculations. The comments include a disabled unsigned-sum comparison; carry behavior should be validated against ARM edge cases.
- VFP/Advanced SIMD instructions do not call explicit VFP/SIMD enable checks despite pseudocode comments such as `CheckVFPEnabled(TRUE)` and `CheckAdvSIMDEnabled()`.
- Opcode table ordering is correctness-sensitive. Existing comments document some constraints, but adding broader masks before narrower aliases could silently alter decoding.

## Unresolved Cross-Chunk References

- The first part of `EmulateUXTB` is outside this chunk, including its signature and setup comments before line 8501.
- Many opcode-table callbacks point to implementations earlier in the file, outside this chunk: prologue/epilogue stack emulation, most ordinary load/store forms, branch forms, MOV/MVN/BIC/ADC/ADD/AND/CMP/CMN, and shift/rotate helpers.
- Helper declarations, constants, enums, register-number aliases, and class fields are in headers or earlier chunks, especially the definitions of `ARMOpcode`, `ARMEncoding`, CPSR masks, register constants, and `ITSession`.
- The real semantics of `MemARead`/`MemURead`, callback behavior, and `EmulateInstruction::Context` interpretation are external to this file or outside the requested range.
- Tests that exercise these exact instruction emulators are not visible in this chunk; `TestEmulation` provides harness behavior but not test cases.
