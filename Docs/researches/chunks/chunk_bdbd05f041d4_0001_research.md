# Chunk Research: chunk_bdbd05f041d4_0001

Source path: `sources/linux/arch/m68k/ifpsp060/src/fpsp.S`  
Line range: 1-7887

## Scope and Role

This chunk is the opening third of Motorola's M68060 Floating Point Software Package (`fpsp.S`). It starts with the package license, the `_060FPSP_TABLE` entry table, the OS callout stubs, stack-frame constants, FPSR/FPCR bit definitions, and shared mathematical constants. It then defines the first wave of FPSP exception handlers and a large part of the transcendental math implementation used by unimplemented floating-point instruction emulation.

The visible code is m68k assembly for privileged exception handling. It expects 68060 exception stack frames, FPU state frames (`fsave`/`frestore`), the processor control register (`pcr`), user/supervisor stack distinctions, and OS-provided instruction/data memory access hooks. It is not a standalone library routine: most handlers restore or synthesize CPU/FPU exception state and then branch to callouts that are resolved through `_060FPSP_TABLE`.

## Visible APIs and Entry Points

- `_060FPSP_TABLE` exposes branch entries for `_fpsp_snan`, `_fpsp_operr`, `_fpsp_ovfl`, `_fpsp_unfl`, `_fpsp_dz`, `_fpsp_inex`, `_fpsp_fline`, `_fpsp_unsupp`, and `_fpsp_effadd`.
- The callout stubs `_fpsp_done`, `_real_ovfl`, `_real_unfl`, `_real_inex`, `_real_bsun`, `_real_operr`, `_real_snan`, `_real_dz`, `_real_fline`, `_real_fpu_disabled`, `_real_trap`, and `_real_access` indirect through offsets stored before/around `_060FPSP_TABLE`. Each preserves `%d0`, pushes the resolved target address, restores `%d0`, and returns through `rtd`.
- Memory hook stubs `_imem_read`, `_dmem_read`, `_dmem_write`, `_imem_read_word`, `_imem_read_long`, `_dmem_read_byte`, `_dmem_read_word`, `_dmem_read_long`, `_dmem_write_byte`, `_dmem_write_word`, and `_dmem_write_long` use the same table-offset callout pattern.
- Main exception entry points visible in this range are `_fpsp_ovfl`, `_fpsp_unfl`, `_fpsp_unsupp`, `_fpsp_effadd`, `_fpsp_operr`, `_fpsp_snan`, `_fpsp_inex`, `_fpsp_dz`, `_fpsp_fline`, and `_fpsp_unimp`.
- Shared helper entry points visible here include `fix_skewed_ops`, `funimp_skew`, `_mem_write2`, and `tbl_trans`.
- Math/transcendental helper entry points visible here include `ssin`, `scos`, `ssind`, `scosd`, `ssincos`, `ssincosd`, `stan`, `stand`, `satan`, `satand`, `sasin`, `sasind`, `sacos`, `sacosd`, `setox`, `setoxd`, `setoxm1`, `setoxm1d`, `sgetexp`, `sgetexpd`, `sgetman`, `sgetmand`, `scosh`, `scoshd`, and the start of `ssinh`.

## Stack Frame and State Model

- `LOCAL_SIZE` is 192 bytes. The local frame rooted at `%a6` stores saved data/address registers, `fp0`/`fp1`, FPCR/FPSR/FPIAR, decoded opwords, scratch operands (`FP_SRC`, `FP_DST`, `FP_SCR0`, `FP_SCR1`), exception metadata, and special-condition flags.
- `EXC_*` constants model the 68060 exception frame fields: SR, PC, vector offset, effective address, saved data/address registers, and saved FPU registers.
- `USER_FPCR`, `USER_FPSR`, and `USER_FPIAR` hold the user's control/status/instruction-address registers while handlers clear hardware FPCR/FPSR to emulate operations without immediately retrapping.
- `STAG` and `DTAG` classify operands as `NORM`, `ZERO`, `INF`, `QNAN`, `DENORM`, `SNAN`, or `UNNORM`. These tags feed both exception handling and `tbl_trans` dispatch.
- `SPCOND_FLG` encodes special stack/effective-address cases such as `ftrapcc`, `bsun`, `(a7)+`, `-(a7)`, `fmovm`, and immediate operands. Many supervisor-stack paths shift exception frames manually when an emulated memory operation writes into the current exception frame.
- `STORE_FLG` suppresses destination register stores for operations such as `fcmp` and `ftst`.
- The code uses `FPSR_EXCEPT`, `FPSR_AEXCEPT`, `FPCR_ENABLE`, and condition-code bytes directly. Exception priority is typically found by masking enabled exceptions against `FPSR_EXCEPT` and using `bfffo` over the exception byte.

