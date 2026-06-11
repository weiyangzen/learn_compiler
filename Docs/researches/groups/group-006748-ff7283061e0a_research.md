## `sources/llvm-project/llvm/test/MC/AArch64/armv8.9a-debug-pmu.s`
Large MC regression for AArch64 debug/PMU/sysreg surface: `DBGBVR*`, `DBGBCR*`, `DBGWVR*`, `DBGWCR*`, `MDSELR_EL1`, many `PM*` save/restore registers, `SPM*` registers, `TRCITE*`, `trcit`, and `PMSDSFR_EL1`. It depends on `llvm-mc`, `llvm-objdump`, `FileCheck`, and many `-mattr` combinations (`+ite`, version aliases, feature removal) to verify encoding, alias printing, and negative diagnostics; key risk is table drift between parser/printer/feature gating because unsupported cases deliberately fall back to raw `S<op>` sysreg names or generic `sys`.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.9a-lrcpc3.s`
Regression for FEAT_LRCPC3 load/store forms: `stilp`, `ldiapp`, pre/post-indexed `stlr`/`ldapr`, unprivileged `stlur`/`ldapur`, and SIMD `stl1`/`ldap1`. The file exercises syntactic aliases like omitted `#0`, signed offsets, and `sp` addressing under `+rcpc3`, with absence expected to print `<unknown>`; study note is that this is as much a parser-normalization test as an encoding test.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.9a-pfar.s`
Minimal sysreg encoding test for `PFAR_EL1`, `PFAR_EL2`, `PFAR_EL12`, and `MFAR_EL3`, each in both `mrs` and `msr` form. It integrates as a narrow regression for new fault-address register names and encodings, with low risk beyond accidental sysreg table collisions across EL variants.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.9a-prfm-slc.s`
Covers new `prfm` mnemonic aliases targeting SLC/ISLC prefetch ops: `pldslckeep`, `pldslcstrm`, `plislckeep`, `plislcstrm`, `pstslckeep`, `pstslcstrm`, plus PC-relative and register-indexed forms. The checks focus on alias naming and operand-form coverage rather than feature errors, so the main risk is printer alias regression for immediate-vs-symbol prefetch operands.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.9a-rasv2-error.s`
Negative-only test proving `ERXGSR_EL1` is not writable even with `-mattr=+rasv2`. Its integration role is validating access permissions in the sysreg database, not just presence.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.9a-rasv2.s`
Positive counterpart for FEAT_RASv2, checking `mrs x0, ERXGSR_EL1` under `+rasv2`, `+v8.9a`, and `+v9.4a`, while a plain target must reject it as unreadable. This is a focused gatekeeping test for read-only sysreg exposure.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.9a-specres2-error.s`
Parser diagnostics for `cosp`: one case misses the required register after `rctx`, another uses an invalid operand pair `x0, x1`. The test’s value is in exact human-facing error wording for FEAT_SPECRES2 operand validation.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.9a-specres2.s`
Full FEAT_SPECRES2 regression for `cosp rctx, x0` and its raw `sys #3, c7, c3, #6, x0` alias, including encode/decode and feature gating. Integration-wise it ties mnemonic aliasing to the generic `sys` decoder; risk is mismatch between special mnemonic printing and raw system instruction fallback.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.9a-the-diagnostics.s`
Pure diagnostics coverage for FEAT_THE pair instructions, systematically rejecting `xzr` in illegal source/destination positions across `rcwswpp*`, `rcwclrp*`, `rcwsetp*`, `rcwsswpp*`, `rcwsclrp*`, and `rcwssetp*`. It complements the positive suite by locking down operand constraints that are easy to regress in table-driven matchers.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.9a-the.s`
Broad FEAT_THE regression: sysregs `RCWMASK_EL1`/`RCWSMASK_EL1` and a large matrix of `rcw*`/`rcws*` CAS, CLR, SET, SWP, and paired `...p` forms, with separate `+d128` requirements for pair-width operations. The RUN lines verify feature/version gating, object/disassembly symmetry, raw `<unknown>` fallback, and missing-`d128` errors; main risk is subtle interaction between feature predicates and operand restrictions on paired forms.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8a-fpmul-error.s`
Negative lane-range coverage for FP16 FMLA/FMLS forms: `fmlal`, `fmlsl`, `fmlal2`, `fmlsl2` with invalid lane indices `8` and `-1`. This test is about exact vector-lane diagnostics rather than feature gating.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8a-fpmul.s`
Positive and negative coverage for ARMv8.2-A FP16 fused multiply long instructions, both vector and lane forms, with feature dependencies on `fp16fml` and `neon` and explicit cases for maximum lane `7` plus nontrivial bit-pattern lane `5`. It integrates parser, encoder, and feature-predicate behavior; study note is that the lane cases are intentionally chosen to catch index-bit permutation bugs.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8r-inst.s`
Tiny R-profile smoke test for `dfb` under `-mattr=+v8r`. Its role is simply to ensure the instruction becomes available and encodes correctly on the v8-R target profile.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8r-sysreg.s`
Very large sysreg exposure test for Armv8-R: `VSCTLR_EL2`, `MPUIR_*`, `PRENR_*`, `PRSELR_*`, base `PRBAR/PRLAR`, numbered `PRBAR1..15`/`PRLAR1..15` across EL1/EL2, in both `mrs` and `msr`, and with `x0` and `x30`. It validates that R-profile sysreg tables are stable across `+v8r` and `cortex-r82` with other features toggled off; risk is sheer breadth, since any numbering or EL-specific mapping error will surface here.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8r-unsupported-inst.s`
Cross-profile negative coverage showing `dcps3` and `smc` still work with `+el3`/`+v8a` but must be rejected under `+v8r` as requiring `el3`. This guards the architectural subset boundary for R-profile targets.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8r-unsupported-sysreg.s`
Checks that virtualization-translation sysregs `TTBR0_EL2`, `VTTBR_EL2`, and `VSTTBR_EL2` assemble on `+v8a` but are rejected as unreadable/unwritable on `+v8r`. It is a clean profile-filtering regression for system register availability.

## `sources/llvm-project/llvm/test/MC/AArch64/armv9-mrrs-diagnostics.s`
Diagnostics for `mrrs`, enforcing that destination registers form an even/odd consecutive pair and that malformed operand orderings are rejected. The comments also show hidden dependencies on `+the`, `+el2vmsa`, and `+vh` for some tested sysregs.

## `sources/llvm-project/llvm/test/MC/AArch64/armv9-mrrs.s`
Positive `mrrs` coverage for 128-bit sysreg reads into register pairs, including `TTBR0/1_EL1`, `PAR_EL1`, `RCWSMASK_EL1`, `RCWMASK_EL1`, `TTBR0/1_EL2`, and many pair encodings for `VTTBR_EL2`. Its integration role is validating paired-register operand encoding and printer stability across many even/odd pairs.

## `sources/llvm-project/llvm/test/MC/AArch64/armv9-msrr-diagnostics.s`
Negative parser/validator coverage for `msrr`, matching the `mrrs` even/odd pair rules and also checking comma/operand-count failures. This keeps the write-side pair syntax honest.

## `sources/llvm-project/llvm/test/MC/AArch64/armv9-msrr.s`
Positive `msrr` suite for writing 128-bit sysregs from register pairs, on the same register set used by `mrrs` and with many pair-number permutations for `VTTBR_EL2`. Main study note: the file is symmetric with `armv9-mrrs.s`, so together they pin both directions of the 128-bit sysreg ABI.

## `sources/llvm-project/llvm/test/MC/AArch64/armv9-sysp-diagnostics.s`
Diagnostics for generic `sysp` paired-register syntax and for `tlbip` operand forms such as `RVAE3IS`, `VAE3`, and `IPAS2E1`. It validates low-level parser rules around pair registers, `xzr` pairing, commas, and whether a given TLBI op expects no register, one register, or a register pair.

## `sources/llvm-project/llvm/test/MC/AArch64/armv9.1a-rme.s`
Mixed positive/negative coverage for RME-related sysregs (`GPCCR_EL3`, `GPTBR_EL3`) and TLB/DC ops (`rpaos`, `rpalos`, `paallos`, `paall`, `cigdpapa`, `cipapa`), while also showing `MFAR_EL3` is already accepted without `+rme`. Integration-wise this is a nuanced feature-boundary test: some names are pure RME, some are preexisting aliases that must remain available.

## `sources/llvm-project/llvm/test/MC/AArch64/armv9.2a-mec.s`
Regression for FEAT_MEC sysregs (`MECIDR_EL2`, `MECID_P/A*`, `VMECID_*`, `MECID_RL_A_EL3`) plus `dc cigdpae`/`dc cipae` and their raw `sys` aliases. It checks encode/decode, feature gating, and fallback printing to raw sysreg/system forms; the obvious risk is alias divergence between mnemonic and raw `sys` spellings.

## `sources/llvm-project/llvm/test/MC/AArch64/armv9.3a-mops-register-aliasing.s`
Single-purpose negative test for MOPS `setp`/`setm`/`sete`, rejecting source and size register aliasing. Its job is to preserve a semantic constraint that is not visible from encoding alone.

## `sources/llvm-project/llvm/test/MC/AArch64/armv9.4a-chk.s`
Tests the `chkfeat x16` alias for `hint #40`, with comments explaining why the pretty mnemonic is only printed from v8.9-A onward even though FEAT_CHK is architecturally older. This is primarily a disassembler-printer policy regression rather than a new encoding test.

