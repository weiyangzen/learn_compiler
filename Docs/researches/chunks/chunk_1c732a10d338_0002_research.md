# Chunk Research: chunk_1c732a10d338_0002

Source path: `sources/linux/arch/m68k/ifpsp060/src/pfpsp.S`  
Line range: 8270-14745

## Scope

This chunk is the final large slice of the 68060 floating-point software package assembly file. It starts in the middle of `fmul` underflow handling and continues through most remaining arithmetic emulation routines, FP/data/address-register helper routines, packed-decimal input/output conversion, and the data-access-error exit path. The file ends at line 14745, so this chunk contains the final source line of `pfpsp.S`.

The visible routines assume the FPSP local frame is based at `%a6`; operands live in frame slots such as `FP_SRC`, `FP_DST`, `FP_SCR0`, and `FP_SCR1`; operand type tags are stored in `STAG` and `DTAG`; and user-visible FP state is accumulated through `USER_FPSR`, `USER_FPCR`, and `USER_FPIAR`.

## APIs And Entry Points

Arithmetic and unary FP emulation entry points defined or completed here:

- `fsin`, `fdin`, `fin`: emulate `fsmove`, `fdmove`, and `fmove` input to the FP register format.
- `fsdiv`, `fddiv`, `fdiv`: divide with extended/single/double precision control.
- `fsneg`, `fdneg`, `fneg`: negate with precision-dependent exception behavior.
- `ftst`: test one operand and set FPSR condition codes.
- `fint`, `fintrz`: integer-rounding operations, including denormal forcing for the hardware instruction path.
- `fsabs`, `fdabs`, `fabs`: absolute value with precision-dependent scaling and exception synthesis.
- `fcmp`: compare two operands and set condition codes, with custom denormal and NaN handling.
- `fsglmul`, `fsgldiv`: single-precision-style multiply/divide operations that reuse some normal multiply/divide special-case handlers.
- `fsadd`, `fdadd`, `fadd`, `fssub`, `fdsub`, `fsub`: add/subtract with operand scaling, zero/infinity/NaN dispatch, and overflow/underflow synthesis.
- `fssqrt`, `fdsqrt`, `fsqrt`: square-root emulation and negative-operand invalid-operation handling.

Shared helper entry points defined here:

- `fetch_dreg`: fetches a Dn/An value selected by `d1` into `d0`.
- `store_dreg_l`, `store_dreg_w`, `store_dreg_b`: stores long/word/byte results into selected data registers.
- `inc_areg`, `dec_areg`: updates address registers for effective-address side effects, including A7 word-alignment rules and side-effect flags.
- `load_fpn1`, `load_fpn2`: load FP register values into `FP_SRC` or `FP_DST`.
- `store_fpreg`: stores `%fp0` into the selected FP register, using stacked copies for fp0/fp1 and `fmovm` transfer for fp2-fp7.
- `get_packed`: fetches a packed decimal operand from memory and converts non-special values to extended binary.
- `decbin`: converts normalized packed BCD to extended precision in `%fp0`.
- `bindec`: converts extended precision input to packed BCD in `FP_SCR0`.
- `PTENRN`, `PTENRP`, `PTENRM`: global power-of-ten tables rounded to nearest, plus, and minus.
- `binstr`: converts a 64-bit binary fraction/integer representation to packed BCD digits.
- `facc_in_b/w/l/d/x`, `facc_out_b/w/l/d/x`: access-failure exits for data memory reads/writes of different sizes.
- `restore`: restores pre-instruction address-register values for postincrement/predecrement effective addresses before access-error exit.

Local jump tables in this range include `tbl_fmul_op`, `tbl_fdiv_op`, `tbl_fsglmul_op`, `tbl_fsgldiv_op`, `tbl_fadd_op`, `tbl_fsub_op`, `tbl_fcmp_op`, register dispatch tables, FP register load/store dispatch tables, and access-restore dispatch tables.

## Control Flow

Most arithmetic routines follow the same pattern:

1. Store or derive rounding precision/mode in `L_SCR3`.
2. Combine `STAG` and `DTAG` into a table index for dyadic operations, or branch on `STAG` for monadic operations.
3. Route normal/denormal numeric operands to a scaled hardware FP operation path.
4. Route zero, infinity, quiet NaN, and signaling NaN cases through small special-case handlers or shared `res_*` routines.
5. Execute a hardware FPU operation on scaled operands, harvest `%fpsr`, clear `%fpcr`, and OR status into `USER_FPSR`.
6. Reinsert the true exponent by subtracting the saved scale factor, or synthesize default overflow/underflow results via `ovf_res`, `unf_res`, or `unf_res4`.
7. If an enabled exception requires an exceptional operand, build the EXOP in `%fp1` by rebiasing the result exponent by `0x6000`.

