## `sources/llvm-project/llvm/test/MC/Mips/mips2/invalid-mips5.s`
Negative `llvm-mc`/`FileCheck` test for `-triple=mips-unknown-linux -mcpu=mips2`; it verifies that MIPS5, MIPS64, paired-single, indexed FP memory, conditional move, and nonzero `fcc` forms are rejected when only MIPS2 is enabled. Important visible knobs are `.set noat`, stderr checking via `not llvm-mc`, and two diagnostic classes: generic missing CPU feature vs. “non-zero fcc register doesn't exist”; the long opcode list is integration coverage for parser+feature gating, but it is brittle to diagnostic wording and line movement.

## `sources/llvm-project/llvm/test/MC/Mips/mips2/valid.s`
Positive assembler/printer test for MIPS2 using `-show-encoding -show-inst`; it mixes direct encodings, alias lowering (`add`/`sub`/`move`/`not`/`sgt`), fixups (`j 1f`, `j a`), and `%hi/%lo(g_8)` relocation operands on loads/stores. Key symbols are label `a:`, local label `1:`, object symbol `g_8`, and many `CHECK`ed `MCInst` names; study it as the baseline “what MIPS2 accepts and canonicalizes,” noting that printer normalization means checked text is often not identical to the source spelling.

## `sources/llvm-project/llvm/test/MC/Mips/mips3/invalid-mips32.s`
This is a compatibility-negative test: under `-mcpu=mips3`, newer MIPS32 operand forms must still fail even if the mnemonic exists. It specifically pins pre-MIPS32 restrictions on `sync`’s `stype` and CP0/CP2 selector operands, so its integration role is operand-semantic gating rather than mnemonic recognition; risk is narrow but important because these failures depend on ISA version, not parsing.

## `sources/llvm-project/llvm/test/MC/Mips/mips3/invalid-mips32r2.s`
Negative test for MIPS32r2-only instructions while assembling for `mips3`; `di`, `ei`, `ext`, and `ins` must all produce the generic feature-disabled diagnostic. The file is intentionally minimal, so it isolates ISA-level feature gating from operand-shape issues; useful study note: LLVM keeps old ISA acceptance separate from target triple width and separate from parser aliasing.

## `sources/llvm-project/llvm/test/MC/Mips/mips3/invalid-mips4.s`
This checks that MIPS4-era FP control and indexed-memory instructions stay unavailable on `-mcpu=mips3` even with a `mips64` triple. Important visible categories are nonzero `fcc` use and indexed FP loads/stores plus FP/int conditional moves, making it a targeted regression net for “64-bit target does not imply MIPS4 FP feature set”; the main risk is dependence on exact diagnostic text across many repeated opcode families.

## `sources/llvm-project/llvm/test/MC/Mips/mips3/invalid-mips5-wrong-error.s`
This is a known-bug tracker: the listed paired-single/MIPS5 instructions are correctly rejected on `mips3`, but the current diagnostic is `unknown instruction` rather than a feature-gating error. Its integration role is documentation-backed regression coverage for current behavior, not the ideal behavior; study note: if parser support improves, this file will need rewriting even if correctness stays the same.

## `sources/llvm-project/llvm/test/MC/Mips/mips3/invalid-mips5.s`
Negative test for MIPS5/paired-single features on `-mcpu=mips3` with a `mips64` triple; unlike the MIPS2 version, it omits MIPS3-valid 64-bit integer instructions and focuses on paired-single arithmetic/conversions, indexed FP memory, conditional moves, and nonzero `fcc`. It depends on `.set noat`, `not llvm-mc`, and `FileCheck` line-local diagnostics, and it helps separate “MIPS3 core is fine” from “MIPS5 FP extensions are still off.”

## `sources/llvm-project/llvm/test/MC/Mips/mips3/valid.s`
Broad positive suite for MIPS3 on `mips64-unknown-linux`; it adds 64-bit integer/FP instructions (`dadd*`, `dsll*`, `ld/ldl/ldr/lwu`, `scd`, `cvt.*.l`) and checks many `D64`-suffixed `MCInst` names while still exercising aliases, fixups, and `%hi/%lo(g_8)` relocations. Important symbols are `a:`, local `1:`, and `g_8`; integration-wise this is the main “assembler, encoder, printer, fixup, and relocation” coverage for the MIPS3 mode, with brittleness from exact canonical text and raw encoding bytes.

