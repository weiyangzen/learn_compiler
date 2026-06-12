# Chunk Research: chunk_cfd1927499f6_0001

Source: `sources/valgrind/VEX/priv/host_mips_isel.c`
Line range: 1-6886

## Scope

This chunk covers the opening and bulk of Valgrind VEX's MIPS host instruction selector: global host-mode flags, `ISelEnv`, virtual-register helpers, stack/FCSR/MSA rounding helpers, helper-call marshaling, integer/address/condition expression selection, MSA V128 expression selection, 128-bit and 32-bit-mode 64-bit integer selection, floating-point expression selection, and the start of statement selection through the 32-bit-mode `I64` store case. The chunk ends mid-`iselStmt`, immediately after emitting the low half of a 64-bit store in 32-bit host mode.

## APIs And Entry Points Visible In This Chunk

- Global host selector flags:
  - `mode64`: whether the host selector targets MIPS64 register width.
  - `fp_mode64`: whether the host has 32 double-precision FP registers / 64-bit FPU mode.
  - `hwcaps_host`: host capability bits used for feature checks such as MIPS64R2.
  - `has_msa`: whether MIPS SIMD Architecture instructions are available.
- `ISelEnv`: carries immutable IR typing and temp-to-vreg maps, host capability/mode settings, chaining metadata, generated `HInstrArray`, and `vreg_ctr`.
- Register/temp helpers:
  - `lookupIRTemp`, `lookupIRTemp64`, `lookupIRTempPair`.
  - `newVRegI`, `newVRegD`, `newVRegF`, `newVRegV`.
  - `mk_iMOVds_RR` for integer register moves via `or`.
- Emission helpers:
  - `addInstr` appends a `MIPSInstr` to `env->code` and optionally pretty-prints under `VEX_TRACE_VCODE`.
  - `add_to_sp` / `sub_from_sp` adjust host stack pointer by small aligned offsets using `ADD/SUB` or `DADD/DSUB`.
- Expression selector families:
  - `iselWordExpr_R` and `_wrk` select I1/I8/I16/I32 and MIPS64 I64/I128 expressions into GPRs.
  - `iselWordExpr_RH`, `RH5u`, `RH6u`, `RH7u` select register-or-immediate operands for ALU and shift encodings.
  - `iselWordExpr_AMode` selects MIPS addressing modes for word-sized address expressions.
  - `iselCondCode` selects I1 condition expressions and stores an explicit condition value into guest state.
  - `iselV128Expr` selects V128 expressions into MSA vector registers.
  - `iselInt128Expr` handles I128 values in 64-bit host mode as two 64-bit GPRs.
  - `iselInt64Expr` handles I64 values in 32-bit host mode as two 32-bit GPRs.
  - `iselFltExpr` and `iselDblExpr` select F32/F64 expressions into host FP regs, with `iselFltExpr` delegating to double selection when `fp_mode64` is not appropriate.
- Helper-call API:
  - `doHelperCall` marshals guarded/unconditional helper calls into MIPS argument registers and returns a `RetLoc`.
  - `mightRequireFixedRegs` is used to decide whether helper arguments can be marshaled with the fast path.
- Statement selector:
  - `iselStmt` starts at line 6844; this chunk only includes its trace header and the start of `Ist_Store`.

## Control Flow

The selector uses wrapper/workhorse pairs. Public internal wrappers assert type/register-class invariants; `_wrk` functions perform recursive pattern matching over IR expression tags and `IROp` cases. Failure paths print the unreduced IR expression and `vpanic`.

`iselWordExpr_R_wrk` is the central scalar integer selector. It first handles `RdTmp`, `Load`, arithmetic/logical binary ops, shifts, comparisons, scalar arithmetic such as multiply/divide, FP comparison result synthesis, endian-sensitive conversion sequences, vector lane extraction, helper-backed DSP-style operations, unary casts/sign-extension/zero-extension/bit ops, `Get`, `ITE`, constants, `CCall`, and MIPS r6 rotate Qops. Many scalar paths recursively call `iselWordExpr_R`, `iselInt64Expr`, `iselInt128Expr`, `iselFltExpr`, `iselDblExpr`, or `iselV128Expr` depending on the IR type and host mode.

`iselWordExpr_AMode_wrk` recognizes `Add32/Add64(base,const16)` and `Add32/Add64(base,index)` forms, otherwise computes the whole address into a GPR and returns an offset-zero addressing mode. In MIPS64 mode it optionally requires 4-byte alignment for I32/I64 transfers before using a 16-bit immediate.

