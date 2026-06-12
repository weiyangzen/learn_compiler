# Chunk Research: chunk_8c6adb3b176e_0004

Source path: `sources/valgrind/VEX/priv/guest_arm_toIR.c`  
Line range: 21390-23891

## Scope

This chunk covers the final large body of `disInstr_THUMB_WRK`, including late Thumb-2 data-processing, load/store, branch, exclusive-access, barrier, preload, coprocessor, VFP/NEON/media/v8 fallback decoders, decode success/failure exits, the static IT-length helper table, and the exported top-level `disInstr_ARM` dispatcher. The last part of the chunk is disabled reference/test code in comments.

## APIs And Entry Points

- `disInstr_THUMB_WRK` continues from a previous chunk and ends here. This chunk does not introduce the function signature, but it owns many final decode cases and the `decode_failure` / `decode_success` labels.
- `disInstr_ARM(...)` is the externally visible top-level disassembler entry point for ARM guests. It receives an `IRSB`, guest code pointer, encoded delta/IP, architecture metadata, endianness, and SIGILL diagnostic flag, initializes file-scope decoder globals, then delegates to `disInstr_THUMB_WRK` or `disInstr_ARM_WRK` based on the low bit of `guest_IP_ENCODED`.
- `it_length_table[256]` is a static helper table for determining how many instructions an IT instruction conditionalizes. The table itself is not used within this chunk, but is likely consumed by earlier/later-local IT-state analysis in the same file.

## Decoded Instruction Families

- Logical/test and compare shifted-register Thumb-2 forms: TST/TEQ with `compute_result_and_C_after_shift_by_imm5` and `setFlags_D1_D2_ND`; CMP/CMN with shifted operand and `setFlags_D1_D2`.
- Immediate move forms: `MOV{S}.W`, `MVN{S}.W`, `MOVW`, and `MOVT`. `MOV{S}/MVN{S}` use `thumbExpandImm_from_I0_I1`, optionally preserve/recompute carry and overflow flags, and write with `putIRegT`. `MOVT` preserves the low halfword and replaces the upper halfword.
- Single-register loads/stores: offset/pre/post indexed `reg +/- #imm8`, register offset `reg + (reg << imm2)`, and immediate/literal `imm12` forms for byte, halfword, word, signed byte, and signed halfword variants. These paths select `IRType`, `IRLoadGOp`, guarded memory helpers, PC-load branch handling, and writeback rules.
- Doubleword loads/stores: `LDRD`/`STRD` indexed forms with `imm8 << 2` addressing and two 32-bit transfers. A special store-writeback-before-transfer path handles common stack-adjusting SP stores to avoid Memcheck/dynamic-stack false positives.
- Control-flow instructions: conditional `Bcond.W`, unconditional/IT-conditional `B.W`, and table branches `TBB`/`TBH`. These compute signed offsets, enforce IT-block placement, update PC with Thumb bit set, and stop the current IRSB when control transfers.
- Bitfield, extend, byte-swap, and count instructions: `UBFX`, `SBFX`, `UXTB`, `UXTH`, `SXTB`, `SXTH`, `UXTB16`, `SXTB16`, `BFI`, `BFC`, `UXTAH`, `SXTAH`, `UXTAB`, `SXTAB`, `CLZ`, `RBIT`, `REV`, `REV16`, and `REVSH`.
- Multiply/divide and long multiply-accumulate instructions: `MUL.W`, `SDIV.W`, `UDIV.W`, `UMULL`, `SMULL`, `MLA`, `MLS`, `UMLAL`, `SMLAL`, `UMAAL`, `SMMUL{R}`, and `SMMLA{R}`. These emit VEX integer multiply/divide and 64-bit combine/split operations.
- ADR variants: PC-relative add and subtract forms using `align4(PC)` and immediate extraction from split Thumb fields.
- APSR/system register moves: `MSR apsr, reg` via `desynthesise_APSR`, and `MRS reg, apsr` via `synthesise_APSR`.
- Exclusive loads/stores: `LDREX`, `LDREXB`, `LDREXH`, `LDREXD`, `STREX`, `STREXB`, `STREXH`, and `STREXD` using `IRStmt_LLSC`. Store-exclusive results are inverted to ARM convention: destination register gets 0 on success and 1 on failure.
- Barriers and reservation cancellation: `DSB`, `DMB`, `ISB` map to `IRStmt_MBE(Imbe_Fence)`, and `CLREX` maps to `IRStmt_MBE(Imbe_CancelReservation)`.
- Hints/preloads: `PLD`, `PLDW`, `PLI`, and `NOP` generally only disassemble and do not emit meaningful memory effects.
- CP15 thread/performance registers: Thumb encodings for `TPIDRURO`, `TPIDRURW`, and `PMUSRENR` read/write VEX guest offsets or return zero for user performance-monitor enable.
- Fallback decoders: VFP CP10/CP11, NEON when `VEX_HWCAPS_ARM_NEON` is set, v6 media, and v8-specific Thumb decode when the architecture level is at least 8.

## Control Flow

The chunk is a long ordered decode cascade. Each instruction family tests `insn0`/`insn1` bitfields with `INSN0`, `INSN1`, `BITS*`, and exact masks. A valid match emits IR, prints disassembly through `DIP`, and jumps to `decode_success`; invalid or unpredictable encodings usually fall through to later decoders, eventually reaching `decode_failure`.