## `sources/llvm-project/llvm/test/MC/AArch64/armv9.4a-ebep-error.s`
Tiny immediate-range diagnostic test for `msr PM, #2`, locking the accepted immediate domain to `[0, 1]`. It guards operand validation for the PM pseudo-sysreg form.

## `sources/llvm-project/llvm/test/MC/AArch64/armv9.4a-ebep.s`
Positive encoding tests for `mrs/msr PM` with GPR operands and immediate forms `#0`/`#1`. Integration role is verifying both register and immediate assembler spellings map onto the same PM architectural surface.

## `sources/llvm-project/llvm/test/MC/AArch64/armv9.4a-gcs.s`
Broad FEAT_GCS coverage: sysregs `GCSCR_*`, `GCSPR_*`, `GCSCRE0_EL1`; system instructions `gcsss1`, `gcsss2`, `gcspushm`, `gcspopm`; memory ops `gcsstr`, `gcssttr`; stack ops `gcspushx`, `gcspopcx`, `gcspopx`; and barrier alias `gcsb dsync`/`hint #19`. It checks feature gating, alias printing, and raw `sys/sysl/hint` fallback, so the main risk is inconsistent pretty-printing when the feature bit is absent.

## `sources/llvm-project/llvm/test/MC/AArch64/armv9.4a-lse128-diagnostics.s`
Negative validation for FEAT_LSE128 pair ops, rejecting illegal `xzr` usage in `ldclrpl`, `ldsetpl`, and `swppl`. This complements the positive file by pinning non-encodable operand combinations.

