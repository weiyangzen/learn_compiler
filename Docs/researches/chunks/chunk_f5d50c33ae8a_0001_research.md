# Chunk Research: chunk_f5d50c33ae8a_0001

Source path: `sources/valgrind/VEX/priv/host_ppc_isel.c`
Line range: 1-6804

## Scope

This chunk contains the opening and most of the PowerPC VEX host instruction selector. It defines register and FPSCR conventions, the `ISelEnv` state object, helper routines for virtual-register allocation and instruction emission, most expression-selection APIs, helper-call marshalling, rounding-mode management, integer/FP/DFP/FP128/vector lowering, and the beginning of statement selection.

The range ends inside `iselStmt`, specifically mid-way through `Ist_WrTmp` handling for 32-bit-mode `Ity_I128` temporaries. Basic-block terminator selection and the top-level `iselSB_PPC` entry point are not in this chunk.

## APIs And Data Defined

- Register convention metadata: comments document PPC integer, floating-point, vector register roles, reserved registers, caller/callee-save split, and VEX assumptions for FPSCR rounding and exception masks.
- Local IR constructors/helpers: `unop`, `mkU32`, `bind`, and `isZeroU8`.
- `ISelEnv`: carries immutable selector inputs (`type_env`, IR-temp-to-HReg maps, `hwcaps`, `mode64`, ABI info, chaining flags, `max_ga`) plus mutable output state (`code`, `vreg_ctr`, `previous_rm`).
- Register/instruction helpers: `lookupIRTemp`, `lookupIRTempPair`, `lookupIRTempQuad`, `addInstr`, `newVRegI`, `newVRegF`, `newVRegV`, `mk_iMOVds_RR`, stack pointer adjustment helpers, stack alignment helper, GPR-to-FPR load helpers, `advance4`, and `genGuestArrayOffset`.
- Helper-call lowering: `mightRequireFixedRegs` and `doHelperCall`, including PPC GPR argument assignment, guarded call handling, return-location selection, vector return stack slots, and special `IRExpr_GSPTR`/`IRExpr_VECRET` handling.
- Rounding-mode lowering: `roundModeIRtoPPC`, `_set_FPU_rounding_mode`, binary and decimal wrappers, and `FPU_rounding_mode_isOdd`.
- Expression selectors and operand constructors: `iselWordExpr_R`, `iselWordExpr_AMode`, `iselWordExpr_RH`, `iselWordExpr_RI`, `iselWordExpr_RH5u`, `iselWordExpr_RH6u`, `iselCondCode`, `iselInt128Expr`, `iselInt128Expr_to_32x4`, `iselInt64Expr`, `iselFltExpr`, `iselDblExpr`, `iselDfp32Expr`, `iselFp128Expr`, `iselDfp64Expr`, `iselDfp128Expr`, and `iselVecExpr`, with `_wrk` implementations behind public validation wrappers.
- Vector helpers: `generate_zeroes_V128`, `generate_ones_V128`, `mk_AvDuplicateRI`, and `isNan`.
- Partial statement selector: visible cases include `Ist_Store`, `Ist_Put`, `Ist_PutI`, and the start of `Ist_WrTmp`.

## Control Flow

Most control flow is recursive instruction selection. Public `isel*` wrappers call `_wrk` routines, then assert returned register classes and virtual-register properties. The `_wrk` routines inspect IR tags and opcodes, recursively lower operands, emit `PPCInstr_*` nodes through `addInstr`, and return registers, condition codes, addressing modes, or register pairs/quads.

Integer expression lowering handles temporaries, loads, guest-state reads, constants, ITEs, helper calls, arithmetic/logical operations, shifts, divides, multiplies, comparisons, integer/FP/DFP conversions, bit reinterprets, narrowing/widening, BCD/DPB helper calls, vector extraction, and special 128-bit paths. Non-matching trees print the IR and `vpanic`.

Addressing-mode selection recognizes `Add32`/`Add64` with small signed immediates or register indexes, with an extra 4-byte-alignment invariant for some 64-bit transfer types. Otherwise it materializes the address into a register and returns a zero-offset indexed mode.

Condition-code selection emits CR7 comparisons for constants, `Not1`, bit extractions, `CmpNEZ*`, `Cmp*32*`, `Cmp*64*`, `RdTmp`, and simple `And1`/`Or1`. Integer ITEs and FP/vector ITEs use this condition to emit conditional moves.

Floating-point and decimal selectors rely heavily on FPSCR setup, stack round-trips for bit reinterpretation and register-class conversion, and dedicated PPC instruction constructors for binary FP, fused multiply-add, conversion, rounding, DFP arithmetic, quantize, significance-round, and 128-bit FP/DFP operations.

Vector lowering maps many V128 IROps to AltiVec/VSX instruction constructors. It handles unaligned V128 loads with two vector loads plus permute, lane arithmetic/comparisons/packing/interleaving, FP32 vector ops, shifts with duplicated shift vectors, crypto/hash/BCD/int128 vector operations, and vector constants for all-zero/all-one patterns.

The visible statement-selection flow validates endianness and address width for stores, lowers data by IR type, emits guest-state stores for `Put`/`PutI`, and begins writing temporary values into preallocated destination virtual registers. The rest of `iselStmt` is outside this chunk.

## State And Data Effects