`doHelperCall` has fast and slow marshaling paths. The fast path is allowed only for unconditional calls, non-vector returns, and simple arguments that do not require fixed registers. The slow path computes arguments into temporaries first, then computes the guard and moves temps into argument registers. It supports integer returns and stack-relative V128 returns, rejects too many args, and contains assertions for unsupported or malformed cases such as V256 return handling and unexpected `GSPTR` in the fast path.

`iselCondCode_wrk` lowers supported I1 expressions by generating a compare or boolean operation into a GPR, storing that value to `COND_OFFSET(mode64)` in guest state, and returning a `MIPSCondCode` used by conditional helper calls/exits. It recognizes comparison binops, `Not1`, `CmpNEZ32`, MIPS64 `CmpNEZ64`, `And1/Or1`, and `RdTmp`.

`iselV128Expr_wrk` is a large MSA selector. It handles vector loads/gets, many unary integer and FP vector ops, binary integer vector arithmetic/comparison/packing/shuffling/shift ops, binary FP comparisons/min/max/sqrt, triop FP arithmetic/conversions/scaling with explicit MSA rounding-mode setup, vector constants, and vector `ITE` via MSA shuffle construction.

`iselInt128Expr_wrk` is only for MIPS64 mode and supports `RdTmp`, `MullU64/MullS64`, `64HLto128`, and `DivModU64to64/DivModS64to64`.

`iselInt64Expr_wrk` is only for 32-bit host mode and represents I64 as high/low GPRs. It handles loads, constants, guest-state gets, `ITE`, helper calls, 64-bit add/sub/logical operations, shifts, multiplication/division, FP-to-I64 conversion, MSA-assisted 64-bit division and lane extraction, sign/zero extension to 64, `Left64`, compare-word-nonzero, reinterpretation from F64, `Not64`, vector-to-I64 extraction, and F32-to-F16 dependency handling.

`iselFltExpr_wrk` and `iselDblExpr_wrk` lower scalar FP loads/gets, reinterpret casts, signed/unsigned integer conversions, unary FP ops, rounded arithmetic, sqrt, min/max on MIPS r6, fused multiply-add/subtract, scale operations through MSA, FP `ITE`, and `TruncF64asF32`. Rounding-mode-sensitive operations bracket instruction emission with save/set/restore helpers.

The visible `iselStmt` control flow begins by tracing, switches on `stmt->tag`, and handles `Ist_Store` for V128 stores, scalar integer stores, and 32-bit-host I64 stores. The F32/F64 and remaining statement cases are outside this chunk.

## State And Data Handling

- Virtual register allocation is monotonic through `env->vreg_ctr`; all selector wrappers assert returned registers are virtual and in the expected class.
- `ISelEnv` stores two temp maps: `vregmap` for primary registers and `vregmapHI` for the high half of I64/I128 pair temps. In 32-bit mode, I64 values are explicitly split; in 64-bit mode I64 values usually use one GPR and I128 uses a pair.
- Stack pointer adjustments are used as scratch space for:
  - Saving/restoring FCSR/MSACSR during temporary rounding-mode changes.
  - Moving values between GPRs and FPRs by store/load sequences.
  - Reinterpreting and splitting F64/I64 values in 32-bit mode.
  - Vector helper return storage in `doHelperCall`.
- Rounding-mode helpers translate IR rounding mode encoding to MIPS FCSR/MSACSR encoding with `(rm_IR ^ (rm_IR << 1)) & 3`, save old control state on the stack, set the new mode, and restore later.
- Guest state is accessed with `GuestStatePointer(mode64)` and architecture offsets such as `MSACSR_OFFSET(mode64)` and `COND_OFFSET(mode64)`.
- Endianness affects paired 32-bit stores/loads for FP/GPR reinterpretation and some guest-state value splits through `_MIPSEL` / `_MIPSEB` branches.
- MSA-dependent paths assert `has_msa`; r6-specific instruction selection is guarded by `#if (__mips_isa_rev >= 6)`.

## Dependencies

- VEX IR definitions and helpers from `libvex_ir.h`, including `IRExpr`, `IRStmt`, `IRType`, `IROp`, `IRConst`, `IRSB`, `typeOfIRExpr`, and `sizeofIRType`.
- VEX utility/runtime APIs from `libvex_basictypes.h`, `libvex.h`, `main_util.h`, and `main_globals.h`, including `vassert`, `vpanic`, `vex_printf`, `vex_traceflags`, and pretty-printers.
- Generic host support from `host_generic_regs.h` and `host_generic_simd64.h`.
- MIPS host definitions from `host_mips_defs.h`: `HReg`, `MIPSInstr_*` constructors, `MIPSAMode_*`, `MIPSRH_*`, register accessors such as `hregMIPS_GPR*`, `GuestStatePointer`, `StackPointer`, MIPS ALU/shift/FP/MSA opcode enums, `RetLoc`, and feature macros.
- Generic helper functions for some DSP-style operations: `h_generic_calc_HAdd8Ux4`, `h_generic_calc_HSub8Ux4`, `h_generic_calc_HSub16Sx2`, `h_generic_calc_QSub8Ux4`, `h_generic_calc_CmpNEZ16x2`, and `h_generic_calc_CmpNEZ8x4`.
- Compile-time architecture macros: `_MIPSEL`, `_MIPSEB`, `__mips_isa_rev`, and capability macro `VEX_MIPS_CPU_HAS_MIPS64R2`.