## Control Flow by Handler

### Overflow and Underflow

`_fpsp_ovfl` and `_fpsp_unfl` have parallel structure. They save the busy FPU frame into `FP_SRC`, save volatile CPU/FPU state, fetch the faulting instruction through `_imem_read_long`, and split fmove-out opclass 3 from other opclasses.

For opclass 0/2-style operations, they correct skewed source formats with `fix_skewed_ops`, tag source and optional destination operands, load dyadic destinations with `load_fpn2`, normalize unnnormalized operands through `unnorm_fix`, and emulate the instruction by indexing `tbl_unsupp` with the command extension. The default result in `fp0` is stored back with `store_fpreg`; the exceptional operand in `fp1` is inserted into an FPU state frame when enabled exceptions must be forwarded.

The disabled-exception path restores state and exits through `_fpsp_done`. Enabled overflow/underflow paths create an exception status in the fsave frame and branch to `_real_ovfl` or `_real_unfl`. If overflow is disabled but inexact is enabled, the overflow handler forces an inexact callout through `_real_inex`. The underflow handler has an extra guard for a 68060 multiplier false-underflow case where the emulated result shows no real underflow; it checks `FPSR_EXCEPT` before reinserting underflow or inexact.

For fmove-out paths, both handlers call `fout` to store the default result, then handle enabled exceptions or trace conversion to `_real_trace`.

### Unsupported Data Type

`_fpsp_unsupp` handles unimplemented data types, including DENORM/UNNORM operands and packed format operations. It saves the user or supervisor stack pointer, fetches the instruction from FPIAR, clears special flags, and separates fmove-out opclass 3 from other operations. Packed opclass two is detected by the opclass/source-format field.

Non-packed input operations call `fix_skewed_ops`, `set_tag_x`, `unnorm_fix`, and optionally `load_fpn2`; then dispatch through `tbl_unsupp`. If no enabled exception is present, results are stored unless the op is `fcmp` or `ftst`. If an enabled exception is present, the code either reinserts a matching fsave exception status or forces overflow/underflow frames when enabled inexact is coupled with disabled overflow/underflow.

Packed input operations call `get_packed`, tag the converted source, emulate through `tbl_unsupp`, and include explicit user/supervisor stack-pointer correction for packed addressing modes. Packed fmove-out loads the source FP register with `load_fpn1`, uses `fout`, and only expects SNAN, OPERR, or INEX as enabled exceptions. Supervisor `-(a7)` packed move-out cases shift the exception frame down and write the default result where the original frame sat.

`fix_skewed_ops` converts 68060-skewed single/double representations for denormals, zeros, infinities, and NaNs back to canonical extended format. `funimp_skew` performs the reverse when a corrected source must be restored to an fsave frame that should look like hardware output.

### Unimplemented Effective Address

`_fpsp_effadd` first checks `pcr` for disabled FPU state, because unimplemented effective-address exceptions can arrive before the higher-priority FPU-disabled condition. If disabled, `iea_disabled` calculates instruction length, builds an FPU-disabled frame, and branches to `_real_fpu_disabled`.

For immediate extended or packed operands, the handler reads instruction-stream data through `_imem_read`, converts packed data with `decbin` when needed, tags operands, loads dyadic destinations, dispatches through `tbl_unsupp`, and stores results with `store_fpreg` unless `STORE_FLG` blocks it. It updates FPIAR/current/next PC fields before returning or reinserting an exception via `frestore`.

For dynamic `fmovm.x`, it calls `fmovm_dynamic`; for control-register `fmovm.l`, it calls `fmovm_ctrl`. Supervisor stack-pointer predecrement/postincrement cases have specialized paths that rewrite the exception stack before returning or tracing. Instruction-fetch failures become access-error frames through `iea_iacc`; data access failures use `iea_dacc`. Both route to `_real_access`.