## `sources/llvm-project/llvm/test/MC/AArch64/armv9.4a-lse128.s`
Positive FEAT_LSE128 coverage for pairwise `ldclrp*`, `ldsetp*`, and `swpp*` on both general registers and `sp` addressing, with full acquire/release suffix matrix. The test integrates parser, encoder, objdump decode, and no-feature rejection; risk is operand-order confusion because these mnemonics resemble classic LSE forms but use two 64-bit value registers.

## `sources/llvm-project/llvm/test/MC/AArch64/armv9.5a-cpa.s`
Regression for FEAT_CPA arithmetic ops: `addpt`, `subpt`, `maddpt`, and `msubpt`, including optional `lsl #0/#7` and `sp` destinations. It is a straightforward feature-gated encoding test with the main study note that `lsl #0` canonicalizes away in printed assembly.

## `sources/llvm-project/llvm/test/MC/AArch64/armv9.5a-e3dse.s`
Positive sysreg coverage for `VDISR_EL3` and `VSESR_EL3` in both read and write directions. Its purpose is simply to pin the newly named EL3 diagnostic/status registers to their encodings.

## `sources/llvm-project/llvm/test/MC/AArch64/armv9.5a-fgwte3.s`
Minimal sysreg regression for `FGWTE3_EL3` `mrs/msr`. This file’s value is mostly in preventing name/encoding regressions for another new EL3 register.

