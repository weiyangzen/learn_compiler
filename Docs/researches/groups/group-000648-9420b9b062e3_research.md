## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_signbits_r.s`
- Purpose: exercises `SIGNBITS` on full 32-bit data registers, always writing the result into `.L` of various destination regs, including source/dest aliasing with `R0.L = SIGNBITS R0`.
- Key items: `# mach: bfin`, `.include "testutils.inc"`, `imm32`, `CHECKREG`, `pass`; inputs cover strongly negative, small positive, zero-leading, and all-ones patterns.
- Integration/risk/study: validates DSP32 shift/signbit decode and low-half writeback only; good alias coverage, but no flag/exception behavior is checked.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_signbits_rh.s`
- Purpose: same `SIGNBITS` coverage, but the source operand is `Rn.H`, so this isolates sign-bit counting on upper 16-bit halves.
- Key items: repeated `R?.L = SIGNBITS R?.H` sequences with expected counts like `1`, `2`, `3`, `6`, and `0`.
- Integration/risk/study: useful for verifying halfword extraction before sign-counting and low-half destination packing; no ASTAT/flag side effects are validated.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_signbits_rl.s`
- Purpose: tests `SIGNBITS` on `Rn.L`, including zero, single-bit, negative halfword, and dense leading-sign patterns.
- Key items: mixes source/dest aliasing, preserved high halves, and counts such as `0x000F`, `0x0005`, `0x0002`.
- Integration/risk/study: complements the `R` and `R.H` variants by isolating low-half behavior; expected values show that only `.L` changes while upper halves remain intact.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_vmax.s`
- Purpose: verifies single-operand `VIT_MAX` in both `(ASL)` and `(ASR)` forms, mostly by writing the computed value into `.L`.
- Key items: `A0 = R2` is seeded once, then `R?.L = VIT_MAX(R?) (ASL/ASR)` is checked across multiple patterns.
- Integration/risk/study: targets SIMD/Viterbi-style max selection and shift mode decode; it does not check flags or any accumulator side effects beyond final GPR values.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_vmaxvmax.s`
- Purpose: covers two-input `VIT_MAX(Ra, Rb)` returning full registers, in both `(ASL)` and `(ASR)` modes.
- Key items: chained full-register updates like `R1 = VIT_MAX(R1, R0) (ASL)` and later ASR chains validate lane-wise propagation through multiple dependencies.
- Integration/risk/study: stronger integration test than `c_dsp32shift_vmax.s` because it stresses read-after-write chains and two-source decode; still no flag or accumulator verification.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shiftim_a0alr.s`
- Purpose: tests accumulator `A0` immediate left shift, arithmetic/logical right shift, and rotate, then reads back via `A0.w`.
- Key items: `A0.L/A0.H` packing, `A0 = A0 << imm`, `A0 >>> imm`, `A0 >> imm`, `ROT A0 BY imm`; raw `.dw` opcodes are used for 32-bit shift encodings.
- Integration/risk/study: important for accumulator datapath and assembler/decoder edge cases; comments are stale in places, so `CHECKREG` is the reliable oracle.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shiftim_af.s`
- Purpose: checks full-register arithmetic shift immediate behavior without saturation.
- Key items: left shifts `Rn = Rn << imm` and arithmetic right shifts `R? = R? >>> imm` across large counts up to `31`.
- Integration/risk/study: this is the baseline arithmetic-shift test for 32-bit regs; no ASTAT saturation or overflow state is examined.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shiftim_af_s.s`
- Purpose: same full-register arithmetic shift coverage, but left shifts use saturated form `(S)`.
- Key items: expected saturation endpoints `0x7FFFFFFF` and `0x80000000` show signed clamp behavior; right-shift checks match non-saturating arithmetic semantics.
- Integration/risk/study: good signed-overflow regression file; saturation flags are still not checked, only final register contents.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shiftim_ahalf_ln.s`
- Purpose: arithmetic left shifts on half registers with negative-heavy inputs, covering `R?.L`/`R?.H` as both sources and destinations.
- Key items: patterns include `R?.L = R?.L << imm`, `R?.L = R?.H << imm`, and `R?.H = R?.L << imm` with large counts up to `15`.
- Integration/risk/study: useful for halfword truncation and sign-sensitive left-shift behavior; some setup blocks are more chain-oriented than directly checked, so traceability relies on later `CHECKREG`s.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shiftim_ahalf_ln_s.s`
- Purpose: saturated counterpart to `c_dsp32shiftim_ahalf_ln.s`, checking signed halfword clamp behavior.
- Key items: `(S)` forms force many results to `0x7FFF`/`0x8000` in `.L` or `.H`, while preserving the untouched halfword.
- Integration/risk/study: especially valuable for per-halfword saturation logic; the file does not inspect ASTAT saturation bits.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shiftim_ahalf_lp.s`
- Purpose: arithmetic left shifts on positive halfword data, again across `RLx`, `RHx`, and mixed source/destination pairings.
- Key items: staged scenarios verify immediate counts from `0` to `15`, both low-half and high-half writeback, and cross-register dependency chains.
- Integration/risk/study: complements the negative-input file by making truncation/bit growth easier to reason about; overflow is observed only through final values.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shiftim_ahalf_lp_s.s`
- Purpose: saturated positive-halfword left-shift coverage.
- Key items: `(S)` is applied across low/high half destinations, with frequent clamps to `0x7FFF`.
- Integration/risk/study: this is a dense saturation matrix for halfword arithmetic shifts; right-shift or flag behavior is out of scope.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shiftim_ahalf_rn.s`
- Purpose: arithmetic right shifts on negative halfword data and negative high-half sources.
- Key items: `>>>` is used throughout on `.L` and `.H`; some blocks inject literal negatives like `R2.L = -15` and `R3.L = -16`.
- Integration/risk/study: verifies sign extension on 16-bit arithmetic right shifts; some blocks reuse prior register state or reload the same reg twice, so expected values matter more than the comments.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shiftim_ahalf_rn_s.s`
- Purpose: saturated-labeled version of the previous arithmetic right-shift file.
- Key items: instruction forms and expected results are effectively the same as the non-`_s` variant because right shifts do not saturate here.
- Integration/risk/study: likely exists to keep opcode-form coverage symmetric; useful for confirming `(S)` does not perturb arithmetic right-shift results.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shiftim_ahalf_rp.s`
- Purpose: arithmetic right shifts on mostly positive halfword data, including mixed `R?.H >>> imm` to `R?.L` cases.
- Key items: checks low-count and high-count behavior, plus preserved untouched halves in full 32-bit regs.
- Integration/risk/study: contrasts with the negative-input arithmetic right-shift file by making sign-fill effects minimal or absent.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shiftim_ahalf_rp_s.s`
- Purpose: saturated-labeled variant of the positive arithmetic right-shift file.
- Key items: results match the non-saturated version because right shifts are not clamp-producing in these cases.
- Integration/risk/study: still useful for assembler/decoder coverage of the `(S)` encoding on right-shift forms.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shiftim_ahh.s`
- Purpose: vector halfword arithmetic shifts on full D regs using `(V)` encoding.
- Key items: left shifts like `R4 = R4 << 9 (V)` and arithmetic right shifts like `R7 = R0 >>> 1 (V)` operate per 16-bit lane.
- Integration/risk/study: good lane-wise SIMD regression file; right-shift expectations make sign-extension differences visible per halfword.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shiftim_ahh_s.s`
- Purpose: saturated vector halfword arithmetic shifts using `(V, S)`.
- Key items: left shifts clamp lanes independently to `0x7FFF/0x8000`; right-shift vector results match the non-saturating file.
- Integration/risk/study: strong per-lane saturation coverage; no explicit ASTAT validation.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shiftim_amix.s`
- Purpose: mixed arithmetic-shift regression spanning halfword ops, vector ops, accumulator shifts, full-register immediate shifts, saturation, and signed/unsigned-looking data patterns.
- Key items: covers `R?.H/L << imm`, `R? << imm`, `ASHIFT R4 BY R1.L`, `A0 = A0 << 3`, `>>>`, and `(S)` forms.
- Integration/risk/study: broad integration file for decoder consistency across addressing domains; comments and some inline result notes disagree with `CHECKREG`, so the checks are authoritative.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shiftim_lf.s`
- Purpose: full-register logical shift immediate coverage.
- Key items: left shifts match arithmetic left behavior, while right shifts use `>>` and therefore zero-fill rather than sign-extend.
- Integration/risk/study: primary contrast file against `c_dsp32shiftim_af.s`; it does not explore saturation or flag effects.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shiftim_lhalf_ln.s`
- Purpose: logical left shifts on half registers with negative-style source patterns and mixed source/destination halves.
- Key items: `R?.L = R?.L << imm`, `R?.L = R?.H << imm`, and `R?.H = R?.L << imm`, plus large counts up to `15`.
- Integration/risk/study: unlike arithmetic-halfword files, this is about logical packing/truncation, not signed clamp; good for halfword writeback placement.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shiftim_lhalf_lp.s`
- Purpose: logical left shifts on positive halfword data.
- Key items: covers RL/RH source-destination combinations, chained dependencies, and escalating shift counts.
- Integration/risk/study: simpler to reason about than the negative-input file because no sign semantics are involved; still checks truncation aggressively.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shiftim_lhalf_rn.s`
- Purpose: logical right shifts on negative halfword patterns, emphasizing zero-fill rather than arithmetic sign extension.
- Key items: uses `>>` on `.L` and `.H`, with explicit negative literals and mixed full-register preservation.
- Integration/risk/study: a good pair with `c_dsp32shiftim_ahalf_rn.s`; the expected values show the semantic gap between logical and arithmetic right shift.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shiftim_lhalf_rp.s`
- Purpose: logical right shifts on positive halfword data, including high-half-to-low-half transfers.
- Key items: immediate counts range from `0/1` through `15`, with a few `LSHIFT` explicit forms.
- Integration/risk/study: mostly verifies decode and zero-fill behavior; several blocks also validate that unaffected halves stay preserved.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shiftim_lhh.s`
- Purpose: vector halfword logical shifts with `(V)` encoding.
- Key items: left shifts operate lane-wise; right shifts use logical `>> (V)`, so high bits are zero-filled per 16-bit lane.
- Integration/risk/study: contrast file to `c_dsp32shiftim_ahh.s`; especially useful for checking that vector right shift does not sign-extend.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shiftim_lmix.s`
- Purpose: mixed logical-shift regression across halfword, vector, accumulator, and full-register forms.
- Key items: includes `R?.H/L << imm`, `R? << imm`, `R? >> imm`, `A0 = A0 << 3`, and signed-looking inputs to expose zero-fill behavior.
- Integration/risk/study: broad logical-shift counterpart to `c_dsp32shiftim_amix.s`; comments are not always trustworthy, but the check values clearly encode intended semantics.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shiftim_rot.s`
- Purpose: tests immediate rotate on full 32-bit data registers with both positive and negative counts.
- Key items: `ROT Rn BY imm` and `ROT Rn BY -imm` cover counts like `1`, `5`, `24`, `31`, and `-22`.
- Integration/risk/study: useful for barrel-shifter wraparound semantics and sign handling of negative counts; flags are not inspected.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dspldst_ld_dr_i.s`
- Purpose: baseline aligned word-load test from address regs `I0-I3` without pointer modification.
- Key items: `loadsym` seeds four tables, `R? = [Ix]` loads repeat in different register permutations, and `.data` sections hold predictable incrementing patterns.
- Integration/risk/study: isolates plain data-register load semantics and alignment; no post-modify, circular addressing, or exception behavior is exercised.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dspldst_ld_dr_ipp.s`
- Purpose: word loads with post-increment and post-decrement addressing.
- Key items: `R? = [ I? ++ ]` first walks forward through large tables, then `R? = [ I? -- ]` walks backward from the advanced positions.
- Integration/risk/study: validates address-generator update logic and data sequencing; depends on sufficiently long data tables and aligned words.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dspldst_ld_dr_ippm.s`
- Purpose: word loads with explicit modify regs via `[ I? ++ M? ]`.
- Key items: `M0..M3` are set to `0` or `4`, then changed mid-test; readback proves that the load and modify happen in the right order.
- Integration/risk/study: stronger AGU coverage than plain `++`; it does not test circular buffers or negative modifiers.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dspldst_ld_drhi_i.s`
- Purpose: loads 16-bit memory values into `R?.H` from fixed addresses.
- Key items: `R?.H = W [Ix]` with zero-initialized regs makes placement obvious; expected words take the upper halfword from memory while the lower half stays zero.
- Integration/risk/study: useful endianness/packing test for halfword-to-high-half loads; no pointer movement is involved.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dspldst_ld_drhi_ipp.s`
- Purpose: same high-halfword load, but with post-increment and post-decrement.
- Key items: `W [ I? ++ ]` advances by halfword, so expected results alternate through low/high 16-bit pieces of the `.dd` data stream.
- Integration/risk/study: good for validating byte-step `+2` behavior and little-endian word splitting.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dspldst_ld_drlo_i.s`
- Purpose: loads 16-bit memory values into `R?.L` from fixed addresses.
- Key items: `R?.L = W [Ix]` reads the low halfword and leaves upper halves at their initialized zero value.
- Integration/risk/study: complements the `drhi` file by isolating low-half placement; no sign-extension behavior is checked.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dspldst_ld_drlo_ipp.s`
- Purpose: low-halfword loads with post-increment and post-decrement addressing.
- Key items: expected values show the halfword stream stepping through adjacent 16-bit slices of the 32-bit `.dd` data.
- Integration/risk/study: another address-generator plus endianness regression; useful when debugging halfword stride bugs.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dspldst_st_dr_i.s`
- Purpose: stores full 32-bit D regs to fixed `I` addresses, then reloads them for verification.
- Key items: `[ I? ] = R?` and later `R? = [ I? ]`; the same locations are overwritten with several different source-register permutations.
- Integration/risk/study: baseline aligned store-path test; it does not cover pointer updates or partial-word merge behavior.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dspldst_st_dr_ipp.s`
- Purpose: full-word stores with post-increment and post-decrement.
- Key items: writes sequentially into zeroed buffer regions, reloads from reset base pointers to confirm forward writes, then writes backward from offset base addresses and reloads again.
- Integration/risk/study: strong store+AGU integration test; the file intentionally reserves blank `.data` space for destructive writes.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dspldst_st_dr_ippm.s`
- Purpose: full-word stores using explicit modify regs `M0..M3`.
- Key items: `[ I? ++ M? ] = R?` followed by symmetric readback with the same modifiers; here all modifiers are `4`.
- Integration/risk/study: validates post-modify store addressing and loadback consistency; modifier variety is limited.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dspldst_st_drhi_i.s`
- Purpose: stores `R?.H` as 16-bit memory writes at fixed addresses, then reloads full words.
- Key items: `W [Ix] = R?.H`; expected 32-bit memory words combine the new high-halfword with the original untouched neighboring halfword from `.data`.
- Integration/risk/study: important merge test for partial-word stores and endianness; only aligned halfword writes are covered.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dspldst_st_drhi_ipp.s`
- Purpose: high-halfword stores with post-inc/post-dec addressing.
- Key items: successive `W [ I? ++ ] = R?.H` writes pack into adjacent halfwords, and later readback via full-word loads verifies pairing.
- Integration/risk/study: this is dense evidence for halfword address stepping and overwrite ordering; behavior is endian-sensitive by construction.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dspldst_st_drlo_i.s`
- Purpose: stores `R?.L` to fixed memory addresses as halfwords, then reloads full words.
- Key items: `W [Ix] = R?.L` overwrites the low halfword of each 32-bit memory word while preserving the other half.
- Integration/risk/study: useful counterpart to `st_drhi_i`; expected full-word results make halfword merge semantics explicit.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dspldst_st_drlo_ipp.s`
- Purpose: low-halfword stores with post-increment and post-decrement.
- Key items: sequential halfword stores create packed 32-bit readback patterns like `0x23453456`, then reverse-direction stores are validated from offset bases.
- Integration/risk/study: strong endianness and pointer-update test for partial stores; blank buffer space is used as the write target.

