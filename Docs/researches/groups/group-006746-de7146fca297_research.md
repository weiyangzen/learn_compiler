## `sources/llvm-project/llvm/test/MC/AArch64/armv8.1a-lse.s`
- Purpose: exhaustive MC test for AArch64 Large System Extensions encodings and diagnostics, covering atomic CAS/SWP/LD*/*ST families across byte/halfword/word/dword and acquire/release variants.
- Important symbols/configuration: `llvm-mc` runs under `-mattr=+v8.1a,+lse`, several `-mcpu=` values, `+v8r`, and `+lsui`; `CHECK` lines lock exact encodings, `CHECK-ERROR` locks parser/validator failures.
- Dependencies: assembler feature gating for `lse`; operand validation for GPR width, pair-register rules on `casp`, lane/type rejection for SIMD/scalar non-GPR operands.
- Integration role: regression net for TableGen/decoder/AsmParser changes in atomic instruction aliases, system feature propagation from `-mcpu`, and error text formatting.
- Risks: very large golden file is brittle; duplicated negative cases can hide accidental diagnostic drift; any wording/location change in errors will cascade through many checks.
- Study notes: valid forms consistently use `w`/`x` registers even for `casb/cash`; `casp*` requires even/odd consecutive pairs; negative coverage intentionally rejects `b/h/v` register classes and unsupported feature combinations.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.1a-pan.s`
- Purpose: tests PAN system register access in Armv8.1-A, both immediate-form `msr` and register `msr/mrs`.
- Important symbols/configuration: gated by `-mattr=+v8.1a` and also accepted with `+v8r`; checks exact encodings for `msr pan, #0/#1`, `msr pan, x5`, `mrs x13, pan`.
- Dependencies: system-register table must expose `PAN`; pstate-immediate validation must enforce `[0,15]`; destination for `mrs` must be `x` register.
- Integration role: verifies assembler distinguishes pstate-immediate vs general register form and emits correct diagnostics for bad immediates / wrong register class.
- Risks: error text here says “immediate must be an integer in range [0, 15]” even for `msr pan, w0`, so parser behavior is slightly non-obvious and could regress.
- Study notes: PAN is treated like a pstate field for immediate writes but also supports system-register read/write via `x` registers.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.1a-rdma.s`
- Purpose: positive and negative MC coverage for RDM/RDMA AdvSIMD instructions `sqrdmlah` and `sqrdmlsh`.
- Important symbols/configuration: accepted under `+v8.1a` and `+v8r,+rdm`; covers vector, scalar, and by-element forms with fixed encodings and line-relative diagnostic checks.
- Dependencies: feature bit `rdm`; vector-kind validation (`4h/8h/2s/4s`), scalar element validation (`h/s`), and lane range checks.
- Integration role: guards operand matcher correctness for mixed vector/scalar/by-element encodings and feature exposure outside plain `v8.1a`.
- Risks: line-relative `[[ @LINE ]]` checks are stable but sensitive to file edits; mixed invalid-qualifier cases depend on exact multi-error emission order.
- Study notes: valid by-element forms use `vN.h[idx]` or `vN.s[idx]`; rejected examples demonstrate both structural mismatches and out-of-range lane indices.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.1a-vhe.s`
- Purpose: encoding-only coverage for Virtualization Host Extensions system registers introduced around Armv8.1-A.
- Important symbols/configuration: single `llvm-mc -mattr=+v8.1a` run; tests many `msr` names like `TTBR1_EL2`, `SCTLR_EL12`, `CNTP_*_EL02`, `CNTV_*_EL02`.
- Dependencies: system-register name table and encoding map for VHE aliases/EL12 and EL02 forms.
- Integration role: catches wrong op0/op1/CRn/CRm/op2 mappings for system registers and alias spelling/casing changes in emitted assembly.
- Risks: only positive coverage; no negative gating in this file, so invalid-access diagnostics are tested elsewhere.
- Study notes: this file is useful as a compact register-encoding reference for EL12/EL02 VHE-specific sysregs.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.2a-at.s`
- Purpose: verifies `AT S1E1RP/S1E1WP` translation instructions and their `pan-rwv` feature gating.
- Important symbols/configuration: accepted under `+v8.2a`, `-v8.2a,+pan-rwv`, and `+v8r`; rejected when `pan-rwv` is absent.
- Dependencies: feature implication logic between architecture levels and explicit `pan-rwv`; assembler must print “requires: pan-rwv”.
- Integration role: regression test for feature decomposition, ensuring `AT` sub-opcodes are not enabled by generic baseline alone.
- Risks: small file but high value for feature-gating regressions, especially if architecture bundles change.
- Study notes: both instructions share the same diagnostic style and differ only in op encoding and mnemonic suffix.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.2a-bfc.s`
- Purpose: tests `bfc` mnemonic acceptance as an architecture-dependent pretty-printer/alias over `bfi ... wzr`.
- Important symbols/configuration: before `+v8.2a`, output should canonicalize to `bfi w0, wzr, #1, #5`; with `+v8.2a` and later, output should preserve `bfc`.
- Dependencies: alias printing rules in the assembler/disassembler path, not just parser acceptance.
- Integration role: ensures architecture level affects textual round-tripping, important for assembly normalization tests.
- Risks: easy to break if mnemonic-preference logic changes globally; there is no negative/error path here.
- Study notes: this is an alias/canonicalization test more than an encoding test.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.2a-crypto-apple.s`
- Purpose: Apple syntax/variant coverage for Armv8.2 crypto/SHA3/SM4 instructions under `-output-asm-variant=1`.
- Important symbols/configuration: tests Apple-flavored formatting like `sha512h.2d q0, q1, v2` and exact encodings for SHA3 (`eor3`, `xar`, `bcax`, `rax1`) and SM3/SM4.
- Dependencies: `+sha3,+sm4`, Apple asm variant printer, parser support for `q` aliases mixed with `v`.
- Integration role: catches platform-specific assembly syntax regressions independent of encoding correctness.
- Risks: syntax is variant-specific, so generic AArch64 parser/printer refactors can break Apple formatting without changing opcodes.
- Study notes: useful contrast with the generic `armv8.2a-crypto.s`, which uses canonical `vN.<ty>` spellings.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.2a-crypto-error.s`
- Purpose: negative tests for SHA3/SM3 immediate and lane validation.
- Important symbols/configuration: rejects `xar` immediates outside `[0,63]` and SM3 lane indices outside `[0,3]`.
- Dependencies: immediate-range checking and vector-lane diagnostics for crypto instructions with by-element operands.
- Integration role: ensures operand validators report precise ranges and caret positions rather than generic invalid-operand failures.
- Risks: depends on exact error ordering and message wording.
- Study notes: this file isolates operand-range validation, unlike the larger feature-gating crypto file.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.2a-crypto.s`
- Purpose: feature-gating and encoding coverage for SHA3 and SM3/SM4 instructions in generic AArch64 syntax.
- Important symbols/configuration: separate runs with `+sha3,-sm4`, `+sm4,-sha3`, no features, and `+v8r`; `CHECK-SHA` covers SHA3-family encodings, `CHECK-SM` covers SM3/SM4-family encodings.
- Dependencies: independent feature flags `sha3` and `sm4`; parser/printer for vector typed operands.
- Integration role: proves the assembler does not over-enable instructions when only one crypto subset is present.
- Risks: mixed file means failures can come from either feature bundle; note `sm3*` is validated under `CHECK-SM`, so LLVM is treating that group under `sm4` gating in this test surface.
- Study notes: this is primarily a capability matrix test, not a negative operand-shape test.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.2a-dotprod-errors.s`
- Purpose: negative lane-range coverage for `udot`/`sdot` by-element forms.
- Important symbols/configuration: under `+dotprod` and `+v8r,+dotprod`, all four forms with `v2.4b[4]` must fail.
- Dependencies: dot-product operand validator must restrict byte lane to `[0,3]`.
- Integration role: small guardrail against off-by-one bugs in by-element lane checking.
- Risks: only checks substring “vector lane must be an integer in range [0, 3]”, so less brittle than full diagnostic matching.
- Study notes: complements the positive `armv8.2a-dotprod.s` file.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.2a-dotprod.s`
- Purpose: full positive/negative coverage for `udot` and `sdot`, both whole-vector and by-element, including feature enablement via many CPUs.
- Important symbols/configuration: accepted with `+dotprod`, several Cortex/Neoverse/Ampere CPUs, and `+v8r,+dotprod`; rejected with `-dotprod` or plain `+v8.2a/+v8r`.
- Dependencies: CPU feature tables, instruction encodings, alias acceptance for uppercase vector type suffixes.
- Integration role: regression net for target-feature propagation from `-mcpu`, mnemonic encoding, and canonical printer handling of case-insensitive type suffixes.
- Risks: broad CPU list makes the test sensitive to any future CPU feature-table edits.
- Study notes: useful map of which microarchitectures expose `dotprod` by default.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.2a-persistent-memory.s`
- Purpose: tests persistent-memory cache maintenance instruction `dc cvap`.
- Important symbols/configuration: accepted with `+v8.2a`, `+ccpp`, and `+v8r`; rejected when `ccpp` is absent despite `-v8.2a`.
- Dependencies: feature flag `ccpp` and `dc` system instruction decoder/printer.
- Integration role: validates that the architectural subfeature, not just baseline version, governs mnemonic availability.
- Risks: single-instruction file; failures likely indicate feature wiring issues rather than parser bugs.
- Study notes: diagnostic explicitly names `ccpp`, which is the important dependency to remember.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.2a-statistical-profiling.s`
- Purpose: positive and negative coverage for Statistical Profiling Extension instructions/registers.
- Important symbols/configuration: positive runs with `+spe` and `-mcpu=neoverse-n1`; negative runs with no SPE must hide output and emit readable/writable-system-register errors.
- Dependencies: feature bit `spe`, system-register database for `PMB*`/`PMS*`, `psb csync` mnemonic handling, readonly vs writable sysreg classification.
- Integration role: ensures SPE enables both the barrier-like `psb` mnemonic and the profiling sysregs, and that missing feature falls back to unknown-register diagnostics.
- Risks: mixes feature gating, visibility, and access-permission tests; some failures may present as generic sysreg lookup problems.
- Study notes: `PMBIDR_EL1` and `PMSIDR_EL1` are explicitly read-only; this file is a good reference for writable vs readable SPE registers.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.2a-uao.s`
- Purpose: tests UAO pstate/system-register access and immediate validation.
- Important symbols/configuration: accepted under `+v8.2a` and `+v8r`; checks `msr uao, #0/#1`, `msr uao, x1`, `mrs x2, uao`; rejects immediate `#16`.
- Dependencies: pstate immediate `[0,15]` validation and system-register exposure for `UAO`.
- Integration role: parallel to PAN testing, confirming both immediate and register forms are wired for this state bit.
- Risks: limited negative coverage; wrong-register-class cases are not tested here.
- Study notes: UAO behaves similarly to PAN in the assembler surface.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.3a-ID_ISAR6_EL1.s`
- Purpose: validates that `ID_ISAR6_EL1` becomes readable only with `+v8.3a`.
- Important symbols/configuration: positive `mrs x0, ID_ISAR6_EL1` encoding under `+v8.3a`; generic build must emit “expected readable system register”.
- Dependencies: system-register feature gating by architecture version.
- Integration role: tiny but precise regression test for newly added ID register exposure.
- Risks: none beyond sysreg table drift.
- Study notes: no write form is tested here; write rejection is covered in diagnostics elsewhere.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.3a-complex.s`
- Purpose: positive encoding coverage for complex-number AdvSIMD instructions `fcmla` and `fcadd`, including by-element forms.
- Important symbols/configuration: accepted under `+complxnum,+fullfp16` or `+v8.3a,+fullfp16`; covers `h/s/d` vector widths, rotations `0/90/180/270`, and lane-indexed forms.
- Dependencies: feature bits `complxnum`/`fcma` and `fullfp16`; immediate rotation validator; lane-range validator by element width.
- Integration role: catches opcode selection across width/rotation combinations and architecture-vs-feature equivalence.
- Risks: many near-duplicate lines make review difficult; by-element encodings are especially easy to regress.
- Study notes: half-precision forms require `fullfp16`, while single/double precision forms appear again in the no-fp16 variant.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.3a-complex_bad.s`
- Purpose: negative operand coverage for complex-number instructions.
- Important symbols/configuration: rejects invalid rotations for `fcmla` (`1/360/-90`) and `fcadd` (must be `90` or `270`), plus out-of-range element lanes.
- Dependencies: dedicated validators for rotation domain and per-shape lane ranges.
- Integration role: ensures errors are semantic and precise, not collapsed into generic invalid-operand diagnostics.
- Risks: wording-sensitive; lane ranges differ by type (`h` vs `s`) and vector width, so validator refactors can break many lines.
- Study notes: `fcadd` has stricter rotation rules than `fcmla`, which is the main semantic distinction captured here.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.3a-complex_missing.s`
- Purpose: verifies all complex-number mnemonics fail cleanly when `complxnum/fcma` is absent, even if `fullfp16` is present.
- Important symbols/configuration: runs with `+v8.3a,-complxnum,+fullfp16` and with only `+fullfp16`; every instruction must report `instruction requires: fcma`.
- Dependencies: feature decomposition between complex-number support and FP16 support.
- Integration role: prevents accidental enabling of `fcmla/fcadd` through FP16 alone or through base v8.3a.
- Risks: very repetitive; easy to miss if only a subset starts incorrectly assembling.
- Study notes: this file is purely about feature gating, not encoding or operand legality.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.3a-complex_nofp16.s`
- Purpose: positive coverage for complex-number instructions that do not need `fullfp16`.
- Important symbols/configuration: uses only `+complxnum`; covers `s`/`d` vector forms and `s` by-element forms, with multiple rotations.
- Dependencies: `complxnum` feature alone must enable non-half-precision variants.
- Integration role: separates FP16 gating from the core complex-number extension and verifies encodings remain available without FP16.
- Risks: easy to conflate with the full feature file; half-precision instructions intentionally absent.
- Study notes: compare directly against `complex.s` to see which encodings are FP16-dependent.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.3a-complex_nofp16_bad.s`
- Purpose: negative test proving half-precision complex instructions require `fullfp16` even when `complxnum` is enabled.
- Important symbols/configuration: every `4h/8h` vector or `h` by-element form must fail with `instruction requires: fullfp16`.
- Dependencies: feature gating split between `complxnum` and `fullfp16`.
- Integration role: protects against overbroad enablement of half-precision FCMA instructions.
- Risks: repetitive by design; only message text is asserted.
- Study notes: this file complements `complex_nofp16.s` by making the boundary explicit.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.3a-diagnostics.s`
- Purpose: targeted diagnostics for Armv8.3-A additions, mainly pointer-auth load instructions and ID register access.
- Important symbols/configuration: rejects `msr ID_ISAR6_EL1, x0`; validates `ldraa/ldrab` index range/multiplicity and flags writeback-base-equals-destination as unpredictable.
- Dependencies: writable/readable sysreg classification, PA load addressing-mode validator, special unpredictable-instruction checks.
- Integration role: ensures assembler emits architecture-specific diagnostics beyond generic parse errors.
- Risks: index diagnostics depend on exact wording and numeric bounds; unpredictable checks are subtle semantic rules.
- Study notes: `ldraa/ldrab` offsets must be multiples of 8 in `[-4096, 4088]`; `sp`/`xzr` combinations show additional operand restrictions.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.3a-js.s`
- Purpose: tests JavaScript conversion instruction `fjcvtzs`.
- Important symbols/configuration: accepted with `+v8.3a` or `+jsconv`; rejected with no feature, and with `+jsconv,-fp-armv8` the diagnostic must mention both `fp-armv8 jsconv`.
- Dependencies: composite feature requirements for floating-point plus JS conversion.
- Integration role: guards multi-feature requirement reporting and exact encoding of the single instruction.
- Risks: tiny file, but useful because composite feature diagnostics often regress.
- Study notes: `fjcvtzs w0, d0` is the only instruction covered; it is a pure gating test plus one encoding.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.3a-pauth.s`
- Purpose: minimal positive encoding test for pointer-authentication hint mnemonic `paciasp`.
- Important symbols/configuration: requires `+pauth`; checks single encoding `[0x3f,0x23,0x03,0xd5]`.
- Dependencies: pauth feature flag and hint-alias printer.
- Integration role: smoke test ensuring the mnemonic is recognized when the extension is enabled.
- Risks: very limited coverage; richer pauth behavior is covered in `signed-pointer.s`.
- Study notes: this file is essentially a sanity check.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.3a-rcpc.s`
- Purpose: positive and negative coverage for RCpc loads `ldaprb`, `ldaprh`, `ldapr`.
- Important symbols/configuration: accepted with `+v8.3a`, certain CPUs, or explicit `+rcpc`; rejected under plain `+v8.2a`.
- Dependencies: `rcpc` feature and CPU feature tables; optional `#0` should print canonically as omitted.
- Integration role: verifies feature enablement pathways and exact encodings for byte/halfword/word/dword forms.
- Risks: CPU feature-table changes can invalidate acceptance expectations.
- Study notes: `ldapr` accepts both explicit `#0` and bare `[xN]`, and printer normalizes to the shorter form.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.3a-signed-pointer.s`
- Purpose: comprehensive pointer-authentication and signed-pointer test suite spanning sysregs, hint aliases, PA instructions, authenticated branches/returns, and `ldraa/ldrab`.
- Important symbols/configuration: with `+v8.3a` it checks readable/writable key registers, mnemonic aliases over `hint #imm`, core PA instructions (`pacia`, `autia`, `pacga`, `xpaci`, etc.), control-flow forms (`braa`, `retaa`, `eretab`), and authenticated loads with/without writeback.
- Dependencies: base v8.3 sysreg exposure, separate `pa` instruction requirement for many mnemonics, alias printing between `hint` and named mnemonics, address-range validation for `ldraa/ldrab`.
- Integration role: major integration test for PA architecture support across parser, printer, system-register tables, and feature gating split between v8.3 and `pa`.
- Risks: dense, mixed-purpose file is brittle; some instructions are accepted as aliases under no-v8.3 while others hard-fail on missing `pa`, so feature semantics are easy to misread.
- Study notes: key distinction is that certain hint-space mnemonics round-trip as `hint #imm` without v8.3, while true PA instructions and PA sysregs require enabled support.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.4a-actmon.s`
- Purpose: large coverage set for Armv8.4-A Activity Monitors system registers, including readable/writable classification.
- Important symbols/configuration: positive run under `+v8.4a`; `CHECK-RO` asserts some registers are read-only on write (`AMCFGR_EL0`, `AMCGCR_EL0`, `AMEVTYPER0*`); `CHECK-ERROR` asserts all names are unknown without v8.4a.
- Dependencies: extensive sysreg table entries and access-permission metadata.
- Integration role: regression suite for the Activity Monitor sysreg namespace, especially important because it spans many consecutively encoded register names.
- Risks: large table is maintenance-heavy; numbering like `AMEVCNTR110_EL0`/`AMEVTYPER115_EL0` is visually error-prone.
- Study notes: this is primarily a sysreg database test, not an instruction semantics test.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.4a-dit.s`
- Purpose: tests Data Independent Timing (`DIT`) pstate/system-register support and immediate validation.
- Important symbols/configuration: under `+v8.4a`, accepts `msr DIT, #1`, `msr DIT, x0`, `mrs x0, DIT`; rejects immediates outside `[0,15]`; without v8.4a, all forms should fail as unknown pstate/sysreg accesses.
- Dependencies: v8.4 sysreg/pstate exposure and pstate immediate validator.
- Integration role: mirrors earlier PAN/UAO tests for a new architectural state bit, ensuring both read/write forms are live only with the correct feature.
- Risks: diagnostic expectations are exact and include both pstate and sysreg failure modes.
- Study notes: DIT is modeled as both an immediate-updatable pstate field and a readable/writable register form.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.4a-flag-error.s`
- Purpose: negative-only validation for Armv8.4 flag-manipulation instruction `rmif`.
- Important symbols/configuration: rejects bad first immediate outside `[0,63]`, bad mask immediate outside `[0,15]`, and invalid use of `sp` as the source register.
- Dependencies: operand-range checks and GPR-class validation.
- Integration role: focused guard against parser/validator regressions for a newer instruction without coupling to encoding goldens.
- Risks: no positive coverage here, so failures only tell you validation changed, not whether encoding still works elsewhere.
- Study notes: `rmif` uses two distinct immediate domains, which is the main detail preserved by this file.
