# Chunk Research: chunk_ef3b354f1379_0001

Source: `sources/valgrind/VEX/priv/guest_arm64_toIR.c`
Line range: 1-7315

## Scope

This chunk covers the opening 7315 lines of Valgrind/VEX's ARM64 guest-to-IR translator. It includes file-level limitations and special-instruction notes, global translation state, IR construction helpers, guest register accessors, condition-code/flag helpers, integer data-processing decoders, vector interleave/deinterleave math helpers, and most of the load/store decoder. The chunk ends inside the ARMv8.1 LSE compare-and-swap decoder, immediately after emitting the beginning of an `IRStmt_CAS`.

## APIs And Entry Points

- File-global translator state:
  - `host_endness` records host endianness for SIMD/FP lane offsets.
  - `guest_PC_curr_instr` records the address of the currently translated instruction.
  - `irsb` is the active `IRSB*` receiving generated VEX IR.
- Instruction bit helpers:
  - `getUIntLittleEndianly` fetches AArch64 instruction words from bytes.
  - `sx_to_64`, `BITS2` through `BITS12`, and `SLICE_UInt` implement sign extension and bitfield extraction.
- IR construction helpers:
  - Constant/read/temp helpers: `mkV128`, `mkU64`, `mkU32`, `mkU16`, `mkU8`, `mkU`, `mkexpr`, `newTemp`, `newTempV128`, and `newTempsV128_*`.
  - Expression/statement helpers: `unop`, `binop`, `triop`, `qop`, `loadLE`, `storeLE`, `stmt`, and `assign`.
  - Type-dispatched IROp selectors for integer, floating, vector arithmetic, vector compares, saturating/narrowing shifts, lane concatenation/interleave, and floating vector min/max/add.
- Guest state accessors:
  - Integer register helpers map AArch64 register numbers to `VexGuestARM64State` offsets and handle register 31 as either SP or zero register depending on context.
  - Q-register helpers read/write whole V128 registers, low lanes, high 64-bit halves, and arbitrary lanes using `host_endness == VexEndnessLE`.
  - `mk_get_IR_rounding_mode` extracts FPCR rounding bits and converts ARM encoding to VEX IR rounding mode encoding.
- Condition and flag APIs:
  - `nameARM64Condcode`/`nameCC` provide trace names.
  - `mk_arm64g_calculate_condition_dyn`, `mk_arm64g_calculate_condition`, `mk_arm64g_calculate_flag_c`, and `mk_arm64g_calculate_flags_nzcv` emit helper calls to `arm64g_*` condition/flag calculation functions.
  - `setFlags_D1_D2_ND`, `setFlags_ADD_SUB`, `setFlags_ADC_SBC`, `setFlags_ADD_SUB_conditionally`, `setFlags_LOGIC`, and `setFlags_COPY` maintain the lazy CC thunk fields.
- Decoder entry points in this chunk:
  - `dis_ARM64_data_processing_immediate` handles immediate arithmetic, PC-relative addressing, logical immediates, move-wide immediates, bitfield moves, and extracts.
  - `dis_ARM64_data_processing_register` handles shifted/extended register arithmetic, ADC/SBC, logical register ops, multiply/divide variants, conditional select/compare, shifts, bit/byte reversal, CLZ/CLS, CRC32, and related integer data-processing forms.
  - `dis_ARM64_load_store` handles many integer, SIMD/FP, structure, exclusive, acquire/release, prefetch, LSE atomic, and the beginning of CAS load/store encodings.

## Control Flow

- The helper layer is intentionally thin: most functions allocate temps, emit one or more `IRStmt`s into the global `irsb`, and return `IRExpr*` or `IRTemp` values for decoder routines to compose.
- Decoders follow a sequential pattern:
  - Define `INSN(hi, lo)` as a local bit-slice macro.
  - Test major opcode bit patterns in ARM encoding order.
  - Validate illegal combinations and fall through when not matched.
  - Build VEX IR for the instruction and return `True`.
  - On complete failure, optionally print a `sigill_diag` diagnostic and return `False`.
- `dis_ARM64_data_processing_immediate` flow:
  - ADD/SUB immediate computes an immediate shifted by 0 or 12, writes either SP/ZR form depending on flag setting, and updates flags for `ADDS/SUBS`.
  - ADR/ADRP computes PC-relative constants using `guest_PC_curr_instr`.
  - Logical immediates call `dbm_DecodeBitMasks`; `ANDS` additionally updates lazy flags.
  - MOVZ/MOVN/MOVK either replace the destination or merge a 16-bit lane into the old destination.
  - Bitfield instructions use `DecodeBitMasks`, special-case common ASR/LSR/LSL and sign-extension aliases, otherwise build the generic rotated/masked/extended form.
  - EXTR concatenates two registers conceptually by combining shifts from source-high and source-low.
