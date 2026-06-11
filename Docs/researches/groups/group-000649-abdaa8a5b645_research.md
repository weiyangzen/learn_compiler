## `sources/binutils-gdb/sim/testsuite/bfin/c_interr_pending.S`
Purpose: Blackfin operating-environment interrupt regression for pending hardware-timer delivery across `CLI`/`STI`; it builds an EVT table, arms timer MMRs (`TCNTL/TPERIOD/TCOUNT/TSCALE`), then proves the timer IRQ stays pending until interrupts are re-enabled. Key symbols are `THANDLE` (`R7 += R6`), `I7HANDLE` (`P1 += 1`), `I15HANDLE` (jumps via `RETI` into `START`), plus `WR_MMR/RD_MMR`, `CHECKREG`, `dbg_pass` from `std.inc`, `selfcheck.inc`, `testutils.inc`, and `symtable.inc`; integration role is simulator validation of interrupt masking, nested-interrupt setup, and pipeline/control-flow interaction, with risks around NOP-count timing, Bug-217/icache workarounds, and the branch/interrupt window around the short jumps.

## `sources/binutils-gdb/sim/testsuite/bfin/c_interr_pending_2.S`
Purpose: tests software interrupts raised while interrupts are disabled, then serviced after `STI`; `RAISE 8` and `RAISE 9` should increment `R4`/`R5` only after reenabling. Important symbols are the full EVT bootstrap, supervisor/user-mode scaffolding (`STARTUSER` exists but execution jumps to `STARTSUP`), `I8HANDLE`, and `I9HANDLE`; dependencies are `gen_int.inc`, `std.inc`, `selfcheck.inc`, and `testutils.inc`, and the main risk is ordering sensitivity between `CLI`/`STI`, `SSYNC`, multiply instructions, and deferred interrupt delivery.

## `sources/binutils-gdb/sim/testsuite/bfin/c_interr_timer.S`
Purpose: broad hardware-timer interrupt test covering zero `TCOUNT` immediate fire, re-enable behavior, auto-reload, and timer status-bit observations (`TCNTL` expected as `0x0B`/`0x0F`). Key pieces are the timer MMR constants, `THANDLE` (`R7` interrupt count), `I15HANDLE` boot redirection, and large NOP/branch regions used to let the timer expire; it integrates as a Blackfin sim regression for timer interrupt semantics, with risks concentrated in timing-dependent NOP windows and exact control-bit interpretation.

## `sources/binutils-gdb/sim/testsuite/bfin/c_interr_timer_reload.S`
Purpose: focused auto-reload timer interrupt regression: first validates one-shot timer expiry, then enables `TAUTORLD` and checks the period persists and `TCNTL` transitions to the reload-active state. Dependencies and integration are the same EVT/MMR helper stack as other interrupt tests; main study point is the distinction between `0x07` auto-reload enable and later `0x03` non-reload enable, and the risk is heavy reliance on simulator timing rather than explicit cycle accounting.

## `sources/binutils-gdb/sim/testsuite/bfin/c_interr_timer_tcount.S`
Purpose: isolates `TCOUNT` effects by using small counts with two different `TSCALE` values and checking that a timer interrupt occurs once per configuration. Important symbols are the timer MMR writes plus `THANDLE`’s `R7` counter; integration role is narrower timer-countdown coverage, and the main risk is that assertions are minimal, so a partially broken timer model could still satisfy the small observable surface.