## `sources/binutils-gdb/sim/testsuite/bfin/c_except_illopcode.S`
- Purpose: operating-environment exception test for illegal opcodes in supervisor/user flow.
- Key items: `# sim: --environment operating`, EVT3 is written at `0xFFE0200C`, raw `.dd 0xFFFFFFFF` words provoke exceptions, and `exception_handler` advances `RETX` by `4`.
- Integration/risk/study: good check of exception-vector plumbing and illegal-instruction restart semantics; it relies on raw opcodes and direct MMR writes, so it is simulator-model sensitive.

## `sources/binutils-gdb/sim/testsuite/bfin/c_except_sys_sstep.S`
- Purpose: tests supervisor single-step exception handling.
- Key items: full event table setup, `SYSCFG = 1` enables single-step, handler inspects `SEQSTAT` EXCAUSE `0x10`, increments `R4`, and disables stepping on `EXCPT 3`.
- Integration/risk/study: the check `R4 == 0x0b` bakes in a specific executed-instruction count, so this is sensitive to precise simulator pipeline/event timing.

## `sources/binutils-gdb/sim/testsuite/bfin/c_except_user_mode.S`
- Purpose: validates user-mode execution and how `RAISE` events/privileged returns are handled after an `RTI` transition from boot code.
- Key items: installs the full EVT table, jumps to `STARTUSER`, then issues `RAISE 2` and `RAISE 5..15`; handlers mutate `I0-I3`, `M0-M3`, and return addresses.
- Integration/risk/study: this is really a privilege and return-path test more than a pure raise test; much of the logic depends on handlers skipping faulting instructions by patching `RETN/RETI/RETX`.