- `env->code` is the primary output. Every successful reduction appends one or more `PPCInstr` objects with `addInstr`; tracing additionally pretty-prints emitted virtual code.
- `env->vreg_ctr` monotonically allocates virtual integer, floating-point, and vector registers through `newVReg*`.
- `env->previous_rm` caches the last IR rounding-mode expression so repeated binary or DFP FPSCR updates can be skipped when the same `RdTmp` is reused.
- `env->vregmap*` is read-only during selection and defines where IR temporaries live. In 32-bit mode, 64-bit and 128-bit temps use register pairs/quads; in 64-bit mode, 128-bit integer/DFP values use pairs.
- Stack pointer state is transiently changed by many helpers for spill-like conversions, vector alignment, FPR/GPR transfers, and helper vector returns. The local convention is to restore the stack before returning, except helper-call vector return setup reports `stackAdjustAfterCall`.
- Guest-state memory is addressed via `GuestStatePtr(mode64)` for `Get`, `Put`, `GetI`, and `PutI`; `genGuestArrayOffset` masks indexed guest arrays to 16 or 32 elements and scales by element size.
- Real PPC argument registers GPR3-GPR10 are written during helper call setup. `doHelperCall` tracks `argiregs` so call instructions know which integer argument registers are live.

## Dependencies

- VEX core headers: `libvex_basictypes.h`, `libvex_ir.h`, `libvex.h`, `ir_match.h`, `main_util.h`, `main_globals.h`, `host_generic_regs.h`, `host_generic_simd64.h`, and `host_ppc_defs.h`.
- IR typing and expression APIs: `typeOfIRExpr`, `typeOfIRTemp`, `sizeofIRType`, `IRExpr_*`, `IRConst_*`, `matchIRExpr`, `ppIRExpr`, and `ppIRStmt`.
- PPC host-definition constructors and enums: `PPCInstr_*`, `PPCAMode_*`, `PPCRH_*`, `PPCRI_*`, `PPCVI5s_*`, `mk_PPCCondCode`, `invertCondTest`, `RetLoc` helpers, fixed register accessors such as `hregPPC_GPR3`, `StackFramePtr`, and `GuestStatePtr`.
- Generic register APIs: `HReg`, `mkHReg`, `hregClass`, `hregIsVirtual`, `hregIsInvalid`, and register classes including `HRcInt32`, `HRcInt64`, `HRcFlt64`, and `HRcVec128`.
- Runtime helper symbols used by emitted calls include `h_calc_BCDtoDPB` and `h_calc_DPBtoBCD`; call target handling differs for little-endian and big-endian function-descriptor cases.
- External continuation points are required for complete file behavior: later `iselStmt`, `iselNext`, and `iselSB_PPC` connect these helpers to whole-basic-block selection.

## Risks And Invariants

- Mode split is pervasive. Many functions assert either 32-bit or 64-bit mode, and incorrect routing can produce invalid register classes, wrong pair ordering, or unsupported operations.
- Endianness is an explicit invariant. Load/store selectors reject mismatched endianness; vector extraction, unaligned vector loads, 64-to-vector packing, and FP128/DFP128 memory round-trips have endian-specific lane/half placement.
- Stack scratch use assumes balanced `sub_from_sp`/`add_to_sp`, 16-byte alignment, and small bounded adjustments. Any early return in these regions must preserve stack restoration.
- `advance4` only supports immediate-offset addressing modes whose increment remains in signed 16-bit range; callers using it on other modes panic.
- `genGuestArrayOffset` only accepts guest arrays with 16 or 32 elements and 4- or 8-byte elements, with fixed bounds checks on bias and descriptor base.
- Helper-call marshalling is intentionally limited to register arguments and a small set of return types. More than eight PPC register parameters, unsupported scalar types, or unexpected vector-return IR causes assertions or panics.
- Rounding-mode caching depends on all FPSCR writes going through this helper path and on SSA identity of `RdTmp`. Direct FPSCR emissions elsewhere would break the assumption.
- Some code comments mark known limitations or questionable semantics, including Altivec FP rounding-mode behavior and unimplemented `Ity_V256` vector returns.
- Several DFP/FP128 paths move values through memory to switch register classes. These are sensitive to alignment, high/low half order, and use of 4-byte versus 8-byte transfers.
- Failures are hard-stop `vpanic` paths, not graceful fallbacks; unsupported IROps or unexpected IR shapes abort selection.

## Unresolved Cross-Chunk References

- `iselStmt` continues after line 6804. The rest of `Ist_WrTmp` and later statement cases such as dirty calls, memory events, exits, CAS/LLSC, and other store forms are outside this chunk.
- `stmt_fail` is referenced in visible `iselStmt` code but its label and failure handling are after this chunk.
- Basic-block terminator lowering in `iselNext` and top-level instruction selection in `iselSB_PPC` are outside this range, so block entry/exit wiring, environment initialization, and final instruction-array construction are unresolved here.
- `ISelEnv` fields `chainingAllowed`, `max_ga`, and parts of ABI/top-level setup are documented in this chunk but not consumed until later code.
- Some helper and instruction constructors are declared in included headers or other source files, especially `host_ppc_defs.h` and PPC emission/printing modules; this chunk only shows their use.
- The requested range starts at file line 1, so no earlier local definitions are missing, but it ends before the file footer and final selector integration.