`fdiv` and `fsgldiv` scale source and destination separately, compute a net scale factor as source minus destination, and then compare against precision-specific overflow/underflow thresholds. Exact boundary cases branch to "may overflow" or "may underflow" probes that execute the operation and inspect the rounded result.

`fadd` and `fsub` call `addsub_scaler2` and then inspect the exponent of the stacked result against precision tables. If the result is exactly the smallest normalized value in single/double precision and `INEX2` is set, they rerun the operation under round-to-zero to decide whether the pre-rounded result was a true underflow. Zero plus/minus zero cases encode Motorola-compatible signed-zero results depending on operand signs and rounding mode.

`fsqrt` uses `scale_sqrt` rather than the add/sub or mul/div scalers. It rejects negative normal inputs and negative infinity with `res_operr`, preserves signed zero, and treats a line exponent case by testing the low exponent bit before deciding underflow or overflow.

`fcmp` usually delegates to hardware `fcmp` after loading the destination into `%fp0`, but it special-cases NaNs to clear the negative condition bit after `res_qnan`/`res_snan`. Denormals are either forced into small normals by setting the integer bit or compared manually when same-signed denormal-vs-normal ordering can be inferred without hardware comparison.

`get_packed` computes the effective address with `_dcalc_ea`, reads 12 bytes through `_dmem_read`, exits through `facc_in_x` on failure, returns directly for packed INF/NAN/zero encodings, and calls `decbin` for normal packed operands.

`decbin` converts packed BCD by building the adjusted decimal exponent, converting mantissa digits into `%fp0`, optionally stripping/appending zeros for large exponents, selecting a rounded power-of-ten table from `RTABLE` and the user's rounding mode/sign bits, scaling by multiply or divide, and reporting a final inexact as `INEX1/AINEX`.

`bindec` is the reverse path. It normalizes denormal/unnormal extended inputs, computes an approximate decimal log (`ILOG`), computes the output digit length from the k-factor, scales the mantissa by a power of ten in a rounding mode chosen by `RBDTBL`, rounds via the local `sintd0` path, adjusts if the rounded integer has too many or too few digits, converts mantissa and exponent through `binstr`, sets OPERR/AIOP if the packed exponent needs a fourth digit, writes packed sign bits, and restores saved integer/FP registers.

The access-error tail is terminal control flow. `facc_*` handlers set the transfer size and FSLW bits, call `restore`, rebuild a 68060 access-error stack frame from the current FPSP frame, restore user FP/control and selected integer registers, unlinks `%a6`, marks supervisor transfer mode when needed, and branches to `_real_access`.

## State And Data Effects

- `USER_FPSR` is the main accrued status sink. The routines OR in hardware `%fpsr` status and manually set masks such as `ovfl_inx_mask`, `unfl_bit`, `dz_mask`, `adz_mask`, `opaop_mask`, and `inx1a_mask`.
- `FPSR_CC` is updated directly for zero, negative, infinity, and NaN special cases. Many routines depend on `neg_bmask`, `z_bmask`, `inf_bmask`, and `nan_bmask`.
- `%fpcr` is repeatedly set to a requested rounding/precision mode or forced modes such as `RZ`, then cleared to zero after the sensitive hardware operation.
- `%fpsr` is commonly cleared before an operation so only new status bits are captured.
- `FP_SCR0` and `FP_SCR1` are scratch extended operands and EXOP staging areas. They are frequently populated by copying `SRC`/`DST`, scaling exponents, storing `%fp0`/`%fp1`, and editing sign/exponent words.
- `L_SCR3` stores current rounding precision/mode; `L_SCR1` and `L_SCR2` are used by packed conversion to preserve FPCR and original sign/exponent data.
- `BINDEC_FLG` aliases `EXC_TEMP` and marks denormal handling in `bindec`.
- Data/address register helpers mutate the emulated register file: D0/D1/A0/A1/A7 use stack-frame slots, D2-D7/A2-A5 remain live CPU registers, A6 is represented by `(%a6)`, and A7 updates use `EXC_A7` or USP depending on context.
- `inc_areg` and `dec_areg` set `SPCOND_FLG` for A7 postincrement/predecrement side effects so later error paths can repair them.
- Packed conversion writes packed decimal output into `FP_SCR0` and uses the global power-of-ten tables as read-only constants.