## `sources/llvm-project/llvm/test/MC/Mips/mips32/abiflags.s`
Object-format test for `.MIPS.abiflags` emission under baseline MIPS32; `llvm-mc` and `llvm-readobj` are both in the visible pipeline, and the file checks both emitted assembly (`.module fp=32`) and the raw section payload bytes. Key configuration is the single directive `.module fp=32`; risk is high brittleness because section index, exact 24-byte layout, and byte dump are all asserted literally.

## `sources/llvm-project/llvm/test/MC/Mips/mips32/invalid-mips32r2-xfail.s`
XFAIL sentinel for a known bug: `rdhwr $sp,$11` is supposed to be invalid on `-mcpu=mips32` but currently assembles, so the test is deliberately structured to XPASS when rejection starts happening. Its only visible dependency is `not llvm-mc | not FileCheck` plus `# CHECK-NOT: error`; study note: this is status-tracking infrastructure, not coverage of correct current behavior.

## `sources/llvm-project/llvm/test/MC/Mips/mips32/invalid-mips32r2.s`
Negative feature-gating coverage for instructions beyond plain MIPS32: long FP conversions, `di/ei`, indexed FP memory, fused FP ops, `mfhc1/mthc1`, `pause`, rotate/sign-extend/byte-swap helpers, and `ext/ins`. The file uses the generic “instruction requires a CPU feature not currently enabled” check almost everywhere, so it primarily validates feature tables and parser routing rather than distinct diagnostics; risk is that one wording change breaks many lines.

## `sources/llvm-project/llvm/test/MC/Mips/mips32/invalid-mips64.s`
This isolates 64-bit-only integer instructions (`dclo`, `dclz`, `dneg`, `dnegu`) and proves they remain unavailable when the CPU is `mips32`, even under a `mips64` triple. Integration role: it prevents target-width configuration from silently enabling ISA-width semantics.

## `sources/llvm-project/llvm/test/MC/Mips/mips32/nal.s`
Endianness-sensitive object/disassembly test for `nal`; it validates emitted bytes and that the delay slot is filled with `nop` in both little- and big-endian flows using `llvm-objdump`. The only symbol is `nal_test:`, and the main study note is that this is testing final machine code behavior, not just assembler text output.

## `sources/llvm-project/llvm/test/MC/Mips/mips32/valid-xfail.s`
Known-missing positive coverage: paired-single compare instructions and `rorv` should eventually assemble for this mode but currently do not, so the file is marked `XFAIL: *` and expects no `encoding`. It serves as a backlog ledger for unimplemented valid instructions; risk is low granularity because any single newly-supported mnemonic changes the whole file’s status.

## `sources/llvm-project/llvm/test/MC/Mips/mips32/valid.s`
Main positive MIPS32 corpus: it checks base ISA plus MIPS32 additions such as `fcc1..7` branch/compare encodings, `cache`, `clo/clz`, `deret/eret`, `madd/msub`, `movf/movn/movt/movz`, `pref`, `sdbbp`, selector-bearing `mfc0/mtc0`, and `%hi/%lo(g_8)` relocation forms. Key visible symbols/config are `a:`, `1:`, `g_8`, `.set noat`, `-show-encoding -show-inst`, and many explicit `MCInst` IDs; integration-wise this is the canonical “accepted syntax, aliases, encodings, fixups, and printer output” reference, but many checks rely on exact canonicalization rather than source spelling.

## `sources/llvm-project/llvm/test/MC/Mips/mips32r2/abiflags.s`
ABI-flags object test for `-mcpu=mips32r2`; compared with plain MIPS32 it also expects `.set fp=64` in assembly output and a different section payload (`00002002...`). Important configuration is the combination of `.module fp=32` and `.set fp=64`, which makes this a compact integration point between assembler state directives and ELF metadata emission.

