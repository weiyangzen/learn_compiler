## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve1-extended-sve2.s`
Negative AArch64 GAS test ensuring SVE2-only forms that reuse SVE mnemonics (`ext`, `ldnt1*`, `mla/mls/mul`, `splice`, `sqadd/sub`, `tbl`, `umulh`, `uqadd/sub`, etc.) are rejected when only `+sve` is enabled. It depends on the shared opcode parser used by `sve2.s`; the main risk is mnemonic alias leakage where feature gating is checked too late or on the wrong operand form.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2-faminmax-illegal.s`
Negative operand-validation coverage for `famax`/`famin`: mismatched element sizes, wrong destination/source relationships, illegal `.b` type, arity errors, typos, missing qualifiers, out-of-range registers/predicates, and `movprfx` pairing violations. Its integration role is diagnostic-path coverage for the SVE2 floating min/max parser, especially destination-tied operands and `movprfx` constraints.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2-faminmax-warning.s`
Empty placeholder test file, likely reserved for warning-only cases for `famax`/`famin`. Study note: the absence of content means any warning coverage must currently live elsewhere or is intentionally unimplemented.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2-faminmax.s`
Positive encoding test for `famax`/`famin` across `.h/.s/.d`, multiple predicates, boundary registers, valid `movprfx` fusion patterns, and reserved-encoding probes via `.inst 0x650e9d25` and `.inst 0x650f9d25`. It integrates with the AArch64 opcode encoder/decoder; the reserved `.inst` cases are there to ensure disassembly/validation does not silently accept `sz==00`.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2-fp8-fail.s`
Negative test for SVE FP8 conversion instructions using macros `cvt_pat1` and `cvt_pat2` to systematically generate invalid destination widths, source widths, register-range alignment, and illegal predicate use. This depends on macro expansion plus FP8 feature-aware operand validation; the main study point is how much of the rule set is width-driven versus structural.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2-fp8.s`
Positive SVE FP8 conversion coverage for `bf1cvt/bf2cvt/...`, `f1cvt/f2cvt/...`, `bfcvtn`, `fcvtn`, `fcvtnb`, and `fcvtnt`, with macros capturing representative valid register arrangements. It exercises both direct register forms and ranged-source narrowing forms, so it sits at the encoder/parser boundary for the new FP8 feature set.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2-lut-illegal.s`
Negative tests for `luti2`/`luti4`, using macros to cover operand mismatches, empty tuples, wrong tuple sizes, disallowed types, bad arity, typos, missing qualifiers, misplaced indices, missing indices, and range errors. The interesting integration detail is that these opcodes combine tuple parsing with indexed-vector syntax, so parser ambiguity is a primary risk.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2-lut.s`
Positive encoding coverage for `luti2` and `luti4` over valid `.b/.h` forms, boundary registers, legal indices, and both single- and double-register tuple forms for `luti4`. It complements the illegal file and checks that tuple range syntax such as `{ z9.h, z10.h }` is normalized correctly.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2-sme2-1-invalid.s`
Negative SME2/SVE2.1 test for `psel`, targeting operand-class mismatches, wrong predicate bank (`p` vs `pn`), illegal element selectors, and out-of-range lane indices. This is focused on the parser’s ability to distinguish predicate-as-container from predicate-as-selector operands.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2-sme2-1.s`
Positive `psel` coverage across `.b/.h/.s/.d`, mixed-case mnemonics, boundary predicate numbers, legal `w12..w15` selectors, and maximum per-type lane indices. It validates encoding of the new `pn` predicate namespace and the type-dependent lane bounds.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2-sme2-2-invalid.s`
Negative tests for SME2 predicate-pair `whilege`, checking required consecutive predicate ranges, forbidding `pn`, rejecting missing type suffixes, disallowing `w` registers and `sp`, and catching malformed tuple syntax. The risk area is tuple parsing plus feature-specific register-class restrictions.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2-sme2-2.s`
Large positive matrix for predicate-pair `while*` instructions (`whilege/gt/hi/hs/le/lo/ls/lt`) over `.b/.h/.s/.d`, varied register choices, mixed case, and consecutive predicate pairs. It serves as broad encoder coverage for the new pair-producing compare forms and their per-type tuple syntax.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2-sme2-3-invalid.s`
Negative coverage for `bfmlslb`, testing bad operand classes, illegal source register numbers for indexed form, index range errors, wrong destination width, and invalid `movprfx` interactions. The dependency is on the same tied-destination and fusion rules used by other destructive SVE/SME operations.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2-sme2-3.s`
Positive `bfmlslb`/`bfmlslt` test covering indexed and full-vector forms, boundary lanes, boundary registers, and valid `movprfx` pairings. Study note: this file shows both indexed-lane and unindexed whole-vector syntax sharing the mnemonic family.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2-sme2-4-invalid.s`
Negative coverage for `fdot`, mirroring the `bfmlslb` invalid patterns: operand-class errors, illegal lane source register, index bounds, wrong destination width, and disallowed `movprfx` combinations. It exists to keep dot-product validation consistent with related lane-based SME2 forms.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2-sme2-4.s`
Positive tests for `fdot`, `sdot`, and `udot` in SME2/SVE2.1 half-precision source forms, including indexed-lane and whole-vector variants plus valid `movprfx` fusion. Integration-wise this broadens existing dot-product support into new operand shapes rather than new mnemonic parsing alone.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2-sme2-5-invalid.s`
Negative tests for `sqcvtn`/`sqcvtun`, focusing on malformed source register pairs, wrong destination/source widths, and illegal `movprfx` use. The core parser risk is enforcing exact two-register consecutive source ranges and correct narrowing width relationships.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2-sme2-5.s`
Positive narrowing-convert coverage for `sqcvtn`, `sqcvtun`, and `uqcvtn` from `{ zN.s - zN+1.s }` pairs into `.h` destinations. It checks consecutive-range parsing and the signed/unsigned opcode split.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2-sme2-6-invalid.s`
Negative tests for `sqrshrn`, covering bad pair ranges, illegal immediate values (`#0`, too large, register instead of immediate), wrong widths, and `movprfx` incompatibility. The main study point is type-dependent shift range enforcement during parsing.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2-sme2-6.s`
Positive rounding-shift-narrow coverage for `sqrshrn`, `sqrshrun`, and `uqrshrn`, with boundary shifts and legal register-pair sources. It complements the invalid file by proving exact min/max immediate acceptance.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2-sme2-7-invalid.s`
Negative tests for `fclamp`, rejecting missing operands, illegal `.b` type, tuple syntax misuse, and mixed-width operands. This is a pure operand-shape validator for a simple three-vector mnemonic.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2-sme2-7.s`
Positive `fclamp` coverage over `.h/.s/.d` with boundary registers and generic mixed-register examples. It verifies the encoder’s straightforward three-register floating clamp form.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2.s`
Primary positive SVE2 encoding corpus for AArch64 GAS, spanning a very large mnemonic surface with carefully chosen zero and nonzero registers to verify bit placement. Important details include `movprfx` pairings, immediate boundary commentary, indexed-lane forms, and many feature families; this file is the central integration baseline for SVE2 opcode encoding/regression.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2p1-1-invalid.s`
Negative SVE2.1 reduction test for `addqv/andqv/smaxqv/...` and floating variants under invalid `movprfx` contexts, using `.irp` macros to expand many cases. The core rule being protected is that these reductions should not be accepted after destructive prefix forms.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2p1-1.s`
Positive SVE2.1 reduction and quad-lane utility coverage for `addqv`, `andqv`, `smaxqv`, `umaxqv`, `sminqv`, `uminqv`, `eorqv`, FP reductions, `dupq`, and `extq`. It validates vector-to-scalar reduction syntax using `vN.T` destinations plus new quad-manipulation instructions.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2p1-2-invalid.s`
Negative tests for `dupq`, mostly index-range and type-mismatch cases, plus illegal `.q` qualifiers. This is narrow parser coverage for lane extraction bounds.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2p1-2.s`
Positive `dupq` coverage for `.b/.h/.s/.d` across boundary registers and legal max lane indices. It complements the invalid file by showing exact per-type index limits.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2p1-3-bad.s`
Negative operand-matching test for `*qv` reductions, checking mismatched destination arrangement, out-of-range predicates, and incompatible source element types. Integration role: semantic validation beyond mere mnemonic recognition.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2p1-3-invalid.s`
Negative `extq` file covering wrong source element types, illegal immediates, and invalid `movprfx` pairings. The interesting rule is that `movprfx` must prepare the same destination and compatible source shape.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2p1-3.s`
Positive `extq` coverage with boundary immediates and legal `movprfx` use. It is a focused encoding file for a single new quad-extract mnemonic.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2p1-4-invalid.s`
Extensive negative coverage for `ld1q/ld2q/ld3q/ld4q` and `st1q/st2q/st3q/st4q`, targeting predicate class, register classes, tuple contiguity, offset range, addressing modes, scale correctness, and malformed tuple syntax. This sits deep in the memory-operand parser and is high risk because tuple, predicate, base/index, and scaling rules interact heavily.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2p1-4.s`
Positive counterpart for quad-structure loads/stores with immediate `MUL VL` offsets, base-only forms, indexed forms with `LSL #4`, stack-pointer bases, and tuple-range spelling variants like `{Z29.Q - Z31.Q}`. It validates both syntactic normalization and correct legal offset windows.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2p1-5-invalid.s`
Negative tests for `orqv`, checking bad destination arrangement, invalid predicate numbers and qualifiers, and wrong source typing. This is focused semantic validation for the newly added reduction mnemonic.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2p1-5.s`
Positive `orqv` encoding coverage across `.16b/.8h/.4s/.2d`, varied predicates, and boundary registers. It extends the SVE2.1 reduction family with a bitwise OR reduction case.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2p1-6-invalid.s`
Negative tests for `tblq`, `tbxq`, `uzpq1/2`, and `zipq1/2`, exercising wrong brace usage, wrong types, malformed tuple syntax, and bad operand classes. The parser risk is distinguishing single-register operands from brace-wrapped tables only where required.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2p1-6.s`
Positive coverage for `tblq`, `tbxq`, `uzpq1/2`, and `zipq1/2` across valid element sizes and boundary registers. It checks the encoder for new quad-structured permute and unzip/zip forms.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2p1-7-invalid.s`
Negative tests for `pmov` in both directions (predicate↔vector), covering wrong register classes, missing qualifiers, illegal indices, out-of-range predicates, and use of scalar GPR syntax. This file is important because `pmov` has asymmetric legal forms depending on element size and direction.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2p1-7.s`
Positive `pmov` coverage for predicate-to-vector and vector-to-predicate moves over `.b/.h/.s/.d`, including indexed and whole-register forms. Study note: the legal indexing range changes with the element width and the file encodes those limits explicitly.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2p1-8.s`
Positive `ld1q`/`st1q` gather/scatter-by-vector-address coverage using `[Z.D, X]` addressing with optional offsets and boundary registers. It isolates the single-register quad load/store forms from the more complex tuple-based file.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2p1-9-invalid.s`
Negative tests for `ld1d/ld1w/st1d/st1w` with `.q` destinations/sources, covering bad predicates, illegal bases/indexes, wrong scales, unsupported immediate forms, and incorrect `/z` use on stores. Comments note known FIXME behavior, so this file also tracks current parser bugs and diagnostic quality.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2p1-9.s`
Positive coverage for `ld1d/ld1w/st1d/st1w` with `.q` vector operands, legal `mul vl` offset ranges, register-indexed forms, stack-pointer bases, and mixed-case spacing. It validates both accepted syntax variants and address-scaling rules.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2p1-nosve2.s`
Negative feature-gating smoke test: `addqv` should not assemble without SVE2.1 support. Its role is small but important for architecture-extension checks independent of operand correctness.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2p2.s`
Positive corpus for SVE2.2-style predicated unary/convert operations (`abs`, `bfcvt`, `cls`, `clz`, `compact`, `expand`, `fcvt*`, `firstp/lastp`, rounding ops, `revd`, sign/zero extends, etc.). The file stresses widespread `/z` and `/m` predicate semantics plus feature interactions noted in comments, so it is mainly integration coverage for many newly generalized opcodes.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2p3.s`
Positive SVE2.3 coverage for pairwise arithmetic (`addqp`, `addsubp`, `subp`), narrowing converts (`fcvtzsn`, `fcvtzun`), `luti6`, widened accumulate ops (`sabal`, `uabal`), nonpredicated scalar-convert forms, `sdot/udot` extensions, and narrowing shifts. Important configuration is the late `.arch armv8-a+sve2p3` switch for byte-form `luti6`, showing feature-gated syntax within one file.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/symbol-variant_pcs-1.s`
Test for `.variant_pcs` on symbol `foobar`, with branch references and a data relocation via `.xword foobar`. It integrates with ELF symbol-attribute emission and relocation handling, ensuring the variant PCS flag survives use in code and data.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/symbol-variant_pcs-2.s`
Minimal definition test for a function symbol marked `.variant_pcs foo` and returning with `ret`. It isolates attribute emission on a straightforward symbol definition.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/symbol-variant_pcs-3.s`
More detailed `.variant_pcs` test covering globals, direct calls, aliases, and `.set` rebinding, with the key comment that `STO_AARCH64_VARIANT_PCS` must not be affected by `.set`. The risk area is symbol-flag propagation through aliases versus actual symbol definitions.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/symbol.s`
Parser test for symbol names in expressions, including `$`-prefixed struct members and symbols colliding with register names (`x2`, `s2`). It depends on GAS expression parsing rather than AArch64 encoding, and it guards against register-tokenization overshadowing ordinary symbols.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sys-rt-alias.s`
Tests system-instruction aliases where `Rt!=31` is architecturally undefined or changes validity, using raw `sys` forms for TLBI/PLBI/MLBI/IC cases. Integration role: confirm GAS accepts the syntax while preserving explicit `Rt` encoding choices and alias mapping.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sys-rt-reg.s`
Macro-generated coverage for named `ic` and `tlbi` aliases that take optional or required `SYS_Rt` registers, across many legal `xN/xzr` operands. This sits at the alias-expansion layer above raw `sys`, testing that higher-level mnemonics map correctly.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sysp-tlbip-optional.s`
Tests `tlbip` operand optionality versus raw `sysp` permissiveness under `.arch armv9.4-a+d128`; comments note that F_HASXT-marked `tlbip` forms require at least one GPR while direct `sysp` does not. This is a good study file for alias-level operand policy differing from raw instruction syntax.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sysp.s`
Positive syntax/encoding file for `sysp` under `+d128`, with explicit register pairs, boundary op fields, `xzr` pair use, and a zero-operand raw form. It validates the new privileged-system-pair instruction syntax independently of higher-level aliases.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sysreg/armv8_8-a-sysregs-invalid.s`
Negative Armv8.8-A sysreg test: illegal immediate ranges for `msr allint, #imm` and illegal write to `icc_nmiar1_el1`. It depends on sysreg property tables that encode immediate width and read/write permissions.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sysreg/armv8_8-a-sysregs.s`
Positive Armv8.8-A sysreg coverage for `allint` read/write including immediate forms, plus raw `.inst` reference and read of `icc_nmiar1_el1`. It exercises both named-sysreg parsing and the special immediate-writing form.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sysreg/armv8_9-a-sysregs.s`
Large Armv8.9-A sysreg corpus using `sysreg-test-utils.inc` macro `rw_sys_reg` to cover many new FEAT_* registers and `at` instructions. The important dependency is the include macro plus architecture feature tables; this file is broad integration coverage for sysreg name tables and access permissions.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sysreg/armv9_3-a-sme-sysregs.s`
Tiny positive sysreg test for SME-specific `mpambwsm_el1` read/write. It isolates the SME-gated MPAM bandwidth register from generic MPAM tests.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sysreg/armv9_3-a-sysregs.s`
Positive Armv9.3-A sysreg coverage for MPAM bandwidth registers `mpambw*` and ID/capability registers. It tests both EL-specific naming and read-only vs read/write behavior.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sysreg/armv9_5-a-sysregs.s`
Armv9.5-A sysreg additions using `rw_sys_reg`: delegated SError, SPMU v2, and enhanced software-step registers. The integration role is straightforward name-table growth for newly added architectural features.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sysreg/fpmr.s`
Minimal FP8 sysreg test reading and writing `fpmr`. This is feature-gating and name-table coverage for the FP8 mode register.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sysreg/gcie-sysregs.s`
Broad GCIE sysreg coverage grouped by CPU interface, PPI, and hypervisor control registers, all via `rw_sys_reg` with explicit `w=0` where needed. This tests large-scale sysreg namespace expansion and correct read-only markings.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sysreg/gcs-sysregs.s`
Positive Guarded Control Stack sysreg file for `gcscr_*`, `gcspr_*`, and `gcscre0_el1`. It checks EL-specific naming and read/write acceptance.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sysreg/illegal-sysreg-2.s`
Negative test ensuring write rejection for read-only `pmsidr_el1` under `.arch armv8.2-a+profile`. This is permission-table validation.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sysreg/illegal-sysreg-4b.s`
Negative immediate-range tests for `msr TCO`, `daifclr`, and `daifset` under `+memtag`. It stresses immediate parser bounds and overflow handling rather than sysreg naming itself.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sysreg/illegal-sysreg-7.s`
Negative file covering missing `+lor` feature for `lor*` sysregs and illegal write to read-only `ich_vtr_el2`. This guards both feature gating and access rights.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sysreg/illegal-sysreg-8.s`
Macro-driven negative/positive mix over many sysregs introduced across Armv8.1-A through Armv8.5-A+profile, using `roreg`, `woreg`, and `rwreg` to enforce correct access direction. Its integration role is massive permission-matrix validation against architecture-level availability.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sysreg/illegal-sysreg-8b.s`
Complementary negative sysreg-access test that intentionally flips read-only/write-only expectations and tracks architecture-version availability for many registers. It shares the same purpose as `illegal-sysreg-8.s` but emphasizes the opposite access errors.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sysreg/illegal-sysreg128.s`
Negative D128 sysreg test for `mrrs/msrr`, checking disallowed 128-bit access to `accdata_el1` and invalid register classes/counts for `ttbr0_el1`. This depends on the special 128-bit sysreg access parser and register-pair validation.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sysreg/invalid-sysreg-assert.s`
Regression test for a past parser assertion failure: malformed `msr 000000...` should diagnose cleanly instead of crashing. Its value is robustness, not architecture semantics.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sysreg/mpam-bad.s`
Negative MPAM test: illegal write to read-only `mpambwidr_el1` and illegal use of SME-only `mpambwsm_el1` without `+sme`. It checks both access rights and extension gating.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sysreg/mpamv2.s`
Positive `rw_sys_reg` coverage for `mpamctl_*` sysregs across EL1/EL12/EL2/EL3. It is a focused MPAM v2 namespace test.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sysreg/mpamv2_vid.s`
Positive coverage for `mpamvidcr_el2`, `mpamvidsr_el2`, and `mpamvidsr_el3`. This validates the virtual-ID-related MPAM v2 sysregs.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sysreg/nv3.s`
Positive sysreg test for nested-virtualization controls `nvhcr_el2` and `nvhcrx_el2`. It is simple name-table coverage for NV3.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sysreg/poe2-sysreg-1.s`
Large macro-generated sysreg file for POE2/related features, using `.altmacro` and `rw_sys_reg_16` to emit families like `AFGDTPn_ELx` and `FGDTPn_ELx`. It is valuable as a scalability/regression test for mass-generated sysreg names and suffix concatenation.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sysreg/pops-sysregs-bad.s`
Negative feature-gating file for `dc cigdvaps` and `dc civaps`, mixing `+memtag`, `+pops`, and missing-feature cases. It ensures the assembler differentiates overlapping extension requirements correctly.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sysreg/pops-sysregs.s`
Positive counterpart for `dc cigdvaps` under `+memtag+pops` and `dc civaps` under `+pops`. This isolates the accepted combinations for the new cache maintenance aliases.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sysreg/scr2.s`
Single-register positive test for `scr2_el3` via `rw_sys_reg`. It is narrow name-table coverage for a new EL3 control register.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sysreg/sme-sysreg-illegal.s`
Negative SME sysreg file ensuring write rejection to read-only `id_aa64smfr0_el1` and `smidr_el1`. This checks access permissions within the SME namespace.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sysreg/sme-sysreg.s`
Positive SME sysreg coverage for `svcr`, `smcr_*`, `smpri_el1`, `smprimap_el2`, `smidr_el1`, `tpidr2_el0`, and `mpamsm_el1`. It exercises both the read-only ID registers and writable controls for SME.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sysreg/srmask.s`
Positive `rw_sys_reg` coverage for many `*mask`, `*alias`, and related control-mask registers. This tests newer architectural aliases and masking-control namespace additions.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sysreg/srmask2.s`
Focused positive file for hypervisor mask registers `hcrmask_el2`, `hcrxmask_el2`, `nvhcrmask_el2`, and `nvhcrxmask_el2`. It complements `srmask.s` with EL2/NV-specific names.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sysreg/sve-sysreg.s`
Positive SVE sysreg coverage for `ID_AA64ZFR0_EL1` and `ZCR_EL{1,12,2,3}` with mixed case. It validates read-only ID handling and writable vector-length control sysregs.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sysreg/sysreg-1.s`
Large generic sysreg baseline using `rw_sys_reg`, including ID registers, debug/trace/perf registers, recursive `.altmacro` generation of implementation-defined `S3_op1_Cn_Cm_op2` names, and some explicit generic encodings. This is core integration coverage for sysreg parsing, access rights, and implementation-defined name normalization.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sysreg/sysreg-10.s`
Minimal positive file for `hfgitr2_el2` read/write. It exists to pin a specific newly added register.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sysreg/sysreg-11.s`
Small positive sysreg addendum using `rw_sys_reg` for assorted names like `actlr_el12`, `fgwte3_el3`, `hdbssbr_el2`, `pm`, and `trbmpam_el1`. This looks like a catch-all incremental namespace regression file.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sysreg/sysreg-12.s`
Positive coverage for `tpmax*` and `tpmin*` sysregs across EL0/EL1/EL12/EL2. It is a focused namespace-expansion test.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sysreg/sysreg-2.s`
Armv8.2 sysreg/extension test covering RAS, DC CVAP, AT, and statistical profiling registers. It integrates architecture-version gating with named system instructions and profiling register tables.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sysreg/sysreg-3.s`
Armv8.3 pointer-authentication sysreg file for APIA/APIB/APDA/APDB/APGA key registers. It is a direct name-table/access validation for PA keys.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sysreg/sysreg-4.s`
Armv8.5 system-instruction/sysreg test mixing `cfp/dvp/cpp`, RNG reads, SCXTNUM, memtag sysregs/immediates, and many data-cache maintenance aliases. It exercises both sysreg parsing and instruction alias tables introduced around v8.5.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sysreg/sysreg-5.s`
Single-line test for `tlbi rvae1is, x0`. It likely exists to pin one specific alias/addition in the TLBI tables.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sysreg/sysreg-6.s`
Minimal positive file for `hcr_el2` via `rw_sys_reg`. It is a sanity check for a core EL2 control register in the sysreg macro infrastructure.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sysreg/sysreg-7.s`
Positive LOR/GIC sysreg file under `.arch armv8-a+lor`, including `lor*` registers and ICC/ICH controls. It validates extension-gated register availability and read-only marking for `ich_vtr_el2`.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sysreg/sysreg-8.s`
Large mixed-version sysreg corpus spanning GIC, LOR, trace, activity monitor, FGT, and more, with architecture switches through Armv8.7-A and `+the`. This is a central availability/permission regression matrix for sysregs over multiple architecture levels.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sysreg/sysreg-9-bad.s`
Negative feature-level test for `pmbmar_el1`, `pmbsr_el*`, and `trbsr_el*` under wrong `.arch` selections. It checks that profile-specific or newer-version registers are rejected until the right architecture version is enabled.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sysreg/sysreg-9.s`
Positive counterpart for `pmbmar_el1` under `armv9.5-a+profile` and `trbsr_el{12,2,3}` under `armv9.5-a`. This pins the exact architecture version where those names become valid.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sysreg/sysreg-diagnostic.s`
Diagnostic-focused sysreg test mixing legal and illegal `msr/mrs` uses, including read-only IDs and `spmzr_el0`. It is aimed more at emitted diagnostics than at dense coverage.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sysreg/sysreg-test-utils.inc`
Shared macro include defining `rw_sys_reg` and `rw_sys_reg_128`, the core helpers used throughout the sysreg tests. It is a small but central dependency: many files rely on its `r=`/`w=` booleans to express expected access rights succinctly.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sysreg/sysreg.s`
Generic baseline sysreg file covering PMU overflow set/clear and a wide range of ID registers, plus generic `sN_op`-style names. It is foundational coverage for normal sysreg parsing and explicit read-only marking.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sysreg/sysreg128.s`
Positive 128-bit sysreg access file under `.arch armv9.4-a+d128+the`, using `rw_sys_reg_128` for `par_el1`, `rcwmask_el1`, TTBRs, and `vttbr_el2`. It validates `mrrs/msrr` register-pair syntax and D128 feature gating.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sysreg/sysregs_with_no_restrictions.s`
Consolidated “always-enabled” sysreg/extension test using explicit comments to tie registers to their features without changing `.arch` between lines. Integration role: check that direct extension enables are enough for availability without version switching.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sysreg/sysregs_with_restrictions.s`
Version/extension-gated counterpart that steps architecture levels and `.arch_extension` flags before using the same kinds of sysregs as the unrestricted file. This is useful for studying the exact gating model GAS enforces.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sysreg/tlbid-sysreg-1.s`
Positive TLBID sysreg coverage under `.arch armv8-a+tlbid` for `tlbididr_el1` and virtual TLBID registers. It tests sysreg availability for the TLBID extension.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sysreg/v8-r-bad-sysregs.s`
Negative Armv8-R file rejecting EL3 sysregs, read-only writes, and A-profile-only virtualization registers. It is a profile-specific namespace filter test rather than a pure read/write test.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sysreg/v8-r-sysregs.s`
Positive Armv8-R sysreg corpus for MPU/protection-region registers and `vsctlr_el2`. It is comprehensive profile-specific name-table coverage for R-profile AArch64.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/system-2.s`
Positive Armv8.1 system-instruction aliases: `esb`, `psb csync`, `tsb csync`, and corresponding `hint` encodings. It validates alias-to-hint mapping and mixed-case spellings.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/system-3.s`
Positive Armv8.3 pointer-authentication HINT aliases such as `xpaclri`, `pacia1716`, `autibsp`, etc., each paired with raw `hint` numbers. Integration role: ensure assembler mnemonic aliases map to the correct architectural hint opcodes.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/system-4-invalid.s`
Negative Armv8.7-A DSB nXS barrier test rejecting invalid immediate barrier codes. This is narrow range validation for a new barrier encoding subset.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/system-4.s`
Positive Armv8.7-A and `+xs` DSB nXS barrier coverage using both immediate and named forms (`oshnxs`, `synxs`, etc.). It pairs with the invalid file to establish the exact accepted code set.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/system-5.s`
Positive test for `wfet` and `wfit` across nearly all X registers under Armv8.7-A and `+wfxt`. It is feature-gating plus register-class coverage for the timeout wait instructions.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/system.s`
General AArch64 system-instruction baseline covering exception return, all HINT values, `sysl`, barrier immediates/names, and many `prfm` forms including named prefetch operations. It is a broad alias/parser/encoding integration file for core system syntax.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/tail_padding.s`
Data/BSS layout test for tail padding and alignment using `.p2align`, `.space`, `.local`, and `.comm`. It targets object layout behavior rather than instruction encoding.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/tbz_1.s`
Single relocation/range test for `tbz` with a far target expression `bar + 0x8000`. It likely checks branch relocation handling near range boundaries.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/tev-invalid-1.s`
Negative tests for TEV instructions `tenter` and `texit`, covering immediate range, malformed `nb` modifiers, wrong operand order, and illegal register/immediate operands. This is parser/diagnostic coverage for a small new instruction family.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/tev.s`
Positive TEV coverage for `tenter #imm[, nb]` and `texit[ nb]`, including mixed-case `NB`. It establishes accepted modifier spelling and immediate range endpoints.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/the-1.s`
Macro-generated positive test for THE `rcw*` atomic read/compare/write instruction family over many op variants and selected register combinations. It sits in the encoding layer for the new 128-bit/extended transactional memory-style operations.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/tlbi-invalid-1.s`
Negative TLBI alias test covering illegal extra operands on no-`Xt` forms across base and `+xs` architectures, plus version-specific invalidities. The main risk is alias tables incorrectly inheriting optional `Xt` acceptance.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/tlbi-vmallws2e1.s`
Positive test for `VMALLWS2E1*` TLBI forms across base, `+xs`, and `+tlbid` variants, including register-taking forms where allowed. It validates version and extension interactions for this late-added operation family.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/tlbi_op.s`
Macro-based baseline TLBI alias coverage using `tlbi_m op has_xt` for many classic operations. This is core alias-table validation for whether an operation takes an `Xt` operand.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/tlbid-1.s`
Positive TLBID extension test showing which `tlbi` operations gain explicit `xN` forms under `+tlbid` and `armv9.4-a+tlbid`. It complements the generic TLBI files with extension-enabled operand variants.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/tlbid-2.s`
Large positive `tlbip` corpus over EL1/EL2/EL3-like families, OS/IS variants, and `nxs` variants, always with two X registers. This is central operand/alias coverage for pair-register TLB invalidation instructions.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/tlbid-3.s`
Positive `plbi` alias test for several `vmalle1*` and `alle*` forms with and without `nxs`. It shows the alias layer on top of the same maintenance instruction encodings.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/tlbid-invalid-1.s`
Negative TLBID test for bad `xzr/w` usage, malformed operands, and illegal forms on register-taking TLBI variants. It protects strict GPR-class and syntax checks for the extension.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/tlbid-nod128-invalid-1.s`
Negative file ensuring `tlbip` forms that require `+d128` are rejected without it. This is pure feature-gating coverage.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/tlbip-invalid.s`
Negative `tlbip`/`tlbi` alias test under `.arch armv8-a+d128+xs`, rejecting non-pair-eligible operations and forms that should remain raw `tlbi` only. Study note: useful for understanding which maintenance ops are promotable to pair-register forms.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/tlbip.s`
Primary positive `tlbip` corpus under `.arch armv9.4-a+d128`, macro-generated over a very broad operation set with explicit or implicit register pairs. It is the main encoder/alias baseline for the pair-invalidating instruction family.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/tls-debug.s`
TLS relocation test in `.debug_info` using `%dtprel(var)` and `%dtprel(var+1)` against a `.tdata` symbol deliberately offset by 8. It checks debug-section relocation emission rather than codegen.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/tls-desc.s`
Focused TLSDESC relocation test using `movz/movk` with `:tlsdesc_off_*:` modifiers plus `.tlsdescldr`, `.tlsdescadd`, and `.tlsdesccall`. It exercises assembler-generated relocation records for the TLSDESC ABI sequence.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/tls.s`
Broader TLS relocation corpus covering TLSDESC, TLSGD, TLSIE, and TLSLE forms with explicit relocation comments. It is important ABI-tooling coverage because it validates relocation selection from modifier syntax, not just instruction parsing.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/tme-invalid.s`
Negative Transactional Memory Extension test for `tcancel` immediate ranges and disallowed register operands, plus bad `tstart` operand forms. This is tight parser/range validation for TME mnemonics.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/tme.s`
Positive TME file covering `tstart`, `tcommit`, `ttest`, and `tcancel` with legal immediates and mixed case. It validates the accepted operand class patterns for TME.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/trbe-invalid.s`
Negative test ensuring write rejection to read-only `trbidr_el1`. It is a minimal permission check for TRBE sysregs.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/trbe.s`
Positive TRBE sysreg coverage for read-only ID and writable base/limit/pointer/status/trigger registers. It is standard sysreg name/access validation for the trace buffer extension.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/uao.s`
Positive UAO test covering immediate and register forms of `msr uao` plus `mrs`. It can be gated by an external `DIRECTIVE` macro to force `.arch armv8.2-a`, showing reuse in multiple harness configurations.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/udf-invalid.s`
Negative `udf` immediate-range test rejecting values above 16 bits and negatives. This is simple bounds checking on an exception-generating instruction.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/udf.s`
Positive `udf` file for representative legal immediates `#42` and `#65535`. It is a narrow encoding sanity check.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/undefined_advsimd_armv8_3.s`
Manual `.inst` regression file generating architecturally undefined AdvSIMD FCMLA/FCADD encodings via macros `gen_insns_same` and `gen_insns_elem`. It targets disassembler/validator behavior on patterns the assembler syntax cannot produce directly.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/undefined_by_elem_sz_l.s`
Another manual `.inst` undefined-encoding test, here for combined `sz` and `L` bit patterns on FP by-element instructions. It is valuable for ensuring the decoder recognizes architecturally reserved combinations rather than disassembling them as valid aliases.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/v8-8-a.s`
Small Armv8.8-A positive file for `ld64b`, `dsb oshnxs`, and `msr hcrx_el2`. It acts as a quick smoke test for representative new instruction/sysreg additions.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/verbose-error.s`
Intentionally invalid AArch64 instruction mix used with `-mverbose-error` to exercise richer diagnostics across addressing modes, type mismatches, SIMD qualifiers, and alias restrictions. Its integration role is diagnostic quality rather than encoding correctness.

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/virthostext.s`
Positive virtualization host extension sysreg test using a local `rw_sys_reg` macro for EL12/EL02/CNTHV registers and related controls. It is a good study file for VHE register naming patterns and cross-EL aliasing.