## `sources/llvm-project/llvm/test/MC/AArch64/armv9.5a-hacdbs.s`
Minimal sysreg regression for `HACDBSBR_EL2` and `HACDBSCONS_EL2`, both readable and writable. It integrates as part of the growing EL2 sysreg name table.

## `sources/llvm-project/llvm/test/MC/AArch64/armv9.5a-hdbss.s`
Minimal sysreg regression for `HDBSSBR_EL2` and `HDBSSPROD_EL2`. Like the preceding file, it exists to lock down naming and encoding rather than parser complexity.

## `sources/llvm-project/llvm/test/MC/AArch64/armv9.5a-pauthlr-diagnostics.s`
Negative parser coverage for `autiasppc`, `retabsppc`, and `retaasppc` PC-relative forms, rejecting bad immediates, negative/non-encodable offsets, and register operands where labels/offsets are required. It focuses on the specialized operand model introduced by PAUTH-LR.

## `sources/llvm-project/llvm/test/MC/AArch64/armv9.5a-pauthlr-reloc.s`
Object-generation negative test proving relocations are not supported for label-based PAC/AUT instructions like `autiasppc undef_label` and `autibsppc undef_label`. This is important ABI/tooling behavior: assembly syntax may parse, but relocation emission is intentionally blocked.

## `sources/llvm-project/llvm/test/MC/AArch64/armv9.5a-pauthlr.s`
Comprehensive FEAT_PAUTH_LR suite covering PAC/AUT instructions, PC-relative label/immediate forms with `fixup_aarch64_pcrel_branch16`, register forms (`autiasppcr`, `retaasppcr`), special `171615` mnemonics, and the `pacm` hint alias. Dependencies are `llvm-mc`, `llvm-objdump`, feature gating, and disassembly address rendering; the biggest risk is keeping assembler fixups, printer aliases, and unsupported-feature fallback aligned.

## `sources/llvm-project/llvm/test/MC/AArch64/armv9.5a-spmu2-error.s`
Negative sysreg-access test confirming `SPMZR_EL0` is write-only by rejecting `mrs x0, SPMZR_EL0`. It is a pure access-permission regression.

## `sources/llvm-project/llvm/test/MC/AArch64/armv9.5a-spmu2.s`
Positive counterpart checking `msr SPMZR_EL0, x0` encoding and disassembly. Integration role is tiny but necessary to pin the write-only SPMU2 register spelling.

## `sources/llvm-project/llvm/test/MC/AArch64/armv9.5a-step2.s`
Minimal `mrs/msr` regression for `MDSTEPOP_EL1`. This is another narrow sysreg-name addition with little parser complexity beyond access direction.

## `sources/llvm-project/llvm/test/MC/AArch64/armv9.5a-tlbiw.s`
Feature-gated TLBI test for `VMALLWS2E1` and its `IS/OS/nXS` variants under `+tlbiw`, with raw `sys` fallback when disabled. The file’s role is verifying that newly named TLBI ops map correctly to system instruction encodings and carry the right feature predicate.