### OPERR, SNAN, INEX, DZ, FLINE, and Unimplemented Instruction

`_fpsp_operr`, `_fpsp_snan`, and `_fpsp_dz` primarily repair skewed source operands and branch to the corresponding real OS handler. OPERR and SNAN also emulate fmove-out default stores that hardware failed to perform before an enabled exception. Integer fmove-out defaults are stored through `_dmem_write_{byte,word,long}` or `store_dreg_{b,w,l}`; SNAN floating move-out builds quieted/propagated NaN encodings for single, double, and extended formats and uses `_calc_ea_fout` for extended effective-address correction.

`_fpsp_inex` re-emulates opclass 0/2 instructions so the destination FP register contains the correct default result before `_real_inex`. It special-cases long integer sources for `fabs`/`fneg`, handles `fmovecr` through `smovcr`, and uses `fout` for fmove-out defaults.

`_fpsp_fline` distinguishes FP-unimplemented, FPU-disabled, and ordinary F-line stack frames. It also detects a 68060 feature where `fmovecr` with a non-zero effective-address field arrives as F-line illegal; it converts the frame either to FPU-disabled or FP-unimplemented form.

`_fpsp_unimp` handles type-0 FPgen transcendental/unimplemented instructions and type-1 `ftrapcc`, `fdbcc`, and `fscc`. Type-0 loads operands via `_load_fop`, builds a `tbl_trans` index from opcode and source tag, invokes the selected emulation routine, stores results or reinserts fsave exceptions, and handles trace conversion. Type-1 calls `_ftrapcc`, `_fdbcc`, or `_fscc`; may convert the frame to BSUN (`_real_bsun`), TRAP (`_real_trap`), TRACE (`_real_trace`), or normal `_fpsp_done`.

## Dispatch Tables and Math Kernels

`tbl_trans` is a 0x1c0-entry word-offset dispatch table indexed by instruction extension and source tag. It maps transcendental operations and special operand classes to routines such as `ssinh`, `slognp1`, `setoxm1`, `stanh`, `satan`, `sasin`, `satanh`, `ssin`, `stan`, `setox`, `stwotox`, `stentox`, `slogn`, `slog10`, `slog2`, `scosh`, `sacos`, `scos`, `sgetexp`, `sgetman`, `ssincos`, and shared special-result handlers like `src_zero`, `src_inf`, `src_qnan`, `src_snan`, `t_operr`, `t_dz2`, and `ld_*`.

The visible math code includes:

- sine/cosine/sincos kernels using range reduction by `PITBL`, polynomial coefficients `SINA*` and `COSB*`, a slow reduction loop for large arguments (`SREDUCEX`), denormal/tiny paths, and a cross-routine cosine store through `sto_cos`;
- tangent using rational approximation coefficients `TANP*` and `TANQ*`, table-based or loop-based argument reduction, and denormal/tiny passthrough;
- arctangent using an `ATANTBL` table for midrange arguments, separate small and large polynomial paths, and +/- pi/2 saturation for huge inputs;
- arcsine and arccosine built using `satan`, square root identities, direct +/- pi/2 or pi returns at exact endpoints, and invalid-operation generation for out-of-domain inputs;
- exponential and expm1 using 64-entry `EEXPTBL`, split `log2/64` constants, scale/adjscale reconstruction, overflow/underflow helper exits, and small-input polynomial/tiny-denormal handling;
- `sgetexp` and `sgetman`, including denormal normalization through `norm`;
- cosh and the start of sinh, both built on `setox`/`setoxm1` plus scaling for large but not huge arguments.

The requested range ends at line 7887 inside the large-argument branch of `ssinh`, immediately after saving a reduced argument pointer in `%a0`; the rest of `ssinh`, `ssinhd`, and later hyperbolic/logarithm routines are outside this chunk.

## Dependencies