## `sources/binutils-gdb/gas/testsuite/gas/all/align.s`
Generic GAS pseudo-op test for `.p2align`, `.p2alignw`, `.p2alignl`, `.balign`, `.balignw`, and `.balignl`, including fill values and max-skip operands. It targets data layout semantics and fill-byte generation, not any machine backend.

## `sources/binutils-gdb/gas/testsuite/gas/all/align2.s`
Minimal alignment test: align to 16-byte power-of-two and emit one byte. It likely exists to isolate a specific padding/output expectation.

## `sources/binutils-gdb/gas/testsuite/gas/all/altmac2.s`
Short altmacro quoting test where macro `m1` emits literal `"&str"` under `.altmacro` behavior. It validates alternate-macro quoting semantics.

## `sources/binutils-gdb/gas/testsuite/gas/all/altmacro.s`
Broader `.altmacro` test covering concatenation (`&`), `LOCAL`, expression substitution `%(...)`, string argument handling, `.noaltmacro`, and re-enabling `.altmacro`. It is a parser/preprocessor regression file for macro mode switching.

## `sources/binutils-gdb/gas/testsuite/gas/all/asciz.s`
Simple string-directive normalization test for concatenated `.asciz` arguments. It ensures adjacent string tokens and comma-separated strings are merged correctly with terminating NUL.