- `dis_ARM64_data_processing_register` flow:
  - Uses `getShiftedIRegOrZR` for shifted second operands; callers reject illegal ROR where required.
  - Arithmetic and logic register ops share type-dispatched helpers and only update flags for flag-setting encodings.
  - ADC/SBC materialize the old carry with `mk_arm64g_calculate_flag_c`.
  - Conditional selects and conditional compares use `mk_arm64g_calculate_condition` and `IRExpr_ITE`.
  - CRC32 variants dispatch through arrays of helper function pointers/names and emit CCall IR.
- Vector structure load/store flow:
  - Full-width interleave/deinterleave helpers rearrange 1-4 vectors for ST1-ST4 and LD1-LD4 over 128-bit lanes.
  - Half-width wrappers duplicate lanes into V128, call the full-width helpers at the next lane size, then halve results with CatEven-style ops.
  - Multiple-structure loads/stores use those helpers around a sequence of contiguous memory transfers and then optionally update the base register.
- Load/store control flow:
  - `gen_indexed_EA` validates register-offset addressing encodings and returns `IRTemp_INVALID` on unhandled/invalid combinations.
  - Ordinary loads/stores compute transfer address temps, perform loads/stores with widening or narrowing helpers, and handle SP stack-alignment checks only as FIXME comments.
  - Pre/post-indexed and pair forms compute both transfer address and writeback address. Some stack stores with negative pre-index update SP before the memory access for Memcheck/stack-growth behavior.
  - Exclusive and LSE atomics check alignment with `gen_SIGBUS_if_not_XX_aligned`, optionally emit memory fences, and lower either to `IRStmt_LLSC` or a fallback state-machine/CAS sequence depending on `abiinfo->guest__use_fallback_LLSC`.
  - LSE arithmetic atomics emit load, operation, CAS, optional fences, and an exit back to `guest_PC_curr_instr` to retry when the CAS observed value differs.

## State And Data Model

- Guest architectural state is represented by `VexGuestARM64State` offsets:
  - General registers `guest_X0` through `guest_X30`, `guest_XSP`, `guest_PC`.
  - Lazy flags `guest_CC_OP`, `guest_CC_DEP1`, `guest_CC_DEP2`, `guest_CC_NDEP`.
  - FP/SIMD state `guest_Q0` through `guest_Q31`, `guest_FPCR`, `guest_QCFLAG`.
  - Atomic fallback state `guest_LLSC_SIZE`, `guest_LLSC_ADDR`, `guest_LLSC_DATA_LO64`, and `guest_LLSC_DATA_HI64`.
- Register 31 is context-sensitive:
  - `orSP` helpers map it to SP.
  - `orZR` helpers read zero and ignore writes.
  - This distinction is central to arithmetic, load/store addressing, and trace formatting.
- Integer 32-bit writes are modeled as zero-extending writes into the underlying 64-bit guest register.
- Q-register lane access is modeled by byte offsets into `VexGuestARM64State`; this chunk assumes little-endian host layout for lane offset calculations.
- Lazy condition-code state stores enough operands/opcode data for later helper calls rather than eagerly calculating NZCV for most arithmetic.
- Atomic fallback state models the guest LL/SC reservation in guest state. Load-linked stores size/address/data, and store-conditional clears size, checks reservation properties, performs CAS, and writes success/failure status.
- Memory accesses in this chunk are explicitly little-endian through `loadLE`, `storeLE`, `IRStmt_LLSC(Iend_LE, ...)`, and `IRStmt_CAS(... Iend_LE ...)`.

## Dependencies

- VEX headers and core APIs:
  - `libvex_basictypes.h`, `libvex_ir.h`, `libvex.h`, `libvex_guest_arm64.h`.
  - `main_util.h`, `main_globals.h`, `guest_generic_bb_to_IR.h`, and `guest_arm64_defs.h`.
- VEX IR constructors and utilities:
  - `IRExpr_*`, `IRStmt_*`, `IRConst_*`, `newIRTemp`, `addStmtToIRSB`, `typeOfIRExpr`, `typeOfIRTemp`, `sizeofIRType`, `integerIRTypeOfSize`, `mkIRExprVec_*`, `mkIRExprCCall`, `mkIRCAS`.