- OS integration is through `_060FPSP_TABLE` offsets. The table must provide real exception handlers, done/trace/trap/access callouts, and instruction/data memory read/write functions.
- FPU-state manipulation depends on 68060 `fsave`, `frestore`, `fmovm`, `fmov`, and exception-frame layout semantics. Many paths assume exact exception vector offsets such as BSUN `0xc0`, INEX `0xc4`, DZ `0xc8`, UNFL `0xcc`, OPERR `0xd0`, OVFL `0xd4`, and SNAN `0xd8`.
- Instruction decode depends on `EXC_OPWORD`, `EXC_EXTWORD`/`EXC_CMDREG`, bit-field extraction (`bfextu`), and format/opclass bits documented in comments.
- This chunk calls helpers defined later in the same file, including `set_tag_x`, `unnorm_fix`, `load_fpn1`, `load_fpn2`, `store_fpreg`, `store_dreg_{b,w,l}`, `fout`, `tbl_unsupp`, `get_packed`, `decbin`, `fmovm_dynamic`, `fmovm_calc_ea`, `fmovm_ctrl`, `_calc_ea_fout`, `_load_fop`, `_ftrapcc`, `_fdbcc`, `_fscc`, `smovcr`, `norm`, `dnrm_lp`, `sto_cos`, `t_catch`, `t_inx2`, `t_pinx2`, `t_extdnrm`, `t_operr`, `t_ovfl`, `t_ovfl2`, `t_unfl2`, `t_minx2`, and many `src_*`/`ld_*` special-result routines.
- `tbl_trans` references math routines not visible in this chunk, including `stanh`, `slogn`, `slognp1`, `slog10`, `slog2`, `satanh`, `stwotox`, `stentox`, and dyadic arithmetic helpers for `fmod`, `frem`, and `fscale`.

## Risks and Invariants

- Stack-frame rewrites are fragile. Many supervisor `-(a7)` and `(a7)+` paths intentionally move exception-frame words and default-result payloads by exact byte offsets. Any change to `LOCAL_SIZE`, `EXC_*` offsets, or result size assumptions can corrupt the return frame.
- The callout stubs assume the `_060FPSP_TABLE-0x80+offset` layout and use PC-relative offsets plus `rtd`. A port must preserve this ABI or rewrite all callout indirection consistently.
- FPU state restoration order matters. Comments repeatedly require restoring FP registers/control registers before `frestore`, because intervening floating-point instructions could retrigger or disturb pending exception state.
- Exception precedence is encoded manually with exception-byte masks and `bfffo`; changing FPSR/FPCR bit definitions would alter behavior across all handlers.
- The code often clears current FPCR/FPSR before emulation to avoid recursive traps, then restores the user's FPCR only for the final operation intended to raise flags. Accidentally moving the restore earlier changes observable exceptions.
- Packed, denormal, and unnormalized paths depend on later helper routines preserving registers and operand pointers as assumed. For example, `fix_skewed_ops` relies on `norm` not changing `%a0`.
- Several exact-overflow/inexact cases deliberately force an overflow frame to make the eventual inexact handler receive the exceptional operand. Simplifying those branches can lose required EXOP state.
- Math kernels use hand-tuned coefficient tables, reduced-precision constants, and final-operation exception capture via `t_*` helpers. Reordering floating-point operations can change both last-operation exception reporting and numerical monotonicity.
- This chunk contains non-ASCII copyright text in comments, but code edits should avoid unrelated encoding churn.

## Unresolved Cross-Chunk References

- `ssinh` is incomplete in this chunk. Lines after 7887 complete its large-argument path and define `ssinhd`.
- `tbl_unsupp`, the main opclass emulation table used by overflow/underflow/unsupported/effective-address/inexact handlers, is not defined until later in the file.
- Core operand helpers (`set_tag_x`, `unnorm_fix`, `norm`, `dnrm_lp`, `load_fpn*`, `store_fpreg`, `_load_fop`, `fout`, `get_packed`, `decbin`) are only referenced here; their definitions and register-clobber contracts must be checked in later chunks.
- Exception/access helper exits such as `facc_out_*`, `t_catch`, `t_inx2`, `t_pinx2`, `t_extdnrm`, `t_operr`, `t_ovfl*`, and `t_unfl*` are referenced but not visible here.
- `tbl_trans` references many later math routines and special-result handlers, so this chunk alone cannot validate the complete unimplemented-instruction dispatch surface.
- The OS-side implementations of the callout table entries are not in this file; integration correctness depends on external code installing compatible offsets and memory-access semantics.