## `sources/binutils-gdb/gas/testsuite/gas/all/assign-bad-recursive.s`
Negative assignment test for recursive symbol definitions using `=`. It protects the expression resolver against infinite recursion/cycles.

## `sources/binutils-gdb/gas/testsuite/gas/all/assign-bad.s`
Negative test for misuse of `==` assignment/equality syntax on the same symbol. It checks directive/parser diagnostics.

## `sources/binutils-gdb/gas/testsuite/gas/all/assign-ok.s`
Positive assignment semantics test showing `=` reassignment and `==` usage. It complements the bad cases by documenting allowed redefinition behavior.

## `sources/binutils-gdb/gas/testsuite/gas/all/assign.s`
Expression-assignment test with `.global` symbols `x` and `y`, symbol-to-symbol assignment, arithmetic updates, and `.long` emission. It exercises symbol value propagation across later reassignments.

## `sources/binutils-gdb/gas/testsuite/gas/all/base64-bad.s`
Negative `.base64` parser test covering bad lengths, section misuse, invalid characters, malformed padding, missing commas/quotes, and unterminated strings. It targets the generic pseudo-op parser and decoder validation.

## `sources/binutils-gdb/gas/testsuite/gas/all/base64.s`
Positive `.base64` test with multiple strings and a long payload, emitting decoded bytes into `.data`. It validates concatenation of multiple base64 fragments and large input handling.