- ARM64 guest helper functions declared elsewhere:
  - Condition/flag helpers: `arm64g_calculate_condition`, `arm64g_calculate_flag_c`, `arm64g_calculate_flags_nzcv`.
  - CRC helpers: `arm64g_calc_crc32b/h/w/x` and `arm64g_calc_crc32cb/ch/cw/cx`.
- ABI/config dependencies:
  - `VexAbiInfo` supplies `guest__use_fallback_LLSC`.
  - `DisResult` and `Dis_HintVerbose` are used by decoders to report success and verbose hints.
- Runtime effects:
  - `IRStmt_Exit` uses `Ijk_SigBUS` for misaligned atomic accesses and `Ijk_Boring` for retry/continuation control flow.
  - `IRStmt_MBE(Imbe_Fence)` models acquire/release barriers.
- Debug output uses global `vex_traceflags`, `VEX_TRACE_FE`, `vex_printf`, and `vex_sprintf` through `DIP`/`DIS`.

## Risks And Edge Cases

- The file-level comments list known correctness limitations for NaN-sensitive FP min/max comparisons, FMULX, multiply-add double rounding, FRINTX inexact flags, and FCVTXN round-to-odd. Those limitations are visible at the file start but most affected FP decoders are outside this chunk.
- The special Valgrind preamble instructions are documented here but decoded later outside this chunk; cross-chunk behavior must match the four documented post-preamble words.
- `setFlags_D1_D2_ND` has suspicious assertions written as `typeOfIRTemp(irsb->tyenv, t_dep1 == Ity_I64)` and similarly for other temps. As written, the equality expression is passed as the temp argument, so this deserves verification against the actual macro/API behavior.
- `offsetQRegLane` asserts `host_endness == VexEndnessLE`; non-little-endian hosts are not handled for SIMD/FP sub-register access in this chunk.
- Many decode paths use `vassert` for impossible or invalid internal cases, so malformed instructions that slip past validation can abort translation rather than return `False`.
- Stack-pointer alignment checks are repeatedly marked `FIXME generate stack alignment check` for load/store addressing through SP.
- Several disassembly strings appear inconsistent with AArch64 terminology in indexed addressing (`uxtx`/`sxtx` printed for 32-bit extended forms) and could be cosmetic trace issues.
- `gen_indexed_EA` intentionally rejects some "ATC" or unverified cases even if possibly architecturally valid.
- Pair loads/stores reject some writeback-overlap combinations and load-same-register pairs, but behavior for all ARM constrained-unpredictable cases is not fully documented here.
- Early SP writeback for negative stack stores is deliberate but subtle; wrong ordering would affect Memcheck stack checks and stack-extension behavior.
- Exclusive fallback lowering is complex and depends on scheduler code clearing `guest_LLSC_SIZE` when a thread is scheduled. That scheduler behavior is outside this chunk.
- Atomic LSE lowering retries by exiting to the current instruction address after CAS failure; correctness depends on the dispatcher re-executing the instruction and preserving the intended memory-barrier placement.
- LSE atomic acquire barrier is skipped when `tt == 31` in this implementation; confirm against ARM semantics for no-return-register forms.
- The chunk ends mid-CAS for LSE compare-and-swap, so final CAS result handling and register update semantics are not visible here.

## Unresolved Cross-Chunk References

- `dis_ARM64_load_store` continues after line 7315. The CAS decoder beginning at lines 7283-7315 is incomplete in this chunk; the emitted CAS statement, barriers, old-value writeback, tracing, and return/fallthrough logic must be confirmed in the next chunk.
- Top-level dispatch functions (`disInstr_ARM64_WRK` and `disInstr_ARM64`) are outside this chunk, so how these decoder blocks are ordered relative to branch/misc and SIMD/FP decoders is unresolved here.
- Branch, system, special Valgrind preamble, and IR injection decoding is outside the chunk even though the opening comments document special instructions.
- Most SIMD/FP arithmetic decoders are outside this chunk. This chunk provides many vector and FP helper APIs that are referenced later but does not show their main consumers.
- Helper functions from `guest_arm64_defs.h` and other VEX files provide condition-code calculations, CRC calculations, guest layout definitions, and ABI fields; this chunk only shows their calls.
- Scheduler cooperation for fallback LL/SC reservation clearing is referenced in comments but implemented outside this source range.
- Any final per-file summary and checklist state are intentionally outside this worker report.