## Dependencies

Internal helpers referenced but not defined in this chunk include:

- Operand scaling and normalization: `norm`, `scale_to_zero_src`, `scale_to_zero_dst`, `scale_sqrt`, `addsub_scaler2`.
- Exception/default-result helpers: `ovf_res`, `unf_res`, `unf_res4`, `res_qnan`, `res_snan`, `res_operr`, `res_qnan_1op`, `res_snan_1op`.
- Effective-address and memory helpers: `_dcalc_ea`, `_dmem_read`.
- Integer-rounding helper used by packed conversion: `sintd0`.
- OS callouts: `_real_access` is reached directly here; other real exception callouts are reached indirectly through shared exception helpers outside the chunk.

This chunk depends heavily on constants and frame-layout macros defined earlier in the file: `SRC_*`, `DST_*`, `LOCAL_*`, `FP_*`, `EXC_*`, `USER_*`, operand tags (`NORM`, `ZERO`, `INF`, `QNAN`, `DENORM`, `SNAN`), FPCR modes (`rn_mode`, `rz_mode`, `rm_mode`, `rp_mode`), precision modes (`s_mode`, `d_mode`), exception bits, accrued masks, and condition-code masks.

Hardware/FPSP dependencies include Motorola m68k/68060 instructions and behavior: `fmovm`, `fadd`, `fsub`, `fmul`, `fdiv`, `fsglmul`, `fsgldiv`, `fsqrt`, `fint`, `fintrz`, `fcmp`, bit-field instructions (`bfextu`, `bfins`), `movc %usp`, and 68881/68882 compatibility rules for infinity integer bits and packed decimal format.

## Risks And Invariants

- The chunk starts inside `fmul` underflow logic. The predecessor labels `fmul_unfl`, `fmul_unfl_dis`, `fmul_unfl_ena_cont`, and `fmul_normal_exit` are outside this chunk and are required to understand the full multiply path.
- Many jump tables rely on tag values and contiguous table ordering. Any mismatch between `STAG`/`DTAG` encodings and table row/column layout silently dispatches to the wrong arithmetic special case.
- Several routines intentionally use hardware FP operations on scaled operands to mirror 68881/68882 rounding and condition-code behavior. Replacing these with integer edits would risk subtle differences in `INEX2`, signed zero, or boundary overflow/underflow handling.
- Enabled exception handling depends on correct EXOP rebiasing with `0x6000`. The sign/exponent word edits in underflow/overflow paths are small but high-risk.
- `fadd`/`fsub` stack manipulation is delicate: result slots and saved `%d2` share the stack during overflow/underflow paths. Wrong cleanup would corrupt return state.
- `store_fpreg` uses a stack round-trip for fp2-fp7 to avoid taking exceptions on denormal or signaling-NaN values. Direct `fmov` changes could alter exception behavior.
- A7 handling is special. Byte-size A7 increments/decrements use two bytes, and access-error repair only adjusts USP for user-mode move-in cases. Changing this path can break exception restart semantics.
- Packed decimal conversion is numerically sensitive. `RTABLE`, `RBDTBL`, `PTENRN`, `PTENRP`, and `PTENRM` must stay aligned with their rounding-mode selection logic; the tables are part of the conversion algorithm, not generic constants.
- `binstr` uses `dbf` with `d0` pre-decremented. LEN must be positive and bounded by callers; otherwise loop count behavior would be wrong.
- Access-error frame construction hardcodes stack offsets and vector/FSLW fields. It assumes the current FPSP frame layout and the OS callout ABI used by `_real_access`.

## Unresolved Cross-Chunk References

- Full `fmul` normal, overflow, and underflow setup is before line 8270.
- Core frame-layout definitions, tag values, FPCR/FPSR masks, and callout stubs are earlier in the file.
- The source of `STAG`/`DTAG` classification, including `set_tag_x` and `unnorm_fix`, is outside this chunk.
- Scaling helpers (`scale_to_zero_*`, `scale_sqrt`, `addsub_scaler2`) and default-result helpers (`ovf_res`, `unf_res`, `unf_res4`) are outside this line range.
- `sintd0` is called by `bindec` but not visible here.
- `_dcalc_ea`, `_dmem_read`, and the broader memory-access failure paths that branch to `facc_in_*`/`facc_out_*` are outside this chunk.
- The exception dispatcher that chooses these arithmetic entry points and stores final results after routine return is outside this range.