## `sources/binutils-gdb/gas/testsuite/gas/all/comment.s`
Minimal listing/comment test containing both `#` and C-style comments. Integration role: ensure comments are preserved or ignored appropriately in listings.

## `sources/binutils-gdb/gas/testsuite/gas/all/cond-2.s`
Conditional-assembly and line-marker test ending with `.warning "line 5"`. It appears targeted at line-number accounting under skipped conditionals and preprocessor markers.

## `sources/binutils-gdb/gas/testsuite/gas/all/cond-diag.s`
Diagnostic test for `.if`, `.warnif`, `.errif`, and expression handling around local labels and data size differences. It checks conditional diagnostics and expression evaluation order.

## `sources/binutils-gdb/gas/testsuite/gas/all/cond.s`
Comprehensive conditional-assembly test covering `.if/.elseif/.else/.endif`, `.ifndef`, `.equiv`, relational operators, blank/nonblank macro args (`.ifb/.ifnb`), and suppressed `#define` text in skipped blocks. This is core generic assembler preprocessor logic coverage.

## `sources/binutils-gdb/gas/testsuite/gas/all/const-1.s`
Numeric-literal suffix test using macro `const` to emit values like `0u`, `1ll`, `0x0ull`, etc. It validates constant-suffix parsing across accepted combinations.

