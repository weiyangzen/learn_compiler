# Chunk Research: chunk_ed23914c7528_0003

Source: `sources/linux/arch/m68k/ifpsp060/src/fpsp.S`  
Line range: 16687-24785

## Scope

This chunk is a large middle section of the 68060 FPSP assembly source. It starts inside the condition-code emulation area, covers the tail of `fdbcc`, all of `_ftrapcc` and `_fscc`, dynamic `fmovm` emulation and effective-address calculation, operand load/store conversion paths, register helpers, denormalization/rounding/type-tag helpers, packed decimal conversion helpers, and the data-access-error exit path. It ends inside the `restore` helper after the predecrement/postincrement address-register repair logic.

## APIs and Entry Points

- `_ftrapcc`: dispatches `ftrapcc` predicates through `tbl_ftrapcc`, using stacked `EXC_CMDREG` and `FPSR_CC`. It sets `SPCOND_FLG` to `ftrapcc_flg` when the predicate traps, or `fbsun_flg` when an enabled BSUN must be delivered.
- `_fscc`: dispatches `fscc` predicates through `tbl_fscc`, computes a byte result in `d0` (`0x00` false or `0xff` true), then stores it to a data register or memory. It can set BSUN/AIOP in `USER_FPSR` and route enabled BSUN through `SPCOND_FLG`.
- `fmovm_dynamic`: emulates dynamic-mask `fmovm.x Dn,<ea>` and `<ea>,Dn`. It fetches the mask from a data register, uses `tbl_fmovm_size` and `tbl_fmovm_convert`, computes EA with `fmovm_calc_ea`, transfers selected FP registers, and has special return semantics for supervisor `fmovm.x Dn,-(a7)`.
- `fmovm_calc_ea`: private/exported effective-address calculator for dynamic `fmovm`, including register indirect, postincrement, predecrement, displacement, indexed, absolute, PC-relative, and memory-indirect forms.
- `fmovm_ctrl`: handles immediate `fmovem.l #<data>, {FPCR,FPSR,FPIAR}` control-register loads from instruction memory.
- `_dcalc_ea`: adjusts stacked effective addresses for regular unimplemented FP/data paths, especially immediate, postincrement, predecrement, extended, and packed operands.
- `_calc_ea_fout`: fixes effective address and address-register state for opclass-3 extended/packed move-outs.
- `_load_fop`: loads source and optional destination operands for unimplemented FP instructions into `FP_SRC` and `FP_DST`, with type tagging and unnormalized operand repair.
- `fout`: stores an extended/internal FP operand to byte, word, long, single, double, extended, or packed destination format, including rounding, overflow/underflow default results, and access-error routing.
- `fetch_dreg`, `store_dreg_l`, `store_dreg_w`, `store_dreg_b`: integer register-file helpers for stacked `d0/d1/a0/a1/a6/a7` and live `d2-d7/a2-a5`.
- `inc_areg`, `dec_areg`: address-register update helpers for postincrement/predecrement modes, including A7 byte-size alignment behavior and `mia7_flg`/`mda7_flg`.
- `load_fpn1`, `load_fpn2`, `store_fpreg`: FP register-file helpers mapping FP0-FP7 between stacked/live FPU state and `FP_SRC`/`FP_DST`.
- `_denorm`, `dnrm_lp`, `_round`, `norm`, `unnorm_fix`, `set_tag_x`, `set_tag_d`, `set_tag_s`, `unf_res`, `unf_res4`, `ovf_res`, `ovf_res2`: shared numeric helpers for denormalization, rounding, normalization, type classification, and default exception results.
- `get_packed`, `decbin`, `bindec`, `binstr`: packed BCD input/output conversion helpers and tables (`PTENRN`, `PTENRP`, `PTENRM`).
- `facc_in_*`, `facc_out_*`, `facc_finish`, `restore`: data-access-error conversion exits that restore side effects and reshape the current FP exception frame into an access-error frame before branching to `_real_access`.

## Control Flow

The opening `fdbcc_*` predicate tail uses real `fb*` branches against the temporary FPSR condition codes. False predicates enter `fdbcc_false`, decrement the selected count data register via `fetch_dreg`/`store_dreg_l`, and either fall through when the counter reaches `-1` or update `EXC_PC` from `USER_FPIAR + displacement + 4`. Enabled BSUN only records `fbsun_flg`.