## Risks And Notable Behaviors

- `mode64`, `fp_mode64`, `hwcaps_host`, and `has_msa` are file-static globals as well as fields in `ISelEnv`. This chunk sometimes uses globals (`mode64`, `fp_mode64`, `hwcaps_host`, `has_msa`) and sometimes `env` fields. Correct initialization outside this chunk is critical.
- Several paths contain hard assertions or unsupported markers:
  - Helper calls reject more than `MIPS_N_REGPARMS` arguments.
  - Fast-path `Iex_GSPTR` and V256 return handling assert.
  - Some shift/type combinations such as I8 shifts and certain 16-bit left shifts are not implemented.
  - Many selector misses end in `vpanic`, so unsupported IR shapes abort rather than falling back.
- `iselCondCode_wrk` stores computed condition bits into guest state from inside expression selection. A source comment flags this as suspicious because host-side instruction selection generally should not mutate guest state except for `Get`/`Put`.
- Some code appears fragile or typo-prone:
  - `iselCondCode_wrk` checks `e->tag == Iex_Unop && e->Iex.Binop.op == Iop_Not1`; using the `Binop` union member under an `Iex_Unop` tag is suspicious.
  - `iselWordExpr_R_wrk` has an `Iop_F64toI32S` case inside the unary switch that also references `e->Iex.Binop.arg*`, which is suspicious in an `Iex_Unop` block.
  - `iselFltExpr_wrk` handles `Iex_Get` but tests `e->Iex.Load.ty` rather than deriving the get type, another suspicious union-member use.
  - `iselInt64Expr_wrk` zero-extension for `Iop_8Uto64/Iop_16Uto64` computes `mask` by comparing against `Iop_8Sto64`, likely selecting `0xFFFF` for both unsigned 8- and 16-bit cases.
  - `iselInt64Expr_wrk` `Iop_Sar64` calls `iselInt64Expr(&r_srcLo, &r_srcHi, ...)`, reversing the usual high/low parameter order used elsewhere.
  - In `iselDblExpr_wrk`, an `Iex_Qop` case for `Iop_I64StoF64` references `e->Iex.Binop.arg*` inside a Qop block.
- Stack scratch space assumes small aligned adjustments and balanced save/restore. Any early return between `set_MIPS_rounding_mode*` and `set_MIPS_rounding_default*` would be unsafe; visible paths mostly bracket directly, but this is high-risk code.
- Some MSA vector shift paths mix scalar and vector register variables in ways that rely on instruction constructor typing and may merit review, especially variable `ShlV128/ShrV128` handling.
- Endianness-specific code is spread across conversion and load/store paths; mismatched high/low ordering would cause silent data corruption.
- Many FP conversion and unsigned 64-bit FP conversions depend on MSA. On hosts without MSA, corresponding IR shapes assert rather than using a helper fallback.

## Unresolved Cross-Chunk References

- `iselStmt` continues after line 6886. The rest of `Ist_Store`, `Ist_Put`, `Ist_WrTmp`, `Ist_Dirty`, atomic/LLSC/CAS handling, exits, next-jump selection, and the public block-level entry point are outside this chunk.
- Initialization of `mode64`, `fp_mode64`, `hwcaps_host`, `has_msa`, construction of `ISelEnv`, temp maps, register classes for IR temps, and final `HInstrArray` return are outside this chunk.
- The correctness of `COND_OFFSET(mode64)`, `MSACSR_OFFSET(mode64)`, argument-register count `MIPS_N_REGPARMS`, and return-location conventions depends on definitions outside this file chunk.
- MIPS instruction constructors and their exact operand semantics are declared elsewhere, so this chunk cannot fully validate whether all `MIPSInstr_Msa*`, `MIPSInstr_Fp*`, and conditional move calls have valid register classes.
- Generic helper functions used for DSP-like operations are referenced but not defined here.
- The chunk starts at the file beginning, so there are no unresolved prior-source references within this file, but it depends heavily on headers for type and opcode definitions.