## `sources/binutils-gdb/gas/testsuite/gas/all/diff1.s`
Negative test for relocation/expression resolution: `_a - _b` with both undefined should be rejected. It protects the assembler from generating meaningless unresolved differences.

## `sources/binutils-gdb/gas/testsuite/gas/all/end-no-dot.s`
Parser test for directives without leading dots (`if`, `end`, `endif`, `endr`) plus trailing junk/unicode. It checks relaxed directive spelling and end-of-input handling.

## `sources/binutils-gdb/gas/testsuite/gas/all/end.s`
Dot-prefixed counterpart to `end-no-dot.s`, again stressing `.end`, `.endr`, and trailing junk handling. It exists to confirm consistent behavior across both directive spellings.

## `sources/binutils-gdb/gas/testsuite/gas/all/equ-bad.s`
Negative test mixing `.equ` and `.eqv` redefinition semantics on the same symbol. It focuses on strictness differences between those directives.

## `sources/binutils-gdb/gas/testsuite/gas/all/equ-ok.s`
Positive file showing `.equ` can redefine a symbol. It complements the bad case by pinning intended semantics.

## `sources/binutils-gdb/gas/testsuite/gas/all/equiv1.s`
Negative `.equiv` redefinition test where a previously `.equiv`’d symbol is rebound to a different value via another symbol. It enforces immutability of `.equiv`.