## `sources/binutils-gdb/sim/testsuite/bfin/c_interr_timer_tscale.S`
Purpose: isolates timer prescaling by comparing a fast configuration with a large `TSCALE` and then an auto-reload run where `R7` must exceed one interrupt indirectly via `R1 < R7`. Dependencies are the same EVT/MMR macros and handlers; integration role is timer prescaler validation under both one-shot and reload modes, with risks around loose count assertions and timing hidden inside long NOP stretches.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldimmhalf_dreg.s`
Purpose: ISA test for `ldimmhalf` into D registers using `(X)` sign extension. It depends only on `testutils.inc`, uses `INIT_R_REGS -1` plus `CHECKREG`, and integrates as a basic assembler/simulator semantic check for positive, negative, and boundary 16-bit immediates; the main study note is that upper 16 bits are sign-extended into the full 32-bit D register.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldimmhalf_drhi.s`
Purpose: validates writes to `Rn.H`, first with low halves left at `0xFFFF` from initialization and then with explicitly zeroed registers. Important symbols are the `.H` half-register writes and `CHECKREG`; integration role is high-half write semantics for D regs, and the key risk/study point is that correctness depends on preserved low-half state.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldimmhalf_drlo.s`
Purpose: validates writes to `Rn.L`, including the preserved-high-half case from `INIT_R_REGS -1` and the zeroed-register case. It integrates as the low-half counterpart to the high-half test; main study note is that `.L` assignment does not sign-extend and only replaces the low 16 bits.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldimmhalf_h_dr.s`
Purpose: broader `Rn.H` coverage across several bit-pattern ranges, ending with high-bit values like `0x8000` and `0xE000`. Dependencies are minimal (`testutils.inc`); integration role is redundant-but-useful coverage for high-half encoding and simulator writeback, and the main risk is low behavioral diversity beyond raw bit placement.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldimmhalf_h_ibml.s`
Purpose: tests high-half writes on I/L/B/M register classes, then copies them into D regs for checking. Important symbols are `I0-I3`, `L0-L3`, `B0-B3`, `M0-M3`; integration role is validating special-register halfword writes, and the study point is that moves from these register files should expose the composed 32-bit value unchanged.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldimmhalf_h_pr.s`
Purpose: validates `.H` writes on pointer registers `P1-P5`, `FP`, and `SP` after initializing them to `0xFFFFFFFF`. It integrates as pointer-register halfword coverage; main risk is narrow scope because `P0` is omitted and no addressing operation consumes the written pointers.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldimmhalf_l_dr.s`
Purpose: low-half immediate-load regression for D regs using `.L` writes with positive patterns. Dependencies are `testutils.inc` and initialized registers; integration role is basic low-half placement coverage, with the main study note that upper 16 bits remain whatever initialization left there.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldimmhalf_l_ibml.s`
Purpose: low-half writes for I/L/B/M registers, read back through D regs. It integrates as the special-register counterpart to `c_ldimmhalf_l_dr.s`; risk is limited variety because all checks are direct bit placement, not consumption by address-generation instructions.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldimmhalf_l_pr.s`
Purpose: low-half writes on pointer registers with high halves preserved as `0xFFFF`. Important symbols are `P1-P5`, `FP`, `SP`; role is pointer-register low-half coverage, and the main risk is lack of follow-on pointer arithmetic or load/store use.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldimmhalf_lz_dr.s`
Purpose: zero-extending immediate-load regression for D regs via `(Z)`. It integrates as the unsigned form complement to `(X)` tests; study note is that all upper 16 bits must be cleared, so failures distinguish decode/sign-extension bugs cleanly.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldimmhalf_lz_ibml.s`
Purpose: zero-extended immediate loads into I/L/B/M registers, then D-reg readback. Dependencies are only `testutils.inc`; integration role is unsigned-immediate coverage for non-D register files, with low risk but also low behavioral depth.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldimmhalf_lz_pr.s`
Purpose: zero-extended immediate loads into pointer regs. It integrates as the pointer-register `(Z)` form test; study note is that full-register assignment is being checked here, not partial-half preservation.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldimmhalf_lzhi_dr.s`
Purpose: composes a `(Z)` low-half load followed by `.H` writes on D regs, verifying final 32-bit assembly from two independent operations. Integration role is state-transition coverage across immediate forms; risk is limited data diversity, but it is strong for catching partial-write corruption.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldimmhalf_lzhi_ibml.s`
Purpose: same low-then-high composition test for I/L/B/M registers. Important symbols are the paired full-register `(Z)` loads and later `.H` assignments; integration role is special-register composition coverage, and the main study point is that both halves remain observable through moves into D regs.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldimmhalf_lzhi_pr.s`
Purpose: low-zero-extended plus high-half composition on pointer regs. It integrates as pointer-register composition coverage; risk is again that no subsequent addressing uses the composed pointers, so only raw storage semantics are exercised.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldimmhalf_pibml.s`
Purpose: full 16-bit `(X)` immediate loads across pointer, index, base, modify, and length registers, including positive, negative, and near-maximum values. Integration role is cross-register-class sign-extension coverage; study note is that readback always occurs by moving special registers into D regs, so the test targets load semantics rather than downstream address-generation behavior.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldst_ld_d_p.s`
Purpose: fixed-address 32-bit word loads from memory into D regs using `[P]` with no auto-update. Dependencies are `testutils.inc`, `loadsym`, and local `.data` tables; integration role is core load-path/endian sanity for the simulator, and the risk is that it only covers aligned word reads.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldst_ld_d_p_b.s`
Purpose: fixed-address byte loads `B [P] (Z)` with zero extension. It uses `BFIN_HOST` guards to hardcode one expected path when host execution cannot model the same addressing, and integrates as byte-lane selection coverage; main risk is that the guarded fallback can hide real memory-loader issues on host builds.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldst_ld_d_p_h.s`
Purpose: fixed-address halfword loads `W [P] (Z)` with zero extension. Dependencies are the same patterned `.data` tables and optional `BFIN_HOST` fallback; role is 16-bit lane/endian validation, with the same host-guard masking risk.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldst_ld_d_p_mm.s`
Purpose: post-decrement word loads `[P--]` across `P1-P5`, `FP`, and `SP`, with `I0/I2` preserving original `P3/SP`. Integration role is address-update regression for word loads, and the main study note is that exact expected values are tied to both initial offsets and little-endian table layout, so failures can be either data or pointer-step bugs.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldst_ld_d_p_mm_b.s`
Purpose: post-decrement byte loads `B [P--] (Z)`. It integrates as increment-size validation for byte mode plus low-byte extraction; main risk is that debugging requires mapping each expected scalar back through the decrement sequence and table word layout.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldst_ld_d_p_mm_h.s`
Purpose: post-decrement halfword loads `W [P--] (Z)`. Role is decrement-by-2 validation with zero extension; compared with the word/byte variants it has a smaller matrix, so it is easier to localize but covers fewer alias cases.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldst_ld_d_p_mm_xb.s`
Purpose: post-decrement signed-byte loads `B [P--] (X)`, checking sign extension from bytes like `0x94`, `0xCD`, and `0x83`. Integration role is the `xb` decode/execution path for decrementing loads; main risk is readability, because the expected negatives depend on hidden byte positions inside the `.dd` words.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldst_ld_d_p_mm_xh.s`
Purpose: post-decrement signed-halfword loads `W [P--] (X)`. Role is `xh` sign-extension coverage with decrementing pointers; study note is that values such as `0x8A8B` and `0x8485` intentionally prove negative extension into 32 bits.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldst_ld_d_p_pp.s`
Purpose: post-increment word loads `[P++]`. Dependencies are identical table-driven load helpers; integration role is forward pointer-update coverage, and the main risk is limited stress beyond simple aligned sequential access.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldst_ld_d_p_pp_b.s`
Purpose: post-increment byte loads `B [P++] (Z)`. It integrates as increment-by-1 and zero-extension coverage; study note is that the expected values walk the low bytes first because of little-endian storage.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldst_ld_d_p_pp_h.s`
Purpose: post-increment halfword loads `W [P++] (Z)`, with optional skipping of a `P3` path under `BFIN_HOST`. Role is forward halfword stepping and zero extension; risk is partial coverage under host-guarded builds.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldst_ld_d_p_pp_xb.s`
Purpose: post-increment signed-byte loads `B [P++] (X)`. Integration role is byte sign-extension coverage in forward-walking mode; main study point is that positive and negative bytes are mixed across the same data tables to catch extension bugs.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldst_ld_d_p_pp_xh.s`
Purpose: post-increment signed-halfword loads `W [P++] (X)`. It integrates as the forward counterpart to `mm_xh`; main risk is narrow lane coverage, though the chosen `0x8xxx` halfwords are sufficient to expose sign bugs.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldst_ld_d_p_ppmm_hbx.s`
Purpose: omnibus regression covering `W/B`, `(Z)/(X)`, and both `[P++]`/`[P--]` variants in one file. Its integration role is high-value matrix coverage for the simulator/decoder, but the risk is poor failure locality because pointer state, mode, and table position all change continuously.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldst_ld_d_p_xb.s`
Purpose: fixed-address signed-byte loads `B [P] (X)` without auto-update. Dependencies are static data tables and `CHECKREG`; integration role is the simplest `xb` load-path semantic check, and the main study note is that only the sign extension changes versus the `(Z)` sibling.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldst_ld_d_p_xh.s`
Purpose: fixed-address signed-halfword loads `W [P] (X)`, with one `BFIN_HOST` fallback. Role is base `xh` semantics and sign-extension validation; risk matches other host-guarded tests.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldst_ld_p_p.s`
Purpose: loads 32-bit memory words into pointer registers using `[P]`. Important symbols are the raw pointer destinations (`P1/P2/P4/P5/FP`) and the unusual use of pointer regs as plain 32-bit data sinks; integration role is pointer-load semantics, with little coverage of update modes or alignment faults.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldst_ld_p_p_mm.s`
Purpose: pointer-register loads with post-decrement from multiple regions, including `SP` and `P3` preservation through I regs. Integration role is decrementing pointer-load coverage, and the main risk is compounded statefulness because both source pointers and destination pointers are special registers.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldst_ld_p_p_pp.s`
Purpose: pointer-register loads with post-increment plus manual `+= 4` skips to sample non-adjacent slots. Role is forward update coverage for pointer loads; study note is that the test is checking both auto-update and independent pointer arithmetic sequencing.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldst_st_p_d.s`
Purpose: fixed-address 32-bit stores from D regs into memory, then rereads as words. Dependencies are `imm32`, `loadsym`, and the local data buffers; integration role is the baseline D→memory store-path regression, with low risk except that only aligned fullword stores are exercised.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldst_st_p_d_b.s`
Purpose: fixed-address byte stores `B [P] = Rn`, verified by reading back full words so only the low byte should change. Role is byte-lane masking and endianness coverage; study note is that upper 24 bits intentionally remain from the preloaded `.dd` contents.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldst_st_p_d_h.s`
Purpose: fixed-address halfword stores `W [P] = Rn`, verified by full-word rereads. Integration role is 16-bit masking/endian coverage for stores; risk is slightly denser sequencing because one region is overwritten twice before readback.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldst_st_p_d_mm.s`
Purpose: word stores with both post-increment and post-decrement across many pointer registers, followed by full readback passes. It integrates as the primary store/update regression for the sim; main risk is complex pointer choreography, so a failure could be data-placement, update-step, or reset logic.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldst_st_p_d_mm_b.s`
Purpose: post-decrement byte stores, then word rereads to inspect packed byte sequences created by successive writes. Role is decrement-by-1 store semantics and byte-lane composition; study note is that many observed words contain mixtures of old and new bytes by design.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldst_st_p_d_mm_h.s`
Purpose: post-decrement halfword stores, then readback as words. Integration role is decrement-by-2 and halfword-lane placement coverage; risk is high debug complexity because later expected words combine newly written halves with untouched neighboring halves.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldst_st_p_d_pp.s`
Purpose: post-increment word stores with several full sweeps over the same pointer sets, then readback. Role is forward store/update regression across many pointer classes; main risk is cascading failures if pointer resets are wrong, since later checks assume earlier phases left memory and pointers in exact states.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldst_st_p_d_pp_b.s`
Purpose: post-increment byte stores, followed by word reads that show the accumulated byte stream in little-endian order. Integration role is forward byte-store lane/update coverage; study note is that only a small front slice of each destination area is reread, so the test is strong on sequencing but not exhaustive on all modified bytes.
