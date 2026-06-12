# Chunk Research: chunk_002fec4cc996_0001

Source path: `sources/valgrind/VEX/priv/guest_ppc_toIR.c`
Line range: 1-7199

## Scope

This chunk is the opening slice of Valgrind VEX's PowerPC front end. It contains the file header, architecture notes, global translator state, guest-state offset macros, bitfield extractors, IR construction helpers, guest register accessors, condition-code and XER helpers, prefix-instruction helpers, several floating-point/vector/decimal support helpers, transactional-memory helpers, and the first integer instruction decoders.

The visible executable decoding logic begins at `dis_byte_reverse`, continues through integer multiply-add, prefixed `addi`, and most of `dis_int_arith`, then enters `dis_modulo_int`. The requested range ends mid-expression in the first modulo case at line 7199, so modulo translation is only partially visible.

## APIs And Helpers Defined

- File-wide translator state: `host_endness`, `guest_code`, `guest_CIA_bbstart`, `guest_CIA_curr_instr`, `irsb`, `mode64`, and `OV32_CA32_supported`. These are set by outer translation code later in the file and read throughout this chunk.
- Host ABI helper: `fnptr_to_fnentry()` normalizes C helper function pointers for ppc64 function-descriptor ABIs before creating VEX C calls or dirty helpers.
- Instruction-size and prefix constants: `WORD_INST_SIZE`, `PREFIX_INST_SIZE`, `PREFIX_INST`, `pType0` through `pType3`, `PREFIX_CHECK`, and `ISA_3_1_PREFIX_CHECK`.
- Debug-print macros: `DIP`, `pDIP`, `DIPp`, `DIPn`, and `DIS`, all gated by `vex_traceflags & VEX_TRACE_FE`.
- Guest-state offset macros: `OFFB_*` values map abstract guest fields to `VexGuestPPC32State` or `VexGuestPPC64State` offsets through `offsetofPPCGuestState`.
- Instruction field extractors: `ifieldOPC`, `ifieldOPClo*`, register extractors for GPR/VSX/prefix forms, immediate extractors, prefix type extraction, and sign-extension helpers.
- IR construction wrappers: `stmt`, `newTemp`, `assign`, `store`, `load`, `stmt_load`, `unop`, `binop`, `triop`, `qop`, `mkexpr`, `mkU*`, `mkV128`, boolean combinators, size-polymorphic operations, and narrowing/widening helpers.
- Vector packing/unpacking helpers: expansion of byte/halfword lanes, `breakV128to4x*`, `mkV128from*`, vector field extraction/insertion, odd-lane multiply macros, saturating narrow helpers, 128-bit comparisons, byte extraction from conceptual V256 pairs, and unsigned V128 compare for 32-bit mode.
- Guest register accessors: GPR, FPR/decimal FPR, vector, VSX, F128, CR fields, XER bits, FPSCR/C/FPCC, special registers via `PPC_GST`, syscall flag, and ACC accumulator rows.
- Status helpers: CR bit get/put, `set_CR0`, AltiVec/VSX CR6 compare summary, XER SO/OV/OV32/CA/CA32/BC accessors, arithmetic overflow/carry calculators, and SO/OV32 update helpers.
- Floating/vector support helpers: FP special-value classifiers for scalar and vector elements, denormal adjustment via VSCR[NJ], FPRF/C/FPCC storage through `generate_C_FPCC_helper`, SNaN-to-QNaN handling, NaN-sensitive negation, decimal/BCD validation and conversion helpers, BF16 conversion helpers, masked bit extraction/deposition helpers, and vector evaluate helpers.
- Dirty helper setup for advanced VSX/Matrix/PVC operations: `setup_fxstate_struct`, `vsx_matrix_ger`, `vsx_matrix_64bit_float_ger`, and `vector_gen_pvc_mask`.
- Transactional-memory helpers: `generate_TMreason` and `storeTMfailure`.
- Visible decoders: `dis_byte_reverse`, `dis_int_mult_add`, `dis_int_arith_prefix`, `dis_int_arith`, and the opening of `dis_modulo_int`.

## Control Flow

Most of the chunk is helper code used by later dispatcher logic. The typical flow is:

1. The outer decoder initializes the global state for the current instruction and basic block.
2. It calls one of the `dis_*` functions with a prefix word and suffix instruction word.
3. The decoder extracts fields, allocates IR temps, emits IR into `irsb`, writes guest-state offsets, and returns `True` on a recognized instruction or `False` to let dispatch try another decoder or fail.

`dis_byte_reverse` decodes ISA byte-reversal forms by secondary opcode and emits masks/shifts for halfword, word, or doubleword byte reversal. It writes the result to `rA`, intentionally using `rA` as destination and `rS` as source.

`dis_int_mult_add` handles `maddhd`, `maddhdu`, and `maddld`. It multiplies `rA` and `rB`, optionally adds `rC`, computes high/low pieces with 128-bit IR ops, and writes `rD`. These forms reject prefixed encodings via `PREFIX_CHECK`.

`dis_int_arith_prefix` handles prefixed and non-prefixed `addi`/`li` for opcode `0x0E`. For prefix type 2 in 64-bit mode it builds a 34-bit signed immediate from prefix and suffix fields, applies the prefix `R` bit as PC-relative addition to `guest_CIA_curr_instr`, and writes `rT`.

`dis_int_arith` handles immediate add/subtract/multiply forms and many XO-form arithmetic instructions. It computes the GPR result, updates XER CA/CA32 and OV/OV32/SO when the instruction requires it, and records CR0 when the Rc bit is set. It includes 32-bit and 64-bit variants of add, subtract, negate, multiply, divide, extended divide, and add-with-alternate-carry (`addex`).