## `sources/binutils-gdb/gas/testsuite/gas/all/equiv2.s`
Negative `.equiv` redefinition test using an expression instead of another symbol. Same integration role as `equiv1.s`, with a different expression path.

## `sources/binutils-gdb/gas/testsuite/gas/all/eqv-bad.s`
Negative `.eqv` redefinition test. It validates that `.eqv` behaves as single-assignment.

## `sources/binutils-gdb/gas/testsuite/gas/all/eqv-dot-pdp11.s`
Expression test using `.` in `.data` with `y = . - x` and `z == . - x`, tailored for PDP11-style behavior. It validates location-counter expressions with both assignment operators.

## `sources/binutils-gdb/gas/testsuite/gas/all/eqv-dot.s`
Generic counterpart to the PDP11-specific file, again testing location-counter expressions with `=` and `==`. It is a core expression-evaluation regression.

## `sources/binutils-gdb/gas/testsuite/gas/all/eqv-ok.s`
Positive `.eqv` single-definition smoke test. Its role is minimal but establishes baseline acceptance.

## `sources/binutils-gdb/gas/testsuite/gas/all/err-1.s`
Directive-diagnostic file for `.error`, using DejaGnu annotations to assert exact messages for string, non-string, empty, and custom-text cases. It is tightly coupled to diagnostic wording.

## `sources/binutils-gdb/gas/testsuite/gas/all/err-fakelabel.s`
Negative robustness test ensuring fake/non-printable label names are rejected. It targets lexer sanity and crash resistance.

## `sources/binutils-gdb/gas/testsuite/gas/all/err-sizeof.s`
Diagnostic test for `.sizeof.` and `.startof.` syntax errors, junk-at-end behavior, and missing symbol names, with DejaGnu expectations. This is parser diagnostics coverage for special expression operators.

## `sources/binutils-gdb/gas/testsuite/gas/all/eval.s`
Simple relational-operator evaluation test in conditional assembly using `.equ` constants and `.if/.else`. It verifies the expression engine’s comparison semantics.

## `sources/binutils-gdb/gas/testsuite/gas/all/excl.s`
Tiny expression test for unary `!` in `.equ a,!0`. It pins logical-not evaluation.

## `sources/binutils-gdb/gas/testsuite/gas/all/fastcall.s`
Single quoted-symbol syntax test with `@fastcall_label@0:`. It checks acceptance of symbol names containing `@` and numeric suffixes.

## `sources/binutils-gdb/gas/testsuite/gas/all/fill-1.s`
Layout test for `.fill` between labeled words, combined with `.dc.w`. It validates repetition count and placement relative to labels.

## `sources/binutils-gdb/gas/testsuite/gas/all/float.s`
Comprehensive generic floating-constant and data-directive test covering `.single/.double`, radix prefixes, infinities/NaNs, `.dc.*`, `.dcb.*`, and `.ds.*`. It exercises literal parsing, special FP tokens, and typed data emission.

## `sources/binutils-gdb/gas/testsuite/gas/all/forward.s`
Forward-reference and reassignment semantics test using `.equiv`, `.equ`, `.eqv`, arithmetic, and conditional assembly after later redefinitions. It probes when symbol values are fixed versus re-evaluated.

## `sources/binutils-gdb/gas/testsuite/gas/all/fwdexp.s`
Forward-expression relocation test emitting `label_i + (. - .L1)` via `.dc.a`. It targets relocatable expression folding across sections.

## `sources/binutils-gdb/gas/testsuite/gas/all/incbin.s`
Positive `.incbin` test for full-file and ranged inclusion. It depends on external `incbin.dat` and validates file slicing semantics.

## `sources/binutils-gdb/gas/testsuite/gas/all/itbl-test.c`
Standalone C harness for instruction-table testing: parses an itbl file, assembles/disassembles lines from an asm file via `itbl_*` APIs, and tests register name/value mapping. Important symbols are `main`, `test_reg`, and the `itbl-ops.h` dependency; study note: it is runtime tooling for tests, not test input itself.

## `sources/binutils-gdb/gas/testsuite/gas/all/itbl.s`
Assembler input for the `itbl-test` infrastructure, containing pseudo-instructions like `fee`, `fie`, `fum`, and `pig`. It depends on an external instruction-table description named `itbl`, so without that file it is only a partial view.

## `sources/binutils-gdb/gas/testsuite/gas/all/line-comment.s`
Lexer test that a line comment containing directive-like text does not execute, followed by `.nop`. It guards comment stripping behavior.