## `sources/llvm-project/llvm/test/MC/AArch64/armv9.6a-cvtf.s`
FEAT_FPRCVT regression for `scvtf`/`ucvtf` conversions between integer sources and floating destinations of differing widths (`h/s/d`). It is mainly about newly legal cross-width forms and their feature gating, with absent-feature disassembly expected to show `<unknown>`.

## `sources/llvm-project/llvm/test/MC/AArch64/armv9.6a-fcvt.s`
Large FEAT_FPRCVT suite for floating-to-integer conversions `fcvtas/au/ms/mu/ns/nu/ps/pu/zs/zu` across `h/s/d` source-destination width combinations. Integration role is broad opcode-table coverage; main risk is opcode-space mix-ups between rounding-mode variants because the forms are highly repetitive.

## `sources/llvm-project/llvm/test/MC/AArch64/armv9.6a-lsui.s`
Very broad FEAT_LSUI regression spanning unprivileged exclusive loads/stores (`ldtxr`, `ldatxr`, `sttxr`, `stltxr`), unprivileged pair loads/stores (`ldtp`, `sttp`, `ldtnp`, `sttnp`), transactional CAS/CASP variants (`cast`, `caspt`, etc.), and `swpt`/`ldt*`/`stt*` atomic families. It depends heavily on canonical address printing and feature gating; study note is that some mnemonics intentionally print as store-only aliases (`sttadd`, `sttclr`, `sttset`) when the return register is `xzr/wzr`.

## `sources/llvm-project/llvm/test/MC/AArch64/armv9.6a-mpam-diagnostics.s`
Negative access test for MPAM bandwidth registers, rejecting `msr MPAMBWIDR_EL1, x0` because the ID register is read-only. It protects sysreg access-direction metadata.

## `sources/llvm-project/llvm/test/MC/AArch64/armv9.6a-mpam.s`
Positive FEAT_MPAM coverage for `MPAMBW*` control/status registers across EL1/EL2/EL3/EL12 and the read-only `MPAMBWIDR_EL1`. It integrates as a sysreg table regression with the paired diagnostics file ensuring access permissions are not overexposed.

## `sources/llvm-project/llvm/test/MC/AArch64/armv9.6a-occmo.s`
Feature-gated cache-maintenance regression for `dc civaoc`, `dc cvaoc`, `dc cigdvaoc`, and `dc cgdvaoc`, with `occmo` plus `mte/memtag` required for the tagged variants. The important dependency detail is compound feature predicates, not just one extension bit.

## `sources/llvm-project/llvm/test/MC/AArch64/armv9.6a-pcdphint.s`
Small hint/prefetch test for `stshh keep/strm` and `prfm ir` memory forms. Its integration role is alias-printer coverage for newly named hint/prefetch operations.

## `sources/llvm-project/llvm/test/MC/AArch64/armv9.6a-ras.s`
Short feature-gating test for `dc cigdvaps` and `dc civaps`, showing they require `+pops` and, for the first one, also `mte/memtag`. The file is useful because it exercises compound diagnostic wording rather than new parsing.

## `sources/llvm-project/llvm/test/MC/AArch64/armv9.6a-rme-gpc3.s`
Regression for `apas` system instructions on several GPRs plus `GPCBW_EL3` read/write sysregs. It is a compact encode/decode test for new RME/GPC3 surface area, with little complexity beyond name exposure.

## `sources/llvm-project/llvm/test/MC/AArch64/armv9.6a-srmask.s`
Large sysreg-name test for mask/alias registers such as `SCTLRMASK_*`, `CPACRMASK_*`, `CPTRMASK_EL2`, `SCTLR2MASK_*`, `CPACRALIAS_EL1`, `SCTLRALIAS_EL1`, `TCRMASK_*`, `TCR2MASK_*`, `TCRALIAS_EL1`, `ACTLRMASK_*`, and `ACTLRALIAS_EL1`, all in `mrs` and `msr` forms. Its role is exhaustive table coverage for a new family of related registers, with the main risk being EL-specific name/encoding mix-ups across many near-identical entries.