Conditional execution is represented by `condT`. Most normal register/memory writes pass `condT` into `putIRegT`, `storeGuardedLE`, or `loadGuardedLE`. Some guarded loads write back unconditionally after the load because the old register value was supplied as the guarded-load fallback. Branching and exclusive-access instructions first call `mk_skip_over_T32_if_cond_is_false(condT)` and then use unguarded updates because the emitted skip has already handled the failed condition path.

PC-writing loads and branches terminate the block. For load-to-PC forms, the code enforces "not in IT block except last instruction" with `gen_SIGILL_T_if_in_but_NLI_ITBlock`, emits a conditional skip if necessary, sets `condT = IRTemp_INVALID`, writes PC through `llPutIReg(15, ...)`, and sets `dres.whatNext = Dis_StopHere` plus `dres.jk_StopHere = Ijk_Boring`. Conditional branch `Bcond.W` uses an `IRStmt_Exit` for the taken edge and writes the fall-through PC before stopping.

`decode_failure` optionally prints an unhandled Thumb instruction, restores `ITSTATE` to `old_itstate`, writes PC back to the current Thumb instruction address, sets `dres.len = 0`, and returns `Ijk_NoDecode`. `decode_success` asserts a legal decoded length, advances PC for `Dis_Continue`, leaves PC untouched for `Dis_StopHere`, emits a final newline, and returns the `DisResult`.

## State And Side Effects

- Register state is read with `getIRegT`/`llGetIReg` and written with `putIRegT`/`llPutIReg`. The public `disInstr_ARM` entry point sets global `irsb`, `host_endness`, `__curr_is_Thumb`, and `guest_R15_curr_instr_notENC`.
- Condition-code state is read and written through helpers such as `mk_armg_calculate_flag_c`, `mk_armg_calculate_flag_v`, `mk_armg_calculate_condition`, `setFlags_D1_D2`, `setFlags_D1_D2_ND`, `synthesise_APSR`, and `desynthesise_APSR`.
- Memory state is changed through `storeGuardedLE`, `loadGuardedLE`, `loadLE`, and `IRStmt_LLSC`. The chunk assumes little-endian semantics for these Thumb memory/exclusive encodings by using `Iend_LE` and little-endian helpers.
- IT state is explicitly restored on failure and temporarily restored around unprivileged memory accesses (`LDRT`, `STRT`, byte/halfword variants) by writing `old_itstate` before the memory operation and `new_itstate` afterward.
- Guest miscellaneous state includes `OFFB_TPIDRURO`, `OFFB_TPIDRURW`, `OFFB_R15T`, and barrier/reservation state represented by `IRStmt_MBE`.

## Dependencies

This chunk depends heavily on earlier definitions in the same source file: decoder globals, `INSN0`/`INSN1` macros, `DIP`/`DIS`, `DisResult dres`, `condT`, `old_itstate`, `new_itstate`, `guest_R15_curr_instr_notENC`, register helpers, IT-state helpers, disassembly buffers, and integer/flag helper routines. It also depends on VEX IR constructors and enums such as `IRTemp`, `IRExpr`, `IRStmt_Exit`, `IRStmt_LLSC`, `IRStmt_MBE`, `Iop_*`, `ILGop_*`, `Ity_*`, `Ijk_*`, and `Dis_*`.

Fallback decoding relies on sibling decoder functions `decode_CP10_CP11_instruction`, `decode_NEON_instruction_ARMv7_and_below`, `decode_V6MEDIA_instruction`, `decode_V8_instruction`, and `disInstr_ARM_WRK`. Hardware/architecture decisions come from `archinfo->hwcaps`, `VEX_HWCAPS_ARM_NEON`, and `VEX_ARM_ARCHLEVEL`.

## Risks And Edge Cases

- Several comments acknowledge intentional approximations or open concerns: barriers/preloads may be emitted unconditionally despite `condT`, and doubleword exclusive accesses have explicit `FIXME` comments about assuming little-endian guest layout.
- Division by zero behavior is delegated to VEX `Iop_DivS32`/`Iop_DivU32`; this chunk does not add explicit ARM architectural divide-by-zero handling.
- PC loads and branches are sensitive to IT-block legality and block termination. Missing or misplaced `mk_skip_over_T32_if_cond_is_false` / `condT = IRTemp_INVALID` would corrupt conditional branch semantics, so these patterns are high-risk when modifying nearby code.
- Some memory paths intentionally update SP/base before a store to satisfy Memcheck and stack-growth heuristics, even though comments note it can make a faulting instruction non-restartable.
- Register validity filtering is instruction-specific and easy to get wrong: many cases disallow PC/SP differently, allow PC only for literal loads or BFC aliases, and reject overlapping writeback registers.
- Preload and hint instructions mostly only print disassembly. If a future backend wants stronger cache/prefetch modeling, these no-op decode paths would be a semantic gap.

## Unresolved Cross-Chunk References

- The opening `TST/TEQ` block begins mid-condition at line 21390, so the exact full opcode predicate and preceding neighboring decoders are in the previous chunk.
- `disInstr_THUMB_WRK` setup, local variables, Thumb instruction fetch/decode prelude, IT-state computation, and macro definitions are outside this chunk.
- `it_length_table` is defined here but its consumers appear outside this chunk.
- `disInstr_ARM` delegates ARM-mode decoding to `disInstr_ARM_WRK`, whose implementation is outside this chunk.
- Helper implementations for register access, flag synthesis/desynthesis, guarded memory operations, condition skips, VFP/NEON/media/v8 decode, bit reversal/byte reversal, rotate, and Thumb immediate expansion are outside this chunk.
- Commented reference/test code at the end mentions VFP comparison conversion and SIMD interleave helpers handled elsewhere in the file; it is not active code in this chunk.