## `sources/binutils-gdb/gas/testsuite/gas/all/linefile.s`
Line-marker parsing test with extreme line numbers and filename spellings, each followed by a `.warning`. Integration role: verify source-location tracking and diagnostics under large `#line` values.

## `sources/binutils-gdb/gas/testsuite/gas/all/local-label-overflow.s`
Negative lexer/parser test for absurdly large numeric local label names. It checks bounds handling for local-label numbering.

## `sources/binutils-gdb/gas/testsuite/gas/all/macro.s`
Basic macro-argument parsing test covering commas, space-separated args, quoted strings, empty strings, and skipped pathological cases. It is foundational generic macro-expansion coverage.

## `sources/binutils-gdb/gas/testsuite/gas/all/multibyte.s`
Symbol-name handling test with bidi/unusual multibyte characters alongside a normal `hello` symbol. The risk area is lexer/display normalization and symbol-table correctness with non-ASCII input.

## `sources/binutils-gdb/gas/testsuite/gas/all/multibyte3.s`
Macro/local-label test using multibyte identifiers like `UmlautÄ/Ö/Ü/ß` and ending with a warning. It stresses unicode handling in macros, `\@`, and `.irpc`.

## `sources/binutils-gdb/gas/testsuite/gas/all/none.s`
Simple `.reloc 0, BFD_RELOC_NONE, 0` test. It validates explicit emission of a no-op relocation entry.

## `sources/binutils-gdb/gas/testsuite/gas/all/nop.s`
Minimal `.nop` directive test. It serves as a generic baseline for pseudo-op expansion.

## `sources/binutils-gdb/gas/testsuite/gas/all/octa-div.s`
Arithmetic edge-case test for `.octa` division/modulo overflow involving signed minimum values, with a fallback for non-BFD64 targets. It targets constant-folding correctness in very wide integer expressions.

## `sources/binutils-gdb/gas/testsuite/gas/all/octa.s`
Wide-integer `.octa` emission test with positive, negative, unary complement, and large constants. It checks 128-bit constant parsing and sign handling.

## `sources/binutils-gdb/gas/testsuite/gas/all/org-1.s`
`.org` behavior test in `.text` with architecture-dependent no-op macros and deliberately moving backward/forward around symbols `foo` and `bar`. It targets section location-counter semantics and backend-specific fill behavior.

## `sources/binutils-gdb/gas/testsuite/gas/all/org-2.s`
Data-section `.org` test where `bar` is placed at an already used offset. It checks whether exact-position reuse behaves predictably.

## `sources/binutils-gdb/gas/testsuite/gas/all/org-3.s`
Like `org-2.s` but with `bar` at `0x13`, producing a likely overlapping/unaligned placement edge case. It exercises error or fill policy around partial overlap.

## `sources/binutils-gdb/gas/testsuite/gas/all/org-4.s`
Variant of `.org` placement with `bar` at `0x14`, likely testing exact adjacency after a 4-byte object. It is another boundary condition for location-counter movement.

## `sources/binutils-gdb/gas/testsuite/gas/all/org-5.s`
Another `.org` overlap/placement boundary case, now at `0x15`. Together with `org-2..6` it maps the acceptance window around prior data.

## `sources/binutils-gdb/gas/testsuite/gas/all/org-6.s`
`.org` placement at `0x18`, a non-overlapping later address. It acts as the clearly valid endpoint in the series.

## `sources/binutils-gdb/gas/testsuite/gas/all/overflow.s`
Byte-sized data overflow test using `.dc.b` on many positive/negative constants and symbol-relative expressions before and after defining `zero`. It targets truncation diagnostics and deferred symbol evaluation.

## `sources/binutils-gdb/gas/testsuite/gas/all/p1480.s`
Layout regression test using `.space 0x80 - (. - start)` to place `foo` at a fixed offset. It checks location-counter arithmetic and fill behavior.

## `sources/binutils-gdb/gas/testsuite/gas/all/p2425.s`
Expression-definition test where `GRUMP==.-_frobnitz` and `HALFGRUMP==GRUMP/2` are defined amid emitted data. It validates use of `==` with location-counter-based expressions.

## `sources/binutils-gdb/gas/testsuite/gas/all/pr20312.s`
Regression file for a specific PR: emit one byte then `.err`. It likely checks that an early error still leaves internal state sane.

## `sources/binutils-gdb/gas/testsuite/gas/all/pr23938.s`
Regression test for `.xstabs` section names with prefixes `.stab.index` and `.stab.foo`. It targets special-case handling of stab sections.

## `sources/binutils-gdb/gas/testsuite/gas/all/pr27381.s`
Negative `.incbin` regression attempting to include a directory (`/etc/`). It checks clean error handling for non-regular-file inputs.

## `sources/binutils-gdb/gas/testsuite/gas/all/pr27384.s`
Regression test for `.Psize f,-7` after `.nop`. It targets parser/diagnostic handling of malformed size directives.

## `sources/binutils-gdb/gas/testsuite/gas/all/quad-div.s`
64-bit constant-folding overflow test for `.quad` division/modulo with `INT_MIN/LONG_MIN / -1`, using `.rept` to turn wrong results into observable errors. It is a clever arithmetic regression for host-width-dependent assemblers.

## `sources/binutils-gdb/gas/testsuite/gas/all/quad-div2.s`
Similar division/modulo overflow test but with runtime-detected VMA size via `.offset`/`.dc.a`. It adapts expectations between 32-bit and 64-bit assemblers.

## `sources/binutils-gdb/gas/testsuite/gas/all/quad.s`
Positive `.quad` constant emission test for signed/unsigned 32- and 64-bit-sized values. It covers sign extension and large literal parsing.

## `sources/binutils-gdb/gas/testsuite/gas/all/quad2.s`
Short `.quad` unary-complement test. It isolates bitwise-not handling for 64-bit emission.

## `sources/binutils-gdb/gas/testsuite/gas/all/quoted-label-blank.s`
Quoted symbol-name syntax test where a blank precedes the colon: `"blank-after" :`. It verifies the lexer/parser tolerates spacing after quoted labels.

## `sources/binutils-gdb/gas/testsuite/gas/all/quoted-sym-names.s`
Quoted symbol-name coverage for backslashes, quotes, and doubled quotes inside labels and `.globl`. It is a pure symbol-lexing regression file.

## `sources/binutils-gdb/gas/testsuite/gas/all/redef.s`
Reassignment/layout test using repeated `.set x, .-_start` as the data position changes. It verifies that `.set` can follow the evolving location counter.

## `sources/binutils-gdb/gas/testsuite/gas/all/redef2.s`
Symbol redefinition test changing `sym` between a label, constants, and an external symbol, then later defining a real `sym:` label. It targets symbol-kind transitions and whether later labels override prior `.set` state.

## `sources/binutils-gdb/gas/testsuite/gas/all/redef3.s`
Like `redef2.s` but with `.comm sym, 1` before final use. It adds common-symbol interaction to the redefinition matrix.

## `sources/binutils-gdb/gas/testsuite/gas/all/redef4.s`
Negative/simple test redefining an existing label symbol `sym:` with `.set sym, 0`. It checks whether label symbols can be rebound.

## `sources/binutils-gdb/gas/testsuite/gas/all/redef5.s`
Common-symbol counterpart to `redef4.s`: `.comm sym, 1` then `.set sym, 0`. It tests rebinding rules for common symbols.