`_ftrapcc` and `_fscc` share the same predicate-dispatch shape: load stacked condition codes into `%fpsr`, jump through a 32-entry predicate table, and let each predicate block handle IEEE-aware vs IEEE-nonaware BSUN behavior. Nonaware tests inspect `nan_bit` in `FPSR_CC`, set `bsun_mask + aiop_mask` in `USER_FPSR`, then either return, trap/store, or set `fbsun_flg` depending on `FPCR_ENABLE`.

`_fscc` converges at `fscc_done`, where the computed byte result is stored. Data-register mode calls `store_dreg_b`; memory mode uses `EXC_EA` with `_dmem_write_byte`; postincrement and predecrement modes update address registers only after a successful write. Write failures branch through `fscc_err` to the shared access-error finish path.

`fmovm_dynamic` first computes the byte count from the dynamic register mask, calls `fmovm_calc_ea` even for zero masks to consume extension words and update EA state, then splits into move-out or move-in. Move-out builds a temporary supervisor stack buffer of selected FP registers and copies it to user memory with `_dmem_write`; move-in reads user memory into the stack and loads selected FP registers. Access failures restore address-register side effects before going to instruction/data access handlers.

`fmovm_calc_ea` is table-driven over the low six opcode EA bits. Simple `(An)`, `(An)+`, and `-(An)` cases directly read/update the saved or live address register. Displacement, absolute, and PC-relative forms read extension words through `_imem_read_word`/`_imem_read_long`. Indexed and memory-indirect forms parse full extension-word fields, optionally suppress base/index, read base/outer displacements, and may dereference intermediate addresses with `_dmem_read_long`.

`_load_fop` branches by opclass: register-to-register paths load FP register operands and classify them; memory-to-register paths compute the EA according to source format and fetch integer/single/double/extended/packed operands. Integer and simple finite operands are converted with FPU moves; denormals and SNANs have explicit bit-level conversions to extended internal form.

`fout` dispatches by destination format. Byte/word/long use hardware FPU conversion under caller-supplied rounding mode and store to Dn or memory. Single/double paths pre-check exponent ranges for underflow/overflow, use `unf_res`/`ovf_res` plus `dst_sgl`/`dst_dbl` for default results, and emit EXOP in `fp1` when enabled exceptions require it. Extended and packed paths repair EA with `_calc_ea_fout`, handle supervisor `-(a7)` through `_mem_write2`, and use `bindec` for packed-normal output.

The trailing access-error exits call `restore` with the operand size, set format-specific FSLW values in `EXC_VOFF`, rebuild the stack frame in `facc_finish`, restore saved FP/integer state, set the supervisor transaction modifier bit when needed, and branch to `_real_access`.

## State and Data

- `%a6` is the central exception-frame/work-area base. This chunk reads and writes `EXC_*`, `USER_FPCR`, `USER_FPSR`, `USER_FPIAR`, `FPSR_CC`, `FPSR_EXCEPT`, `FPSR_AEXCEPT`, `FPCR_ENABLE`, `FP_SRC`, `FP_DST`, `FP_SCR0`, `FP_SCR1`, `L_SCR*`, `STAG`, `DTAG`, and `SPCOND_FLG`.
- `SPCOND_FLG` carries cross-routine side-band state: `fbsun_flg`, `ftrapcc_flg`, `immed_flg`, `mia7_flg`, and `mda7_flg`.
- `EXC_EXTWPTR` is advanced while consuming extension/immediate data. Several paths increment it before memory reads and rely on access-error handlers to interpret the partially consumed instruction stream correctly.
- Live CPU registers are part of the emulated user state. `d0/d1/a0/a1/a6/a7` are stack-backed; `d2-d7/a2-a5` are live. Helper tables hide this split but make register index correctness critical.
- FP0/FP1 are scratch FPU registers for conversion and EXOP return. FP0/FP1 are restored in `facc_finish` from `EXC_FPREGS` before leaving through `_real_access`.
- Static tables encode condition dispatch, `fmovm` byte counts, predecrement mask reversal, overflow default results/ccodes, decimal powers of ten, and packed-decimal rounding-mode selection.

## Dependencies

