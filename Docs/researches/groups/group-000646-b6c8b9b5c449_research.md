## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_dr_a1a0_m.s`
**Purpose:** Verifies `dsp32mac` direct-register forms that update both `A1` and `A0`, then spill accumulator words into data and pointer registers, specifically with the `(M)` modifier. **Symbols/config:** Resets `A1`, `A0`, `ASTAT`; uses paired forms like `R6.H = (A1 += ...)(M), R6.L = (A0 = ...)`, and snapshots `A*.w` through `P1`-`P5`/`FP`. **Deps/integration:** Blackfin-only simulator test using `testutils.inc` macros `start`, `CHECKREG`, `pass`. **Risks/study notes:** Long dependency chains make failures hard to localize; useful for studying halfword selection, dual-accumulator writeback ordering, and modifier interaction.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_mix.s`
**Purpose:** Exercises mixed `dsp32mac` result-routing forms: single-half destinations, whole-register destinations, register-pair destinations, and mixed accumulator/update modes. **Symbols/config:** Highlights `(T)`, `(M)`, `(ISS2)`, `(TFU)`, `(IH)`, and `(S2RND)` syntax, plus comments about rounding/truncation and packing two results into one destination register. **Deps/integration:** Pure simulator conformance test built around `imm32`, MAC forms, and `CHECKREG`. **Risks/study notes:** Good “tour” file for encoding variety, but golden constants dominate; it checks end states, not intermediate architectural flags.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_pair_a0.s`
**Purpose:** Tests paired MAC instructions where visible result flow is centered on `A0` register-pair writes while `A1` is also updated. **Symbols/config:** Uses `A1 +=/-=/=` with parallel `Rn = (A0 ...)` forms and captures `A0.w`/`A1.w` through pointer registers. **Deps/integration:** Tied to Blackfin accumulator semantics and test harness macros. **Risks/study notes:** Coverage is broad across operand-half combinations, but each block is stateful, so a single bad operation can cascade through later `CHECKREG`s.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_pair_a0_i.s`
**Purpose:** Variant of the `pair_a0` MAC coverage using the `(IS)` form throughout. **Symbols/config:** Same paired `A1`/`A0` update structure as the base file, but every `A0` assignment path is emitted with `(IS)` and later blocks combine `(M)` with `(IS)`. **Deps/integration:** Simulator regression for a specific opcode variant under `# mach: bfin`. **Risks/study notes:** Useful for comparing against `pair_a0.s` and `_m/_is/_s/_u` siblings to isolate modifier effects.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_pair_a0_is.s`
**Purpose:** Covers the `pair_a0` instruction family under the `(ISS2)` modifier. **Symbols/config:** Mirrors the base scenarios but rewrites the `A0` destination side as `(ISS2)`; later cases mix `(M)` and plain `Rn = (A0 ...) (ISS2)` forms. **Deps/integration:** Part of the Blackfin simulator opcode matrix; depends on `testutils.inc`. **Risks/study notes:** Best read side-by-side with `_i` and `_s` to see which expected values change only because of the execution modifier.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_pair_a0_m.s`
**Purpose:** Focuses on the `(M)`/MNOP-flavored `pair_a0` MAC forms. **Symbols/config:** The first and third/fourth blocks explicitly use `(M)` on accumulator-side operations while `A0` results are materialized into full registers. **Deps/integration:** Regression coverage for modifier-sensitive assembler/simulator behavior. **Risks/study notes:** Less mode diversity than `mix` files, but clearer for studying how `(M)` changes otherwise familiar `pair_a0` sequences.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_pair_a0_s.s`
**Purpose:** Tests `pair_a0` MAC behavior with `(S2RND)` result handling. **Symbols/config:** Same A0-centered paired MAC shapes, with every result-producing side marked `(S2RND)` and expected outputs showing saturation/rounding-sensitive constants like `0x80000000`. **Deps/integration:** Blackfin DSP MAC regression under the shared harness. **Risks/study notes:** Strong file for spotting saturation boundaries, but it still validates only final register images.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_pair_a0_u.s`
**Purpose:** Covers `pair_a0` MAC forms using `(FU)`. **Symbols/config:** Replays the familiar operand patterns with unsigned/fractional-looking modifier syntax, including later `(M)` + `(FU)` combinations. **Deps/integration:** One member of the simulator’s systematic variant grid for the same base opcode family. **Risks/study notes:** Compare with `_s` and `_i` siblings to understand which result lanes are most sensitive to modifier changes.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_pair_a1.s`
**Purpose:** Verifies paired MAC instructions whose named destination is `A1`, with `A0` updated in parallel but not the primary result sink. **Symbols/config:** Typical pattern is `Rn = (A1 op ...), A0 op ...`; `P1`-`P4` snapshot successive `A1.w` values. **Deps/integration:** Blackfin simulator test using the common macros and accumulator register model. **Risks/study notes:** Easier than `a1a0` files for tracking `A1` dataflow, since only one accumulator is explicitly written back to GPRs per instruction.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_pair_a1_i.s`
**Purpose:** `(IS)` variant of `pair_a1`, stressing A1-directed MACs under integer-style modifier paths. **Symbols/config:** Uses `A0 = ... (IS)` side effects alongside `Rn = (A1 ...)`, and later includes pure `Rn = (A1 ...) (IS)` forms plus `(M,IS)` cases. **Deps/integration:** Modifier-specific regression within the bfin simulator testsuite. **Risks/study notes:** Good reference for how writeback to `A1` stays stable while the companion `A0` path changes mode.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_pair_a1_is.s`
**Purpose:** Exercises `pair_a1` under `(ISS2)`. **Symbols/config:** Similar structure to `_i`, but every companion `A0` form uses `(ISS2)`; several later blocks also test reading back `A1` directly with no new multiply on that side. **Deps/integration:** Same harness and machine binding as sibling files. **Risks/study notes:** Valuable for comparing constant deltas against `_i` when only the execution modifier changes.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_pair_a1_m.s`
**Purpose:** Covers `(M)`/MNOP versions of A1-directed paired MAC instructions. **Symbols/config:** Alternates pure `Rn = (A1 ...)` forms with `(M)`-qualified ones; some later blocks use `R5 = A1` style readback to test plain accumulator transfer amid modified `A0` paths. **Deps/integration:** Part of the systematic opcode/variant sweep for `dsp32mac`. **Risks/study notes:** Simpler than `mix` files, but useful for understanding minimal `(M)` effects without added rounding variants.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_pair_a1_s.s`
**Purpose:** Tests A1-directed paired MAC instructions with `(S2RND)`. **Symbols/config:** Every block routes A1 results into GPRs while `A0` companion operations use `(S2RND)`; expected values show heavy saturation to `0x7FFFFFFF`/`0x80000000`. **Deps/integration:** Shared Blackfin simulator harness. **Risks/study notes:** Good stress case for edge behavior; several blocks intentionally drive saturation, so this file is useful when debugging accumulator narrowing rules.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_pair_a1_u.s`
**Purpose:** `(FU)` variant of A1-centered paired MAC operations. **Symbols/config:** Uses `Rn = (A1 ...)` with `A0 ... (FU)` companions and later `(M,FU)` forms. **Deps/integration:** Another row in the simulator’s modifier cross-product for `dsp32mac`. **Risks/study notes:** Compare against base `pair_a1` and `_s` to see how the modifier affects both accumulator snapshots and packed register outputs.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_pair_a1a0.s`
**Purpose:** Verifies fully paired dual-accumulator MAC instructions that write both `A1` and `A0` results into GPRs on each issue. **Symbols/config:** Patterns like `R7 = (A1 ...), R6 = (A0 ...)`; snapshots use `P1`-`P5`, `SP`, and `FP` to record `A1.w` and `A0.w`. **Deps/integration:** Important integration test for dual-writeback forms in the Blackfin simulator. **Risks/study notes:** High-value file for decode/writeback correctness, but dense state chains make pinpointing the first wrong result harder.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_pair_a1a0_i.s`
**Purpose:** `(IS)` variant of the dual-accumulator `pair_a1a0` tests. **Symbols/config:** Companion `A0` destinations are marked `(IS)` while `A1` results are captured into normal GPRs; later sections mix `(M)` with `(IS)` and plain `A1` readbacks. **Deps/integration:** Simulator regression for a specific dual-write instruction form. **Risks/study notes:** Best used as a differential test against the base file because the instruction shapes are nearly identical.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_pair_a1a0_is.s`
**Purpose:** Tests the same `pair_a1a0` family with `(ISS2)`. **Symbols/config:** Every dual-output operation couples an `A1` destination with an `(ISS2)` `A0` side; later blocks include `(M)` on `A1` while preserving `(ISS2)` on `A0`. **Deps/integration:** Fits the simulator’s matrix of modifier-specific MAC regressions. **Risks/study notes:** Some expected values hit architectural extrema, so this is useful when validating saturation-like corner behavior in dual-output forms.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_pair_a1a0_m.s`
**Purpose:** Covers `(M)`/MNOP dual-accumulator MAC forms with both `A1` and `A0` written back. **Symbols/config:** Early blocks explicitly swap operand order (`R0.L * R1.L`) to test mixed decode paths; results are observed through GPRs plus `P`/`SP`/`FP`. **Deps/integration:** One of the more integration-heavy MAC tests because it stresses both accumulators and modifier decoding together. **Risks/study notes:** Particularly useful for assembler/disassembler validation since operand ordering varies more than in sibling files.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_pair_a1a0_s.s`
**Purpose:** `(S2RND)` coverage for the dual-accumulator `pair_a1a0` family. **Symbols/config:** Uses identical instruction shapes to the base file but the `A0` side is `(S2RND)`; later blocks preload `A0`/`A1` from GPRs before issuing MACs, broadening state coverage. **Deps/integration:** Shared simulator harness and accumulator model. **Risks/study notes:** Strong saturation/rounding stress file; several blocks intentionally force zero/extreme results after preloading accumulators.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_pair_a1a0_u.s`
**Purpose:** Tests dual-accumulator `pair_a1a0` operations under `(FU)`. **Symbols/config:** Uses the same `Rn = (A1 ...), Rm = (A0 ...) (FU)` structure, with later `(M)` combinations and plain `A1` pass-through reads. **Deps/integration:** Part of the bfin simulator’s mode-variant matrix. **Risks/study notes:** Good for checking that unsigned/fractional modifier handling remains correct even when both accumulators commit results in the same instruction.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_pair_mix.s`
**Purpose:** Mixed-form companion to the MAC pair tests, covering register-pair destinations, accumulator-only writes, accumulator-plus-register-pair forms, and `(S2RND)` interactions. **Symbols/config:** Explicitly uses `ASTAT = R0`, `A0 = 0`, then exercises `Rn = (A1 = ...), A0 = ...` patterns and later accumulator accumulation vs replacement. **Deps/integration:** Serves as a broad semantic sampler rather than a single-variant regression. **Risks/study notes:** Useful orientation file for pair-form syntax; however, it spans many behaviors, so failures give less immediate locality than narrower tests.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_dr.s`
**Purpose:** Baseline `dsp32mult` direct-register test for halfword-by-halfword multiply forms and destination packing. **Symbols/config:** Uses assignments like `R4.H = R0.L * R0.L, R4.L = ...` across low/high operand combinations, including “mix order” cases where source and destination overlap. **Deps/integration:** Blackfin simulator test with no accumulator state, focused on multiply datapaths and halfword routing. **Risks/study notes:** Excellent file for learning the raw register form encoding matrix; overlapping reads/writes are an intentional hazard area.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_dr_i.s`
**Purpose:** `(IS)` variant of direct-register multiply tests. **Symbols/config:** Replays the base matrix with `(IS)` on every halfword multiply, and expected results collapse heavily to `0x7FFF/0x8000` patterns. **Deps/integration:** Modifier-specific regression in the same instruction family. **Risks/study notes:** Because many outputs saturate to extrema, it is good at catching gross mode errors but weaker at distinguishing subtler arithmetic bugs.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_dr_ih.s`
**Purpose:** Tests direct-register multiply forms under `(IH)`. **Symbols/config:** Same source matrix as the base file, but each halfword multiply uses `(IH)` and expected values keep more varied mid-range results than `_i/_is`. **Deps/integration:** One branch of the simulator’s variant sweep for `dsp32mult`. **Risks/study notes:** Best read after the baseline file; it highlights how the `(IH)` result extraction path differs without changing operand selection.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_dr_is.s`
**Purpose:** `(ISS2)` variant of direct-register multiply forms. **Symbols/config:** Mirrors `_i` closely but uses `(ISS2)` syntax; expected outputs again emphasize extreme signed values and mode-sensitive packing. **Deps/integration:** Pure regression for a distinct modifier encoding. **Risks/study notes:** Differential comparison against `_i` is the fastest way to understand what the simulator treats differently between these two modes.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_dr_iu.s`
**Purpose:** Covers `(IU)` direct-register multiply behavior with small and mixed-magnitude inputs. **Symbols/config:** Inputs are chosen to keep more visible unsigned-style numeric structure; every multiply uses `(IU)`, and later “mix order” blocks deliberately cascade results through multiple registers. **Deps/integration:** Mode-specific arithmetic regression. **Risks/study notes:** More sensitive than the saturated files to exact low-level math because many outputs stay non-extremal.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_dr_m.s`
**Purpose:** Tests “mix/MUNOP” direct-register multiply forms where only one half of a register is updated at a time. **Symbols/config:** Sequences like `R4.L = ...`, `R5.L = ...` preserve the untouched halfword, so expected values validate partial-register writes and lane selection. **Deps/integration:** Important for simulator correctness around partial destination updates. **Risks/study notes:** Good file for ABI-relevant register liveness questions because high halves often remain old values.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_dr_m_i.s`
**Purpose:** `(IS)` coverage for the MUNOP/partial-destination direct-register multiplies. **Symbols/config:** Mixes high-half and low-half writes under `(IS)` using both source overlap and preserved halves. **Deps/integration:** Extends the partial-write coverage of `c_dsp32mult_dr_m.s` into a modifier-sensitive path. **Risks/study notes:** Because only one lane changes per instruction, this file is useful for spotting write-mask bugs separately from arithmetic bugs.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_dr_m_iutsh.s`
**Purpose:** Stress test for mixed direct-register multiply modifiers in one file. **Symbols/config:** Deliberately interleaves `(TFU)`, `(IU)`, `(ISS2)`, `(IH)` and plain forms across halfword-only writes, making this the densest modifier-combination file in the set. **Deps/integration:** Acts as a broad decoder/semantics integration test, not just arithmetic validation. **Risks/study notes:** Hardest file to debug locally, but high value when validating assembler encoding tables and simulator dispatch logic.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_dr_m_s.s`
**Purpose:** `(S2RND)` variant of the partial-destination direct-register multiply tests. **Symbols/config:** Only one halfword is updated per instruction, but results now reflect rounding/saturation-sensitive behavior. **Deps/integration:** Complements `_m`, `_m_i`, `_m_t`, and `_m_u` by holding instruction shape constant while changing the execution modifier. **Risks/study notes:** Partial writes plus saturation can hide errors if only one lane is examined; this file’s preserved halves help catch that.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_dr_m_t.s`
**Purpose:** Tests partial-destination direct-register multiplies with `(T)`. **Symbols/config:** Same MUNOP structure as `_m`, but expected values show truncation/rounding-path differences in the updated halfword only. **Deps/integration:** Simulator regression for another result-mode variant. **Risks/study notes:** Useful after baseline `_m` because the unchanged halfword provides a built-in control for write-mask correctness.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_dr_m_u.s`
**Purpose:** `(FU)` coverage for MUNOP direct-register multiplies. **Symbols/config:** Keeps the one-lane write structure while changing arithmetic mode, with several later blocks using mixed source ordering to shake out decoder issues. **Deps/integration:** Part of the same variant matrix as `_m_i/_m_s/_m_t`. **Risks/study notes:** Compare against `_m_t` and base `_m` to separate arithmetic-mode bugs from partial-register update bugs.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_dr_mix.s`
**Purpose:** Mixed-mode sampler for direct-register multiply instructions across default, `(IS)`, `(FU)`, `(IU)`, `(TFU)`, `(IH)`, `(ISS2)`, and `(T)` forms. **Symbols/config:** Organized as themed blocks with comments naming default mode, signed integer mode, unsigned mode, and rounding mode; later blocks intentionally mix modifier types within a short sequence. **Deps/integration:** Broad semantic regression and a good reference file for the instruction family. **Risks/study notes:** High coverage density means high diagnostic ambiguity; treat it as a cross-check, not the first file to debug.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_dr_s.s`
**Purpose:** Direct-register multiply coverage with `(S2RND)`. **Symbols/config:** Reuses the baseline operand grid but expected values show saturating/rounded outcomes; mix-order blocks remain to test overlap behavior under the new mode. **Deps/integration:** Standard Blackfin simulator regression. **Risks/study notes:** Strong at boundary testing because many results move toward architectural limits.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_dr_t.s`
**Purpose:** Direct-register multiply coverage with `(T)`. **Symbols/config:** Same halfword matrix as the base file, with later mix-order cases and unsigned-mode commentary retained for contrast. **Deps/integration:** Another row in the mode sweep for the same instruction family. **Risks/study notes:** Good for checking that truncation/rounding behavior changes values without altering lane routing or dependency ordering.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_dr_tu.s`
**Purpose:** Direct-register multiply tests using `(TFU)`. **Symbols/config:** Runs the standard operand matrix plus mixed-order sequences, all under the TFU-tagged form. **Deps/integration:** Verifies one more encoding/semantics branch in the simulator. **Risks/study notes:** The file keeps more non-saturated outputs than `_i/_is`, making it useful for exact arithmetic regressions.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_dr_u.s`
**Purpose:** Direct-register multiply tests with `(FU)`. **Symbols/config:** Uses the same low/high halfword combinations as the baseline and keeps the later mixed-order stress cases. **Deps/integration:** Mode-specific regression under the common test harness. **Risks/study notes:** Because the structure matches the baseline closely, it is a clean differential target when validating unsigned/fractional handling.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_pair.s`
**Purpose:** Baseline pair-form multiply test where one multiply produces two full-register destinations in parallel. **Symbols/config:** Uses syntax like `R1 = R0.L * R0.L, R0 = R0.L * R0.L` and later chains pair outputs into new pair multiplies. **Deps/integration:** Important simulator coverage for dual-destination non-accumulator DSP multiply forms. **Risks/study notes:** Pair writes magnify writeback-order bugs; overlapping source/destination usage in later blocks makes this a strong dependency test.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_pair_i.s`
**Purpose:** `(IS)` version of the pair multiply tests. **Symbols/config:** Keeps the same pair-issue structure as the baseline but tags the right-hand destination expression with `(IS)`, affecting the entire expected result stream. **Deps/integration:** Modifier-specific regression for pair-form decode and execution. **Risks/study notes:** Comparing this file to `c_dsp32mult_pair.s` is the simplest way to isolate how the modifier changes pair-form results.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_pair_is.s`
**Purpose:** `(ISS2)` variant of pair-form multiply coverage. **Symbols/config:** Same instruction skeleton as the baseline, including the later mixed-order pair chains, but the paired destination side uses `(ISS2)`. **Deps/integration:** Another member of the systematic pair-form mode matrix. **Risks/study notes:** Keeps more baseline-like constants than `_i` in some places, so it is useful for fine-grained semantic comparison.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_pair_m.s`
**Purpose:** Covers MUNOP-style pair multiply forms with fewer full pair-chains and more isolated assignments. **Symbols/config:** Uses single pair results such as `R0 = R0.L * R0.L`, `R2 = R0.L * R1.H`, then later mixed-order pair operations. **Deps/integration:** Bridges the gap between direct-register partial updates and full pair destinations. **Risks/study notes:** Easier to debug than the full `pair.s` file because early blocks do not immediately cascade every result.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_pair_m_i.s`
**Purpose:** `(IS)` coverage for MUNOP-style pair multiplies. **Symbols/config:** Reuses the same sparse pair structure as `_m`, but every pair result uses `(IS)` semantics. **Deps/integration:** Mode-specific regression for pair-form partial/mixed usage. **Risks/study notes:** Useful for spotting whether pair-result packing changes only values or also interaction with source overlap.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_pair_m_is.s`
**Purpose:** `(ISS2)` variant of the MUNOP pair multiply tests. **Symbols/config:** Same reduced structure as `_m` and `_m_i`, with mixed-order pair operations in the final blocks. **Deps/integration:** Another opcode-mode cross-check in the simulator suite. **Risks/study notes:** Good comparison target with `_m_i` because instruction topology is nearly identical.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_pair_m_s.s`
**Purpose:** `(S2RND)` coverage for MUNOP pair-form multiplies. **Symbols/config:** Uses pair destinations only, but expected values frequently saturate, especially in later mixed-order chains. **Deps/integration:** Completes the pair-form modifier sweep for saturating/rounding behavior. **Risks/study notes:** Strong boundary-value stress test, though saturation can mask exact intermediate arithmetic errors.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_pair_m_u.s`
**Purpose:** `(FU)` coverage for MUNOP pair-form multiplies. **Symbols/config:** Same sparse pair topology as `_m`, with later mixed-order cases producing visibly unsigned/fractional-looking result patterns. **Deps/integration:** Standard Blackfin simulator regression. **Risks/study notes:** Helpful when checking that pair-form writeback remains correct under alternate arithmetic mode, since the structural coverage is otherwise stable.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_pair_s.s`
**Purpose:** Pair-form multiply coverage with `(S2RND)`. **Symbols/config:** Mirrors the baseline `pair.s` structure, but many outputs saturate to extreme values during the chained pair operations. **Deps/integration:** Blackfin simulator regression for saturating pair results. **Risks/study notes:** High-value file for corner behavior, especially because pair-write chaining amplifies small arithmetic differences.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_pair_u.s`
**Purpose:** Pair-form multiply coverage with `(FU)`. **Symbols/config:** Keeps the baseline pair instruction shapes and mixed-order chain blocks, but the mode changes most expected constants. **Deps/integration:** Another row in the pair-form arithmetic mode matrix. **Risks/study notes:** Differentially useful against `pair.s` and `pair_s.s` for separating mode semantics from pair-routing semantics.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_a0alr.s`
**Purpose:** Tests accumulator `A0` shift family operations `ASHIFT`, `LSHIFT`, and `ROT` using shift counts in register low halves. **Symbols/config:** Loads `A0.L`/`A0.H` from GPRs, then performs `A0 = ASHIFT/LSHIFT/ROT A0 BY Rx.L`, materializing results via `A0.w`; covers counts `0, 1, 15, 31, -1, -16, -31, -32`. **Deps/integration:** Blackfin-specific accumulator shift regression using `ASTAT` reset and `CHECKREG`. **Risks/study notes:** Good study file for shift-count normalization and accumulator word packing; comments are stale in places, so rely on code and expected values, not the inline remarks.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_af.s`
**Purpose:** Tests scalar register `ASHIFT` by register-low-half counts across positive and negative shifts. **Symbols/config:** Uses `Rn = ASHIFT Rm BY Rx.L`, covers small shifts, large shifts, and negative counts, and intentionally reuses result registers as later inputs. **Deps/integration:** Pure shift semantic regression, independent of accumulators. **Risks/study notes:** The negative-count blocks are the most informative for sign-extension behavior and count-range handling.

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_af_s.s`
**Purpose:** Saturating variant of the scalar `ASHIFT` tests using `(S)`. **Symbols/config:** Replays the same register/count matrix as `c_dsp32shift_af.s`, but qualifying many operations with `(S)` and expecting saturation to `0x7FFFFFFF` on left shifts. **Deps/integration:** Blackfin shift-mode regression under the shared harness. **Risks/study notes:** Best compared line-for-line with the non-`(S)` file; the structure is intentionally identical so only the shift mode should explain value changes.