`dis_modulo_int` starts at line 7146 and begins decoding `modud`; the visible range reaches calculation of a divide-by-zero mask but cuts off before the expression and function are complete.

## State And Data Effects

- IR is appended to the current `IRSB` through `stmt()` and `assign()`.
- Guest GPRs, FPRs, VSRs, CR fields, XER flags, FPSCR fragments, transaction registers, accumulator rows, and special state are represented as `IRStmt_Put`/`IRExpr_Get` at architecture-specific offsets.
- Loads, stores, and LLSC statements use `host_endness` to choose `Iend_BE` or `Iend_LE`.
- `mode64` selects I32 versus I64 guest register width and controls several helper paths where 32-bit mode lacks wide compare support.
- `OV32_CA32_supported` gates writes to ISA 3.0 XER `OV32` and `CA32`; unsupported writes are ignored.
- FPSCR is modeled only partially: rounding mode, decimal rounding mode, C, and FPCC are represented; exception-control writes can emit `EmWarn_PPCexns`.
- VSCR is masked to `MASK_VSCR_VALID`, and VSCR[NJ] controls vector denormal zeroing in `dnorm_adj_Vector`.
- Dirty helpers directly modify guest state for matrix GER and PVC-mask operations, with explicit `fxState` ranges declared for the affected ACC or VSR rows.
- Transactional-memory helper code writes TFIAR, TEXASR, TEXASRU, and TFHAR guest state.

## Dependencies

- Core VEX IR and guest-state APIs from `libvex_basictypes.h`, `libvex_ir.h`, `libvex.h`, `libvex_guest_ppc32.h`, `libvex_guest_ppc64.h`, `main_util.h`, `main_globals.h`, `guest_generic_bb_to_IR.h`, and `guest_ppc_defs.h`.
- `guest_ppc_defs.h` supplies PPC flag-operation enum values such as `PPCG_FLAG_OP_ADD`, helper prototypes such as `generate_C_FPCC_helper`, BCD conversion helpers, PVC dirty helpers, and matrix GER dirty helpers.
- The exact layout of `VexGuestPPC32State` and `VexGuestPPC64State` is required for every `offsetofPPCGuestState` use.
- The generated IR depends on many VEX `IROp` operators, including scalar arithmetic, 128-bit multiply/divide, vector lane ops, decimal ops, reinterpret ops, and compare ops.
- Correct helper-call behavior depends on `VexAbiInfo`, especially `host_ppc_calls_use_fndescrs` and `guest_stack_redzone_size`.
- Later dispatcher code outside this chunk decides ISA level (`allow_isa_3_0`, `allow_isa_3_1`), initializes `OV32_CA32_supported`, recognizes prefix words, and routes opcodes into these helper decoders.

## Risks And Invariants

- Global state must be initialized before any helper is used. `host_endness`, `mode64`, `guest_CIA_curr_instr`, and `irsb` are implicit inputs to most functions.
- Type discipline is critical. The helpers rely on VEX assertions that expressions have the expected IR type; mixing I32/I64 paths can produce invalid IR or wrong guest semantics.
- Endianness affects instruction fetch, memory operations, FPR offset mapping, and many later vector/VSX interpretations. The file's LE vector notes are part of the semantic contract.
- The CR representation is split across `guest_CRn_321` and `guest_CRn_0`; bit numbering follows IBM CR bit notation and is easy to invert.
- XER updates require exact distinction between CA, CA32, OV, OV32, and SO. Some instructions update only carry, some update overflow, and `addex` uses OV as an alternate carry source without updating SO in the CY=0 case.
- Division by zero and quotient-overflow cases intentionally do not raise exceptions. The IR operations and overflow helpers must preserve PPC's "undefined result but optional OV" behavior.
- Prefix handling is only valid in 64-bit mode and for specific prefix types. Prefix `R` changes effective-address/immediate semantics by adding the current instruction address.
- Dirty helpers must declare the right guest-state effects. Missing or wrong `fxState` metadata can break VEX optimization or register-state consistency.
- Several helper names contain comments indicating hardware limitations or modeling compromises, especially FPSCR exception handling, vector subnormal behavior, and unsupported or partially modeled FPSCR bits.
- This chunk is not syntactically complete for `dis_modulo_int`; line 7199 ends inside `assign(rD, binop(...`, so any local parser or review must include following lines.

## Unresolved Cross-Chunk References

- The outer decoder `disInstr_PPC_WRK` and public `disInstr_PPC` are far later in the file. They set the global state, compute ISA capability booleans, fetch prefix/suffix instruction words, and dispatch into the visible decoders.
- Most integer decoders after this chunk are outside the range: complete modulo, byte compare, misc integer, compare, logic, parity, rotate, load/store, branch, trap, system, memory sync, shift, and cache-management decoding.
- Floating-point, decimal floating-point, AltiVec, VSX, transactional-memory decoding, special-instruction handling, and final decode failure/success paths are outside this chunk.
- The first `dis_modulo_int` case continues at line 7200, and all subsequent modulo forms and final CR/writeback behavior are outside the requested range.
- Helper implementations called through C calls or dirty calls are declared in `guest_ppc_defs.h` but implemented elsewhere; this chunk only shows how their arguments and guest-state effects are wired.
- ISA capability variables such as `allow_isa_3_0` and `allow_isa_3_1` are referenced by macros or nearby later code but are not defined in this line range.
