## `sources/llvm-project/llvm/test/MC/AArch64/armv8.4a-flag.s`
Positive and negative MC test for Armv8.4-A flag-manipulation instructions. It covers `cfinv`, `setf8`, `setf16`, and `rmif`, verifies exact encodings under `-mattr=+v8.4a` or `+flagm`, and checks that disabling `flagm` emits `instruction requires: flagm`. Integration-wise this guards AArch64 feature gating and alias/register handling (`wzr`, `xzr`); the main risk is brittleness to exact diagnostic wording and output order.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.4a-flagm.s`
Minimal smoke test for the standalone `flagm` feature bit using `cfinv`. It proves `llvm-mc` accepts the instruction and emits the expected opcode when only `-mattr=+flagm` is enabled. Study note: this is narrower than `armv8.4a-flag.s` and exists to isolate subtarget-feature enablement.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.4a-ldst-error.s`
Negative test for RCpc-immediate load/store forms introduced with Armv8.4-A. It stresses invalid destination/base registers and offset bounds for `STLUR*`, `LDAPUR*`, `LDAPURSB/H/SH/SW`, asserting both operand-kind errors and the signed range `[-256, 255]`. Integration role is parser/diagnostic validation; risk is that many checks hardcode exact wording and caret placement.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.4a-ldst.s`
Positive encoding and feature-gating coverage for immediate-offset `STLUR*`/`LDAPUR*` families. It verifies accepted offset endpoints, SP forms, zero-offset canonicalization like `[sp]`, and gating by either `+v8.4a` or explicit `+rcpc-immo`, with negative checks when that feature is absent. This is a core assembler regression for RCpc-immediate memory ops; note the file also checks pretty-print normalization rather than just raw bytes.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.4a-mpam.s`
System-register encoding test for MPAM extension registers accessed via `msr`/`mrs`. It enumerates multiple EL-specific registers such as `MPAM0_EL1`, `MPAMVPM*_EL2`, and `MPAMIDR_EL1`, validating their encodings under `+v8.4a`. The test integrates with the sysreg name table; risk is incomplete negative coverage despite the `not llvm-mc` RUN line.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.4a-ras.s`
Covers new RAS system registers, split between read/write registers (`ERXPFGCTL_EL1`, `ERXMISC2_EL1`, etc.) and a read-only register (`ERXPFGF_EL1`). It verifies both legal encodings and the specific failure when trying to `msr` a read-only register. Study note: this file is mainly about sysreg access permissions, not feature toggling.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.4a-tlb.s`
Large feature test for FEAT_TLBRMI/Armv8.4-A TLBI additions, covering outer-shareable and range-maintenance forms. It checks exact encodings, rejects invalid operands like `sp`, and confirms missing-feature diagnostics using both `-v8.4a` and `-tlb-rmi`. Integration role is broad TLBI mnemonic/sys operand coverage; risk is high maintenance cost because every mnemonic and diagnostic string is enumerated.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.4a-trace-error.s`
Negative parser test for `tsb`. It shows that `tsb` requires an operand and only accepts the named barrier operand `csync`, rejecting bare, symbolic, and numeric forms. This protects instruction-specific operand parsing rather than encoding.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.4a-trace.s`
Positive and negative coverage for Armv8.4 trace/debug additions: `TRFCR_EL1/EL2/EL12` system registers and `tsb csync`. The file proves acceptance under either `+v8.4a` or `+tracev8.4`, then checks that disabling the feature produces unreadable/unwritable sysreg errors and `instruction requires: tracev8.4` for `tsb`. Study note: sysreg failures here are feature-table misses, not permission bugs.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.4a-virt.s`
Assembler encoding test for virtualization-enhancement system registers such as `VSTCR_EL2`, `VSTTBR_EL2`, `SDER32_EL2`, and hypervisor timer registers. It accepts them only with `+v8.4a` and expects generic “expected writable system register or pstate” errors when the feature is disabled. Integration-wise this extends the AArch64 sysreg database for EL2 virtualization state.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.4a-vncr.s`
Small regression for nested virtualization support around `VNCR_EL2`. It validates both `mrs` and `msr` encodings with `+v8.4a`, then checks readable/writable sysreg failures without the feature. This is a focused sysreg-availability gate.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.5a-altnzcv.s`
Feature test for alternate NZCV flag instructions `xaflag` and `axflag`. It accepts them under either `+v8.5a` or explicit `+altnzcv` and requires `altnzcv` otherwise. Study note: despite the `NOALTFP` prefix name, this file is strictly about condition-flag state selection.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.5a-bti-error.s`
Negative operand test for `bti`. It rejects invalid operand spellings like `cj`, bare `a`, and register operands, ensuring only the supported landing-pad classes are parsed. This complements the positive alias/hint-space test.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.5a-bti.s`
Positive test for Branch Target Identification mnemonics and their hint-space aliasing. With `+bti` or `+v8.5a`, `bti`, `bti c`, `bti j`, and `bti jc` disassemble/print as BTI; with `-bti` the same opcodes print as `hint #32/#34/#36/#38`. Integration role is both assembler and pretty-printer alias control.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.5a-frint-error.s`
Negative vector-shape test for `frint32z/frint64z/frint32x/frint64x`. It deliberately uses illegal lane arrangements (`4h`, `8b`, `8h`, `16b`) and expects `invalid operand for instruction`. This protects operand-class validation for FEAT_FPToint rounding ops.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.5a-frint.s`
Comprehensive positive/gating test for FEAT_FRINT3264 scalar and vector forms. It verifies encodings for `frint32z/64z/32x/64x` across `s`, `d`, `v*.2s`, `v*.2d`, `v*.4s`, and requires feature bit `frint3264` when `v8.5a` is not available. Study note: the file cleanly separates legal scalar/vector spaces from the illegal arrangements covered by the companion error test.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.5a-mte-error.s`
Very broad negative test for Memory Tagging Extension syntax and operand rules. It covers malformed forms of `irg`, `addg/subg`, `gmi`, tagged stores/loads (`stg/stzg/st2g/stz2g/stgp/ldg/ldgm/stgm/stzgm`), MTE sysregs, and `subp/subps/cmpp`, asserting register-class limits, immediate ranges/alignment, SP/XZR restrictions, and operand counts. Integration role is parser/diagnostic hardening; risk is high because the test is large and tightly coupled to exact messages.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.5a-mte.s`
Primary positive MTE coverage file. It validates encodings and feature gating for pointer-tag generation/manipulation (`irg`, `addg`, `subg`, `gmi`, `subp/subps/cmpp`), tag-aware memory ops, MTE DC operations, and MTE sysregs/pstate (`TCO`, `GCR_EL1`, `TFSR_*`, `GMID_EL1`). This is central integration coverage for assembler, printer, and sysreg tables; study note that some instructions additionally require `mte` even when `+v8.5a` is present.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.5a-persistent-memory.s`
Single-instruction regression for persistent-memory cache maintenance `dc cvadp, x7`. It accepts the mnemonic with `+ccdp` or `+v8.5a` and rejects it otherwise. The file’s value is feature-gating, not operand-shape complexity.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.5a-predres-error.s`
Negative test for prediction restriction instructions `cfp`, `dvp`, and `cpp`. It checks both semantic operand requirements (`rctx` must be paired with a register) and rejection of extra operands. This ensures the assembler treats these as specialized system operations rather than generic two-register instructions.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.5a-predres.s`
Positive counterpart for FEAT_PREDRES. It validates `cfp rctx, x0`, `dvp rctx, x1`, and `cpp rctx, x2`, and confirms explicit feature requirements via `predres`. Integration role is narrow but important because these mnemonics do not resemble normal ALU syntax.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.5a-rand-error.s`
Negative parser test for random-number sysregs. It rejects `mrs rndr`/`mrs rndrrs` without a destination and also rejects reversed operand order like `mrs rndr, x0`. This guards sysreg syntax, not feature gating.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.5a-rand.s`
Positive/gating test for `RNDR` and `RNDRRS`. It requires explicit `+rand` and shows that generic `+v8.5a` is insufficient, producing “expected readable system register” when absent. Study note: this distinguishes optional v8.5 extensions from mandatory baseline ones.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.5a-sb.s`
Tiny regression for speculation barrier `sb`. It validates the encoding under `+sb` or `+v8.5a` and checks the missing-feature diagnostic. This file is a minimal feature-gate smoke test.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.5a-specrestrict.s`
System-register coverage for FEAT_SPECRES-like context state: `ID_PFR2_EL1` and `SCXTNUM_EL{0,1,2,3,12}`. It checks readable/writable access and exact encodings under `+specrestrict` or `+v8.5a`, and verifies sysreg lookup failures otherwise. Integration role is sysreg namespace expansion plus feature gating.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.5a-ssbs-error.s`
Negative immediate-range test for `msr SSBS, #imm`. It proves `#16` is out of range and that without SSBS support the assembler reports an unrecognized writable sysreg/pstate target instead. This isolates pstate-immediate validation.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.5a-ssbs.s`
Positive test for Speculative Store Bypass Safe controls. It covers `mrs x2, SSBS`, `msr SSBS, x3`, and `msr SSBS, #1`, checks multiple CPUs that should imply the feature, and verifies failures with `-ssbs`. Study note: this exercises both sysreg and pstate-immediate encodings for the same logical control.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.5a-xaflag-error.s`
Negative syntax guard for `xaflag`/`axflag`. It ensures these mnemonics do not accept MSR-like operands such as `S0_0_C4_C0_1, xzr`. This keeps flag-manipulation instructions distinct from generic system-register syntax.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.6a-amvs.s`
Large sysreg table test for AMUv1 virtual offset registers and `AMCG1IDR_EL0`. It validates dozens of `AMEVCNTVOFFxx_EL2` and `AMEVCNTVOFF1xx_EL2` `msr`/`mrs` encodings under `+amvs` or `+v8.6a`, then checks readable/writable sysreg failures without the feature. Integration-wise this is mainly exhaustive register-name-to-encoding coverage.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.6a-bf16.s`
Positive and gating coverage for BF16 SIMD/scalar instructions: `bfdot`, indexed `bfdot`, `bfmmla`, `bfcvtn/bfcvtn2`, scalar `bfcvt`, and `bfmlalb/bfmlalt` with vector and indexed forms. It verifies both raw encodings and exact missing-feature diagnostics. Study note: this file mixes printer normalization and lane-index legality assumptions, so it is broad FEAT_BF16 coverage rather than a single-instruction test.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.6a-ecv.s`
System-register test for ECV counter scaling/offset registers: writable `CNTSCALE_EL2`, `CNTISCALE_EL2`, `CNTPOFF_EL2`, `CNTVFRQ_EL2` and readable `CNTPCTSS_EL0`, `CNTVCTSS_EL0`. It intentionally uses `not llvm-mc` because some writes should fail even with ECV enabled, and it cross-checks both successful encodings and missing-feature sysreg errors. Risk: dual success/failure behavior in one file makes it more subtle than typical MC tests.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.6a-fgt.s`
Feature-gated sysreg/disassembly test for Fine-Grained Traps registers such as `HFGRTR_EL2`, `HFGWTR_EL2`, `HDFGRTR2_EL2`, and peers. It verifies `msr`/`mrs` encodings, missing-feature sysreg errors, and fallback disassembly to raw `S<op0>_<op1>_...` names when `llvm-objdump` lacks `+fgt`. Integration role is strong: assembler, disassembler, and re-encoding stability are all covered.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.6a-simd-matmul-error.s`
Negative test for integer matrix-multiply and mixed signedness dot-product validation. It rejects illegal vector widths for `smmla/usdot/sudot`, nonexistent mnemonic `summla`, out-of-range lane indices, and mismatched arrangement specifiers. This hardens operand-shape checking for FEAT_I8MM.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.6a-simd-matmul.s`
Positive/gating coverage for FEAT_I8MM instructions `smmla`, `ummla`, `usmmla`, `usdot`, and `sudot`, including indexed-lane forms. It verifies exact encodings under `+i8mm` or `+v8.6a`, and requires `i8mm` when explicitly removed. Study note: together with the error file, this defines the valid operand space quite clearly.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.7a-hcx.s`
Small sysreg availability test for `HCRX_EL2`. It checks both `mrs` and `msr` encodings with `+hcx` or `+v8.7a`, and verifies readable/writable sysreg failures otherwise. Integration role is simple feature-table validation.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.7a-ls64.s`
Coverage for FEAT_LS64 instructions `ld64b`, `st64b`, `st64bv`, `st64bv0`, plus `ACCDATA_EL1` sysreg access. It validates normal and SP-based encodings, enforces the destination-register constraint for `ld64b` (even-numbered `x0`-`x22`), and checks missing-feature diagnostics. Study note: this file combines memory-op operand rules with a sysreg sidecar tied to the same feature.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.7a-wfxt.s`
Minimal feature test for wait-for-event/interrupt with timeout instructions `wfet` and `wfit`. It only checks encoding under `+wfxt` or `+v8.7a` and missing-feature errors otherwise. This is a pure gating regression.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.7a-xs.s`
Extensive encoding and gating test for the XS extension. It covers new `dsb` barrier names (`oshnxs`, `synxs`, etc.), many `tlbi ...nxs` and range/outer-shareable variants, rejects invalid barrier encodings/names, and verifies `requires: xs` diagnostics when unsupported. Integration role is sizable because it touches barrier parsing, TLBI mnemonic tables, and feature gating together.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.8a-hbc.s`
Branch-consistency feature test for `bc.<cond> label`. It checks all condition-code spellings, relocation kind `fixup_aarch64_pcrel_branch19`, and that the instruction requires `hbc` when the feature is absent. Study note: this is mostly about branch mnemonic acceptance and fixup selection, not raw immediate resolution.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.8a-mops-diagnostics.s`
Negative semantic test for FEAT_MOPS and MTE-aware `setg*` forms. It enforces distinct register operands for `cpy*`/`set*`, bans `sp` in all operand positions, and constrains where `xzr` may appear. Integration-wise this is the diagnostic complement to the huge positive `mops` file; risk is semantic-message brittleness because custom diagnostics are asserted verbatim.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.8a-mops.s`
Massive positive/disassembly/re-encoding test for FEAT_MOPS copy/set instruction families, including all suffix variants and MTE-tagged `setg*` forms. It checks assembly under `+mops,+mte`, disassembly back from object code, fallback `<unknown>` output when features are disabled in `llvm-objdump`, and explicit feature requirements for both `mops` and `mte`. Study note: this file is effectively the opcode inventory for MOPS, so it is high-value but expensive to update.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.8a-nmi-error.s`
Negative test for FEAT_NMI controls. It validates the immediate range of `msr ALLINT, #imm`, confirms `ICC_NMIAR1_EL1` is read-only by rejecting `msr`, and ensures all related sysregs are unavailable without `+nmi`. This combines pstate-immediate validation with sysreg permission checks.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.8a-nmi.s`
Positive smoke test for FEAT_NMI. It covers `mrs/msr ALLINT`, immediate form `msr ALLINT, #1`, and readable `ICC_NMIAR1_EL1`, verifying exact encodings under `+nmi` or `+v8.8a`. The integration role is straightforward feature-table and encoding validation.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.9a-ats1a.s`
Disassembly/assembly round-trip test for new `at` translation instructions `s1e1a`, `s1e2a`, and `s1e3a`. It validates raw encodings, object disassembly text, and re-encoding through the disassembler pipeline. Study note: unlike many other files, this one does not feature-gate and focuses on mnemonic recognition in the existing system-instruction space.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.9a-clrbhb.s`
Alias-policy test for `clrbhb`, which lives in hint space and becomes mandatory only in later architecture levels. It verifies that assembly is always allowed, but pretty-printing is `hint #22` unless `+clrbhb` or a mandatory architecture level enables the named alias; it also checks disassembler fallback when the feature is hidden. Integration role is printer/disassembler policy rather than parser legality.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.9a-cssc.s`
Positive and missing-feature coverage for FEAT_CSSC scalar instructions and immediate aliases: `abs`, `cnt`, `ctz`, `smax/smin/umax/umin` in register and immediate forms. It validates both 32-bit and 64-bit encodings, including edge immediates like `#255` and `#-1`, under `+v8.9a`/`+v9.4a`. Study note: this file is valuable because several mnemonics overlap conceptually with existing operations but encode differently.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.9a-debug-pmu-error.s`
Focused negative sysreg test for a PMUv3p9 addition. It asserts that `PMZR_EL0` is write-only by rejecting `mrs x3, PMZR_EL0` even when `+ite` and newer architecture levels are enabled. This is a permissions regression more than a feature-gating test.