## `sources/llvm-project/llvm/test/MC/Mips/mips32r2/invalid-dsp.s`
Large negative suite for DSP extension opcodes while only plain `mips32r2` is enabled; it spans packed arithmetic, accumulator forms (`$ac0`..`$ac3`), special extract/insert, and DSP-specific loads/ALU operations. The uniform expected diagnostic makes it a pure feature-toggle regression test; the risk is maintenance noise because the list is exhaustive and heavily duplicated by operand family.

## `sources/llvm-project/llvm/test/MC/Mips/mips32r2/invalid-dspr2.s`
Companion negative suite for DSP R2 instructions, extending the prior file with more packed-halfword/byte operations, additional accumulator ops, and newer compare/shuffle/multiply forms. It depends only on base `mips32r2` plus `FileCheck`ed feature-disabled errors, so its integration role is to ensure DSPR2 requires an explicit feature bit and does not leak in via the CPU default.

## `sources/llvm-project/llvm/test/MC/Mips/mips32r2/invalid-mips64r2.s`
Minimal rejection test for `dsbh` and `dshd` when assembling as `mips32r2` on a `mips64` triple. It exists to pin one common misconfiguration boundary: 64-bit target format is not enough to enable MIPS64r2 instructions.

## `sources/llvm-project/llvm/test/MC/Mips/mips32r2/invalid-msa.s`
Negative feature-gating test for MSA vector instructions and `$w` registers under `mips32r2` without MSA enabled. It covers integer vector logic, FP vector conversions/classification, fills, population-count-style ops, and move-like vector instructions; study it as the visible boundary between base MIPS32r2 and later SIMD support.

## `sources/llvm-project/llvm/test/MC/Mips/mips32r2/invalid.s`
Assembler-semantic rejection test for otherwise-valid ISA mnemonics with bad immediates or forbidden operand combinations: signed/unsigned immediate ranges, `ext/ins` bounds, `jalr.hb` source/destination equality, memory offset widths, `sdbbp/syscall` payload size, and rotate/shift ranges. The visible `FIXME` comments are important study notes because they document constraints not yet fully enforced, so this file is both coverage and gap inventory.

## `sources/llvm-project/llvm/test/MC/Mips/mips32r2/valid-fp64.s`
Focused positive test for `-mcpu=mips32r2 -mattr=+fp64`; it checks that double-precision operations print `D64` `MCInst` variants and that `mfhc1/mthc1` are accepted in FP64 mode. Integration role is narrow but critical: it separates CPU choice from explicit FP register-width feature selection.

## `sources/llvm-project/llvm/test/MC/Mips/mips32r2/valid-xfail.s`
Known-missing positive tracker for a wide set of intended-valid r2 instructions: paired-single, MSA-control-like mnemonics, EVA loads/stores, extra TLB ops, privileged moves, and other extensions. Its purpose is roadmap visibility rather than current correctness; risk is coarse-grained XPASS behavior.

## `sources/llvm-project/llvm/test/MC/Mips/mips32r2/valid.s`
Major positive corpus for MIPS32r2: beyond MIPS32 coverage it checks `di/ei`, `jr.hb/jalr.hb`, indexed FP memory (`ldxc1/luxc1/lwxc1/...`), fused FP arithmetic, `mfhc1/mthc1`, `pause`, `rdhwr`, reciprocal/rsqrt, `rotr/rotrv`, `seb/seh`, `wsbh`, and `synci`. Important visible quirks are `rdhwr` printing bracketed by `.set push/.set mips32r2/.set pop`, many explicit `MCInst` names, and the shared `%hi/%lo(g_8)` relocation block; this file is the main integration reference for r2 feature enablement and printer behavior.

## `sources/llvm-project/llvm/test/MC/Mips/mips32r3/abiflags.s`
Same ABI-flags pattern as earlier files, but for `-mcpu=mips32r3`; the raw section payload changes to `00002003...`, and assembly output must still include `.module fp=32` plus `.set fp=64`. This is a compact ELF metadata regression test tied directly to CPU selection.

## `sources/llvm-project/llvm/test/MC/Mips/mips32r3/invalid-mips64r2.s`
Two-line negative test ensuring `dsbh` and `dshd` stay disabled for `mips32r3`. Its value is mostly guardrail coverage around ISA-version inheritance.