## `sources/binutils-gdb/sim/testsuite/bfin/c_interr_disable.S`
- Purpose: verifies `CLI`/`STI` interrupt masking against the hardware timer.
- Key items: uses timer MMRs `TCNTL/TPERIOD/TCOUNT/TSCALE`, installs `THANDLE`, and tracks service count in `R7`.
- Integration/risk/study: timing is padded with many `NOP`s and `CSYNC`s, so the file assumes a specific cycle-visible timer model; it is a good regression for pending-interrupt release on `STI`.

## `sources/binutils-gdb/sim/testsuite/bfin/c_interr_disable_enable.S`
- Purpose: extends the previous timer-mask test to confirm re-enabled timer interrupts and a separate software `RAISE 7` both fire.
- Key items: `R7` counts timer hits in `THANDLE`, `P1` counts IVG7 hits, and the test reprograms `TCOUNT` after the first `STI`.
- Integration/risk/study: combines hardware timer latency with explicit software interrupt dispatch, so ordering assumptions are stronger than in `c_interr_disable.S`.

## `sources/binutils-gdb/sim/testsuite/bfin/c_interr_excpt.S`
- Purpose: routes `EXCPT 1..15` through the operating-environment event table and proves handler execution via final register state.
- Key items: EVT bootstrapping plus a central `XHANDLE` that performs arithmetic on `R0-R3`; other handlers write distinct constants into other regs.
- Integration/risk/study: useful for exception/event dispatch correctness and handler return instructions; comments say “RTX” generically, but actual handler return types vary by vector.