Visible internal dependencies include `fetch_dreg`, `store_dreg_*`, `inc_areg`, `dec_areg`, `load_fpn*`, `store_fpreg`, `_dcalc_ea`, `_calc_ea_fout`, `set_tag_*`, `norm`, `unnorm_fix`, `_denorm`, `_round`, `unf_res`, `ovf_res`, `dst_sgl`, `dst_dbl`, `get_packed`, `decbin`, `bindec`, `binstr`, `restore`, and `facc_finish`.

External or cross-chunk references visible here include `_imem_read`, `_imem_read_word`, `_imem_read_long`, `_dmem_read`, `_dmem_read_byte`, `_dmem_read_word`, `_dmem_read_long`, `_dmem_write`, `_dmem_write_byte`, `_dmem_write_word`, `_dmem_write_long`, `_mem_write2`, `iea_iacc`, `iea_dacc`, `funimp_iacc`, `_real_access`, and arithmetic helpers such as `sintd0` referenced in comments for `bindec`.

This chunk also relies on many constants and frame offsets defined outside the chunk: `EXC_*`, `USER_*`, `FP_*`, `L_SCR*`, tag values (`NORM`, `ZERO`, `DENORM`, `UNNORM`, `INF`, `QNAN`, `SNAN`), exception masks/bits (`bsun_mask`, `aiop_mask`, `inex2_bit`, `unfl_bit`, `ovfinx_mask`, etc.), rounding modes, precision thresholds, and packed-decimal flags.

## Risks and Edge Cases

- Predicate emulation depends on loading only condition-code bits into `%fpsr`; any stale FPSR bits or incorrect `FPSR_CC` layout would change `fb*` predicate outcomes.
- BSUN behavior is split between setting sticky exception bits and deferring enabled exception handling through `SPCOND_FLG`. Callers must honor `fbsun_flg` and `ftrapcc_flg`; otherwise trap/BSUN delivery will be lost.
- Multiple EA routines update address registers before memory access and depend on `restore` for access-error rollback. Incorrect `SPCOND_FLG`, size, or mode decoding can leave postincrement/predecrement side effects visible after a fault.
- A7 is special-cased for byte increments/decrements and supervisor `-(a7)` write-outs. These paths are sensitive because writing to the active stack could corrupt the exception frame; `_mem_write2` and special early returns must be coordinated with callers outside this chunk.
- `fmovm_calc_ea` has table entries that point back to the table for invalid modes; if an invalid mode reaches it, control would jump into table data rather than a structured error path.
- `fmovm_data_in` allocates a temporary buffer on the supervisor stack and relies on balanced stack cleanup across success and fault paths; the `fmovm_in_err` branch occurs before popping the saved mask, so its stack shape is an important cross-check.
- Single/double/packed conversions are heavy on bitfield extraction and manually maintained guard/round/sticky bits. Off-by-one exponent thresholds or sticky-bit handling would affect IEEE exception flags and rounded results.
- `bindec` comments note that `bindec` currently scrambles `FP_SRC` for denorm inputs; `fout_pack` explicitly accepts that behavior. This is an intentional but fragile local contract.
- `decbin` and `bindec` temporarily alter `%fpcr`/`%fpsr`; cleanup paths must clear or restore them. Any early exit added later would need matching cleanup.
- Access-error frame construction in `facc_finish` rewrites stack words by fixed offsets after `unlk %a6`; it assumes the exact incoming frame layout from the unimplemented FP handler.

## Unresolved Cross-Chunk References

- The callers that interpret `SPCOND_FLG` values (`fbsun_flg`, `ftrapcc_flg`, `mia7_flg`, `mda7_flg`, `immed_flg`) are outside this chunk and determine final exception-frame repair.
- Memory-access helper contracts are outside this chunk: exact return convention in `d1`, how `a0/a1/d0` are consumed, and how `_mem_write2` avoids supervisor-stack corruption.
- Instruction-access handlers `iea_iacc`, `iea_dacc`, `funimp_iacc`, and `_real_access` are outside this range; this chunk prepares FSLW/EA/PC state but does not show final OS handoff.
- Constants for frame offsets, tags, rounding modes, thresholds, and exception masks are defined elsewhere and are required to validate bit positions used by `bfextu`, `bfins`, `btst`, and `ori`.
- Earlier parts of `fdbcc` and later routines after `restore` are not in this chunk; the full condition-dispatch setup and any additional access-error repair logic need adjacent chunk reports.