## `sources/llvm-project/llvm/test/MC/Mips/mips32r3/invalid.s`
Small operand-validation suite for r3 covering only the r2-inherited `cache/pref` immediate width rules and `jalr.hb` source/destination inequality. Compared with the much larger r2 invalid file, this one acts as a focused smoke test that r3 retains those assembler restrictions.

## `sources/llvm-project/llvm/test/MC/Mips/mips32r3/valid-fp64.s`
Positive FP64-mode test for `mips32r3`, structurally matching the r2 version and checking `D64` printer/encoder selection plus `mfhc1/mthc1`. Integration role: verify that r3 CPU selection does not regress explicit `+fp64` behavior.

## `sources/llvm-project/llvm/test/MC/Mips/mips32r3/valid-xfail.s`
XPASS tracker for currently failing but intended-valid instructions in the r3 mode; the list mirrors the r2 backlog across paired-single, EVA, privileged/TLB, and other extensions. Use it as a status board, not as a correctness oracle for present behavior.

## `sources/llvm-project/llvm/test/MC/Mips/mips32r3/valid.s`
Large positive suite for `mips32r3`, effectively proving that r3 preserves the r2-visible instruction surface, encodings, aliases, `SYNC`/`SYNCI` `MCInst` printing, and `rdhwr` printer state behavior. Important symbols/config remain `a:`, `1:`, `g_8`, `.set noat`, and the shared relocation/fixup checks; this is a regression-copy style file, so the main study point is inherited behavior stability across CPU bumps.

## `sources/llvm-project/llvm/test/MC/Mips/mips32r5/abiflags.s`
ABI-flags emission test for `-mcpu=mips32r5`, with expected assembly directives `.module fp=32` and `.set fp=64` and a raw `.MIPS.abiflags` payload beginning `00002005...`. It integrates assembler CPU selection with ELF metadata encoding and is brittle by design on exact section bytes.

## `sources/llvm-project/llvm/test/MC/Mips/mips32r5/invalid-mips32.s`
Single-feature negative test proving `eretnc` is not accepted when the CPU is only `mips32`. The file’s narrow scope makes it a clean ISA-version boundary check for an r5-only instruction.

## `sources/llvm-project/llvm/test/MC/Mips/mips32r5/invalid-mips32r2.s`
Same `eretnc` feature-gating check, but against `-mcpu=mips32r2`. Integration role is to ensure r5 privilege/control additions do not back-propagate into r2.

## `sources/llvm-project/llvm/test/MC/Mips/mips32r5/invalid-mips32r3.s`
Third variant of the `eretnc` boundary test, now against `mips32r3`. Together with the previous two files it documents the precise release step where `eretnc` becomes legal.

## `sources/llvm-project/llvm/test/MC/Mips/mips32r5/invalid-mips64r2.s`
Minimal negative test that `dsbh` and `dshd` are still unavailable under `mips32r5` despite the `mips64` object format. This guards against accidental widening of CPU features via triple choice.

## `sources/llvm-project/llvm/test/MC/Mips/mips32r5/invalid.s`
Extensive operand-validation suite for r5: it checks COP0/COP2 selector immediates (`3-bit`), invalid GPR/FPR/COP register numbers, general-load `32-bit signed offset` diagnostics, and FPU/COP memory forms that still require `16-bit signed offset` plus valid register classes. This file is less about ISA gating and more about parser/operand verifier correctness; study note: the diagnostic texts themselves reveal which address forms LLVM expects in this mode.

## `sources/llvm-project/llvm/test/MC/Mips/mips32r5/valid-fp64.s`
Focused positive FP64 test for `mips32r5`, again confirming `D64`-variant instruction printing/encoding and `mfhc1/mthc1` support under `-mattr=+fp64`. It provides continuity across r2/r3/r5 for FP-width-controlled behavior.

## `sources/llvm-project/llvm/test/MC/Mips/mips32r5/valid-xfail.s`
XPASS tracker for currently unimplemented-but-intended-valid instructions in r5, matching the same broad backlog families as r2/r3. Its integration role is release-tracking rather than functional testing, and its coarse “any encoding flips status” design is the main maintenance risk.