## `sources/binutils-gdb/sim/testsuite/bfin/c_interr_loopsetup_stld.S`
- Purpose: stresses hardware loops, DSP MAC/divide instructions, and load/store side effects inside `LSETUP` regions.
- Key items: `LSETUP`, dual-issue MAC/load forms like `A1 += ... || R0 = [I0++] || R1 = [I1++]`, later store loops to `DATA0/DATA1`, and accumulator folding back into GPRs.
- Integration/risk/study: this is a dense pipeline/instruction-interaction test rather than a minimal unit test; the `MY_GEN_INT(...)` hooks are commented out, so current behavior is loop/dataflow centric.

## `sources/binutils-gdb/sim/testsuite/bfin/c_interr_nested.S`
- Purpose: validates nested software interrupts generated from within handlers.
- Key items: `THANDLE` raises 5, `I9HANDLE` raises 8, `I14HANDLE` raises 12, and `I11HANDLE` snapshots `R0-R4` into `I0-I3/M0`.
- Integration/risk/study: a strong nesting-order regression; final state checks prove both handler entry order and preserved snapshot state.

## `sources/binutils-gdb/sim/testsuite/bfin/c_interr_nmi.S`
- Purpose: focuses on NMI (`RAISE 2`) and nested events issued from the NMI handler.
- Key items: `NHANDLE` mutates `R0/R1`, raises many other interrupts, pushes `(R7:0)` to the stack, and returns with `RTN`; mainline later pops and validates the saved frame.
- Integration/risk/study: this is one of the most stateful files in the set, covering RTN vs RTI behavior, nested-event accumulation, and stack correctness under NMI context.