## `sources/binutils-gdb/gas/testsuite/gas/all/relax.s`
ULEB128 and alignment relaxation test where label distances straddle size boundaries and `.p2align` adds fill. It exercises multi-pass layout relaxation and re-encoding.

## `sources/binutils-gdb/gas/testsuite/gas/all/simple-forward.s`
Small forward-distance test emitting `L1-L0` into byte/word/long forms with alignment around both labels. It targets consistent distance calculation across data sizes.

## `sources/binutils-gdb/gas/testsuite/gas/all/sleb128-2.s`
Signed LEB128 relocation test using a negative text/data label difference. It validates encoded relocation/folding of cross-section-like expressions.

## `sources/binutils-gdb/gas/testsuite/gas/all/sleb128-3.s`
Simple `.sleb128 100 - 200` negative constant test. It checks direct signed encoding of a small negative result.

## `sources/binutils-gdb/gas/testsuite/gas/all/sleb128-4.s`
SLEB128 test for a large positive expression `_L2 - _L1 + (1 << 31)`. It targets boundary behavior for large signed values after label arithmetic.

## `sources/binutils-gdb/gas/testsuite/gas/all/sleb128-5.s`
SLEB128 test for `_L1 - _L2 + 4`, another small signed expression case. It complements the other expression-driven SLEB tests.

## `sources/binutils-gdb/gas/testsuite/gas/all/sleb128-7.s`
Several SLEB128 expressions combining constants and both label-difference directions. It checks commutativity/association handling in expression folding before signed encoding.

## `sources/binutils-gdb/gas/testsuite/gas/all/sleb128-8.s`
Large unsigned-looking constant fed to `.sleb128`, likely stressing overflow/range handling. It is a numeric edge-case test.

## `sources/binutils-gdb/gas/testsuite/gas/all/sleb128-9.s`
Negative/reloc test for `.sleb128` on undefined local/global symbols. It checks whether unresolved symbols are rejected or relocated correctly.

## `sources/binutils-gdb/gas/testsuite/gas/all/sleb128.s`
Baseline SLEB128 coverage for many positive/negative 32/64-bit-scale constants and a fill tail. It validates generic signed LEB128 encoder correctness.

## `sources/binutils-gdb/gas/testsuite/gas/all/string.s`
Wide-string directive test for `.string8/16/32/64` with alignment between emissions. It checks typed string storage and padding/layout.

## `sources/binutils-gdb/gas/testsuite/gas/all/string2.s`
Alternate string-literal syntax test using `<...>` with decimal/hex/octal/binary character codes and concatenation. It is parser coverage for a less common string notation.

## `sources/binutils-gdb/gas/testsuite/gas/all/struct.s`
`.struct` location-counter test defining `w1/w2/w3` offsets after a `.long`, then returning to `.text`. It validates symbol values produced by struct layout directives.

## `sources/binutils-gdb/gas/testsuite/gas/all/test-example.c`
Example test-generator program built on `../all/test-gen.c`, defining helper macros/functions for a fictional processor and emitting assembler/disassembler test streams. Important symbols include `named_regs`, `jmp_cond`, `cond_jmp_insn`, `groups`, and `main`; it demonstrates how the generic generator API is intended to be extended.

## `sources/binutils-gdb/gas/testsuite/gas/all/test-gen.c`
Reusable C infrastructure for generating assembler/disassembler tests: defines `insn_data`, `func_arg`, `func`, `group_t`, many operand-generation helpers, random-order tables, and `output_insns/output_groups`. It is a key local dependency for generator-based tests; study note: the design intentionally couples emitted assembly text, expected disassembly regex, and encoded bits in one pipeline.

## `sources/binutils-gdb/gas/testsuite/gas/all/version.s`
Tiny test for the special `"GAS(version)"` symbol in conditional assembly and data emission. It validates version-string availability as an assembler-defined symbol.

## `sources/binutils-gdb/gas/testsuite/gas/all/warn-1.s`
Directive-diagnostic test for `.warning`, analogous to `err-1.s`, with DejaGnu expectations for strings, non-strings, empty invocations, and custom text. It locks down warning wording/behavior.

## `sources/binutils-gdb/gas/testsuite/gas/all/weakref1.s`
Large weak-reference semantics test covering references before/after `.weakref`, combinations with undefined/global/weak targets, multiple weakrefs, weakref chains, and symbol definitions. This is core linker-symbol metadata coverage inside GAS; the main risk is mishandling alias strength or reference resolution order.

## `sources/binutils-gdb/gas/testsuite/gas/all/weakref2.s`
Cycle test for `.weakref` aliases `a→b→c→d→e→a`. It targets loop detection and graceful diagnostics.

## `sources/binutils-gdb/gas/testsuite/gas/all/weakref3.s`
Same weakref cycle as `weakref2.s` but declared in reverse order. It checks order-independence of cycle detection.

## `sources/binutils-gdb/gas/testsuite/gas/all/weakref4.s`
Additional weakref semantics test covering duplicate weakrefs and redefinitions via `.set`, labels, and undefined targets. It probes corner cases where alias symbols are later rebound.

## `sources/binutils-gdb/gas/testsuite/gas/all/x930509.s`
Simple label-difference emission test with `.long L2-L1`. It is a compact regression for relative expression handling.

## `sources/binutils-gdb/gas/testsuite/gas/alpha/auto-align-1.s`
Alpha-specific alignment test around `$B/$E` labels and `unop/fnop`, with result stored in `.data`. It checks backend auto-alignment effects on label differences.

## `sources/binutils-gdb/gas/testsuite/gas/alpha/elf-reloc-1.s`
Alpha ELF relocation syntax test using literal-use annotations (`!literal`, `!lituse_base`, `!gpdisp`, etc.) and GP-relative forms. It depends on Alpha-specific relocation parsing and pairing rules, especially matching relocation tags by numeric IDs.

## `sources/binutils-gdb/gas/testsuite/gas/alpha/elf-reloc-2.s`
Negative/edge test for mismatched `!gpdisp!3/!4` sequences across sections. It stresses relocation-pair tracking and section-boundary behavior.

## `sources/binutils-gdb/gas/testsuite/gas/alpha/elf-reloc-3.s`
Minimal `!gpdisp` relocation-pair test with `ldah`/`lda`. It isolates one pairing case for diagnostics or encoding.

## `sources/binutils-gdb/gas/testsuite/gas/alpha/elf-reloc-4.s`
Alpha relocation test for plain memory ops referencing symbols `a/b/c/d`. It likely checks that load/store widths choose the correct ELF relocation types.

## `sources/binutils-gdb/gas/testsuite/gas/alpha/elf-reloc-5.s`
Alpha branch relocation and `samegp` behavior test around local/global/undefined targets and procedures with/without GP setup (`ldgp`). It integrates symbol visibility, procedure metadata (`.ent/.prologue/.end`), and branch relocation policy.

## `sources/binutils-gdb/gas/testsuite/gas/alpha/elf-reloc-6.s`
Further Alpha branch/`samegp` matrix including local labels, undefined symbols, procedures with/without prologues, and same-GP annotations. It is complementary coverage for how GAS decides relocation flavor based on target attributes.

## `sources/binutils-gdb/gas/testsuite/gas/alpha/elf-reloc-7.s`
Alpha cross-section relocation test with data references like `FOO - .`, text branches to `foo/bar`, and an extra `.text2` section. It checks relative relocation handling across sections and for global/local symbols.
