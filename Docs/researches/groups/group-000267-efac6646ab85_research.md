## `sources/binutils-gdb/gas/testsuite/gas/sh/arch/sh4al-dsp.s`
Purpose: generated positive-coverage corpus for `sh4al-dsp`, intended to contain every valid instruction and inherited opcode for that SH variant. Important symbols/config: `.text`, label `sh4al_dsp`, auto-generation note, and inline opcode metadata/comments tied to `sh-opc-gen-as.pl` and `opcodes/sh-opc.h`. Dependencies/integration: drives GAS SH opcode tables, operand-class validation, parallel DSP issue rules, and architecture gating. Risks/study notes: because it is generated, edits belong in opcode definitions or the generator; failures usually mean the opcode inventory or expected inheritance chain changed.

## `sources/binutils-gdb/gas/testsuite/gas/sh/dsp.s`
Purpose: small positive test for core SH DSP move and arithmetic instructions. Important symbols/config: global label `dsp_tests`; exercises `movs.w`, `movs.l`, `padd`, and `plds ... mach`. Dependencies/integration: hits SH DSP register classes (`x0/x1/y0/y1/m0/m1/a0/a1`) and load/store syntax in the SH assembler. Risks/study notes: compact coverage only; it is useful as a readable sanity sample compared with the exhaustive generated SH DSP files.

## `sources/binutils-gdb/gas/testsuite/gas/sh/err-1.s`
Purpose: negative test ensuring undefined external targets in `bt` and `bra` produce diagnostics instead of crashes. Important symbols/config: `dg-do assemble`, label `start`, expected `dg-error "undefined symbol"`. Dependencies/integration: exercises symbol resolution during SH branch parsing and fixup creation. Risks/study notes: this is about robust error handling, not encoding correctness.

## `sources/binutils-gdb/gas/testsuite/gas/sh/err-at.s`
Purpose: syntax rejection test for invalid `@(...)` memory forms. Important symbols/config: uses `dg-error` and `dg-bogus` to distinguish syntax errors from wrong secondary diagnostics; valid controls are `@r0` and `@(r0,r0)`. Dependencies/integration: targets SH operand parser details around parenthesized indirect addressing and special `r0` pairing rules. Risks/study notes: useful for parser regressions because several near-miss spellings are intentionally mixed with accepted forms.

## `sources/binutils-gdb/gas/testsuite/gas/sh/err-be.s`
Purpose: verifies endianness option/directive mismatch detection. Important symbols/config: target-limited DejaGnu directives, `-little` command-line option, `.big` directive, expected `-big required` error. Dependencies/integration: assembler option state must be cross-checked against section endianness directives. Risks/study notes: catches configuration drift rather than instruction parsing bugs.

## `sources/binutils-gdb/gas/testsuite/gas/sh/err-le.s`
Purpose: mirror of `err-be.s` for the opposite mismatch. Important symbols/config: `-big` option with `.little` directive and expected `-little required` diagnostic. Dependencies/integration: same endianness-consistency path in GAS SH backend. Risks/study notes: paired with `err-be.s`; both should stay symmetric.

## `sources/binutils-gdb/gas/testsuite/gas/sh/err-mova.s`
Purpose: negative test for `mova` PC-relative constraints. Important symbols/config: labels `negative`, `start`, `aligned`, `unaligned`; expected errors for negative/past-target or unaligned destinations. Dependencies/integration: exercises SH `mova` offset computation, alignment enforcement, and range checking. Risks/study notes: alignment and sign/range checks are easy relocation-regression points.

## `sources/binutils-gdb/gas/testsuite/gas/sh/err-sh4a-fp.s`
Purpose: negative coverage for SH4A floating-point opcodes `fpchg`, `fsrra`, and `fsca`. Important symbols/config: expected errors for excess operands, missing operands, and wrong register classes (`fpul`, `dr`, `fr`). Dependencies/integration: tests operand-count and operand-type validation in SH4A FP parsing. Risks/study notes: useful because these opcodes have unusual operand shapes compared with classic SH FP ops.

## `sources/binutils-gdb/gas/testsuite/gas/sh/err-sh4a.s`
Purpose: negative coverage for SH4A non-FP additions such as `movli.l`, `movco.l`, `movua.l`, `icbi`, `prefi`, and `synco`. Important symbols/config: many malformed operand combinations plus missing/excess operand cases. Dependencies/integration: validates new SH4A addressing restrictions, especially `movli.l`/`movua.l` forms and cache-control op syntax. Risks/study notes: these are architecture-extension edges where accidental acceptance of legacy forms is plausible.

## `sources/binutils-gdb/gas/testsuite/gas/sh/err-sh4al-dsp.s`
Purpose: negative test for SH4AL-DSP-only operand restrictions and dual-issue pairing rules. Important symbols/config: assembled with `-dsp`; checks invalid `ldrc` operand, `movx/movy` lane/register constraints, mandatory `nopx`/`nopy`, duplicate `movx/movy`, and invalid `dct`/`pmuls` combinations. Dependencies/integration: stresses the SH DSP packetizer/parser rather than simple opcode decoding. Risks/study notes: this file encodes semantic constraints that are not obvious from mnemonic syntax alone.

## `sources/binutils-gdb/gas/testsuite/gas/sh/fdpic.s`
Purpose: relocation smoke test for SH FDPIC relocation suffixes. Important symbols/config: emits `.long` entries using `@PCREL`, `@FUNCDESC`, `@GOT`, `@GOTOFF`, `@GOTFUNCDESC`, and `@GOTOFFFUNCDESC` on symbol `foo`. Dependencies/integration: assembler must parse and emit the correct relocation kinds for FDPIC-enabled targets. Risks/study notes: ABI-facing; failures usually indicate relocation mapping regressions.

## `sources/binutils-gdb/gas/testsuite/gas/sh/fp.s`
Purpose: positive coverage for classic SH floating-point instruction syntax, likely from compiler output. Important symbols/config: function `_foo`, many `fmov.s`, arithmetic/comparison ops, `float/ftrc`, `fpscr/fpul` transfers, and `lds/sts` interactions. Dependencies/integration: exercises SH FP register naming, memory forms, and system-register moves. Risks/study notes: includes compiler metadata/comments but the core value is broad FP syntax coverage.

## `sources/binutils-gdb/gas/testsuite/gas/sh/pcrel-coff.s`
Purpose: tests SH PC-relative literal-pool addressing in a COFF-flavored style. Important symbols/config: label `code`, literal label `litpool`, `mov.l` with symbolic and numeric PC-relative forms, `mova`, and data expression `code - .`. Dependencies/integration: assembler must compute PC-relative offsets correctly across instruction and data boundaries. Risks/study notes: literal-pool arithmetic and `.`-relative expressions are classic backend-specific pitfalls.

## `sources/binutils-gdb/gas/testsuite/gas/sh/pcrel.s`
Purpose: ELF-style SH PC-relative addressing test similar to `pcrel-coff.s`. Important symbols/config: `@(litpool,pc)`, `@(litpool+4,pc)`, raw numeric displacement, `mova @(litpool-.,pc), r0`, and literal `code - .`. Dependencies/integration: covers symbolic displacement parsing and relocation/fixup generation for SH PC-relative loads. Risks/study notes: useful for comparing symbolic versus already-folded numeric forms.

## `sources/binutils-gdb/gas/testsuite/gas/sh/pcrel2.s`
Purpose: mixed branch and data-expression PC-relative test. Important symbols/config: `bf foo`, `bra foo`, data label `bar` with `.long/.word/.byte . - foo`. Dependencies/integration: combines branch fixups with absolute data expressions to verify section-relative arithmetic and size truncation handling. Risks/study notes: `.byte . - foo` is especially useful for overflow/sign-extension regressions.

## `sources/binutils-gdb/gas/testsuite/gas/sh/pic.s`
Purpose: SH PIC relocation and call-sequence coverage. Important symbols/config: GOT base via `.Lgot`, relocations `@GOT`, `@GOTOFF`, `@PLT`, and two hand-written old/new PLT delta formulas around `.LPLTcall_old` and `.LPLTcall_new`. Dependencies/integration: assembler must preserve relocation expressions rather than over-folding them, and must accept PIC calling idioms. Risks/study notes: the old/new PLT formulas are subtle ABI regression tripwires.

## `sources/binutils-gdb/gas/testsuite/gas/sh/reg-prefix.s`
Purpose: parser test for a prefixed register token. Important symbols/config: single instruction `mov.l @r1,$r0`. Dependencies/integration: exercises whether `$r0` is accepted or normalized by the SH frontend. Risks/study notes: tiny but syntax-sensitive; likely guards compatibility with alternate assembler dialects.

## `sources/binutils-gdb/gas/testsuite/gas/sh/renesas-1.s`
Purpose: minimal symbol/emission test. Important symbols/config: `.long foo` before label `foo`. Dependencies/integration: checks relocation/symbol definition handling for a forward reference in very small Renesas-style SH input. Risks/study notes: useful as a baseline for object emission, not opcode coverage.

## `sources/binutils-gdb/gas/testsuite/gas/sh/sh2a-pic.s`
Purpose: relocation parsing test for SH2A `movi20` with PIC/FDPIC-style suffixes. Important symbols/config: `#foo@GOT`, `#foo@GOTOFF`, `#foo@GOTFUNCDESC`, `#foo@GOTOFFFUNCDESC`. Dependencies/integration: ties SH2A immediate encoding support to relocation expression handling. Risks/study notes: immediate-size and relocation-kind interaction is the key edge.

## `sources/binutils-gdb/gas/testsuite/gas/sh/sh2a.s`
Purpose: positive coverage for SH2A new instructions and larger displacement forms. Important symbols/config: bit operations (`band/bset/...`), `clips/clipu`, `divs/divu`, large-disp `fmov`/`mov`/`movu`, `jsr/n`, `ldbank/stbank`, `movi20/movi20s`, `movml/movmu`, `mulr`, `resbank`, `rtv/n`, `stc tbr`. Dependencies/integration: validates SH2A opcode table extensions, scaled displacement rules, and special-register syntax. Risks/study notes: broad but not exhaustive; especially valuable for odd forms like `@@(255*4,tbr)` and 20-bit immediates.

## `sources/binutils-gdb/gas/testsuite/gas/sh/sh4a-dsp.s`
Purpose: positive coverage for SH4A plus DSP-visible instructions. Important symbols/config: `movli.l`, `movco.l`, `movua.l`, `icbi`, `prefi`, `synco`, plus SH4-only system-register/cache ops (`dbr`, `sgr`, `movca.l`, `ocbi/ocbp/ocbwb`, `pref`). Dependencies/integration: ensures coexistence of SH4A cache/memory ops with DSP-capable architecture selection. Risks/study notes: architecture inheritance matters; comments explicitly flag instructions present in SH4 but absent in SH3-DSP.

## `sources/binutils-gdb/gas/testsuite/gas/sh/sh4a-fp.s`
Purpose: positive syntax test for SH4A FP additions. Important symbols/config: `fpchg`, unary `fsrra frN`, and `fsca fpul, drN`. Dependencies/integration: covers correct operand classes and register pairing for these newer FP opcodes. Risks/study notes: small file but important because these mnemonics have atypical argument counts.

## `sources/binutils-gdb/gas/testsuite/gas/sh/sh4a.s`
Purpose: positive SH4A non-DSP instruction test. Important symbols/config: `movli.l`, `movco.l`, `movua.l`, `icbi`, `prefi`, `synco`, and immediate `tst #128,r0`. Dependencies/integration: covers SH4A cache-control and unaligned-load syntax in a plain SH4A configuration. Risks/study notes: overlap with `sh4a-dsp.s` helps separate architecture-mode bugs from DSP-mode interactions.

## `sources/binutils-gdb/gas/testsuite/gas/sh/sh4al-dsp.s`
Purpose: positive, human-authored SH4AL-DSP test emphasizing packetized `movx/movy`, `ldrc`, data-path mode ops, and DSP arithmetic. Important symbols/config: explicit `nopx`/`nopy` labels, `setdmx/setdmy/clrdmxy`, packet pairs, `dct`/`dcf` forms, `pmuls`, `pclr`, `psub`, `pswap`, `prnd`. Dependencies/integration: exercises packet formation, operand-lane legality, and dual-issue DSP instruction semantics. Risks/study notes: complementary to the generated exhaustive file; easier to study for pairing rules.

## `sources/binutils-gdb/gas/testsuite/gas/sh/sign-extension.s`
Purpose: immediate sign-extension test. Important symbols/config: `mov #0xfffffff0, r0` under `.align 2`. Dependencies/integration: checks that the assembler accepts and truncates/sign-extends a negative immediate into SH `mov #imm8`. Risks/study notes: very focused regression test for constant folding and diagnostic policy.

## `sources/binutils-gdb/gas/testsuite/gas/sh/tlsd.s`
Purpose: SH dynamic TLS model test with PIC prologue. Important symbols/config: `.tdata` symbols `foo/bar/baz`, function `fn`, relocations `@TLSGD`, `@TLSLDM`, `@DTPOFF`, `__tls_get_addr@PLT`, GOT base in `.L3`. Dependencies/integration: ABI-heavy coverage for dynamic TLS sequence generation and mixed local/global TLS references. Risks/study notes: instruction ordering around `jsr` delay slots and GOT-base arithmetic is part of the tested contract.

## `sources/binutils-gdb/gas/testsuite/gas/sh/tlsnopic.s`
Purpose: SH local-exec/non-PIC TLS test. Important symbols/config: `.tdata`, function `fn`, `stc gbr,r1`, and `foo@TPOFF`. Dependencies/integration: validates TLS offset relocation emission without PIC/GOT scaffolding. Risks/study notes: simple but ABI-relevant; `gbr` usage is the key SH TLS mechanism here.

## `sources/binutils-gdb/gas/testsuite/gas/sh/tlspic.s`
Purpose: SH main-binary PIC TLS test. Important symbols/config: function `fn`, GOT setup via `.L3`, `foo@GOTTPOFF`, and `stc gbr,r1`. Dependencies/integration: covers PIC local-exec/initial-exec style access using GOT-resolved TLS offsets. Risks/study notes: pairs with `tlsnopic.s` and `tlsd.s` to separate TLS model handling.

## `sources/binutils-gdb/gas/testsuite/gas/sh/too_large.s`
Purpose: regression input around large local label deltas and compiler-like code layout. Important symbols/config: `.byte .L302-.L307` family followed by long basic blocks and FP register transfers. Dependencies/integration: stresses expression sizing/range handling on SH data directives and branch/literal code in the same file. Risks/study notes: the small `.byte` deltas are the likely point of failure, not the surrounding function body.

## `sources/binutils-gdb/gas/testsuite/gas/sparc-solaris/addend.s`
Purpose: Solaris/SPARC addend handling test for branches and data references. Important symbols/config: repeated `ba foo1+0x4`, `ba foo1`, and `.word foo1` / `.word foo1+4`. Dependencies/integration: checks relocation addend encoding for both control-flow and data relocations. Risks/study notes: duplicate forms likely ensure deterministic handling rather than optimizer-dependent behavior.

## `sources/binutils-gdb/gas/testsuite/gas/sparc-solaris/sol-cc.s`
Purpose: real-world Solaris SPARC assembly from Sun/CC style output. Important symbols/config: `main`, `msg`, Solaris section names, `.proc/.type/.size`, `.stabs/.xstabs`, and classic `save/call/restore` sequence. Dependencies/integration: exercises parser compatibility with Solaris assembler syntax and debug records. Risks/study notes: large metadata payload is part of the test surface; not just the executable instructions.

## `sources/binutils-gdb/gas/testsuite/gas/sparc-solaris/sol-gcc.s`
Purpose: Solaris-targeted GCC output sample using `.stabs`. Important symbols/config: `main`, `msg`, `.LLC0`, mixed `.text/.rodata`, `.proc`, `.size`, and many stab records. Dependencies/integration: validates GNU as acceptance of GCC-emitted Solaris syntax and debug directives. Risks/study notes: complements `sol-cc.s` by covering a different producer dialect.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/asi-arch-error.s`
Purpose: negative test that an ASI requiring a newer architecture is rejected. Important symbols/config: single `ldda [%g0] #ASI_FL16_P, %f0`. Dependencies/integration: architecture-level gating for ASI constants. Risks/study notes: tiny but ABI/ISA-version sensitive.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/asi-bump-warn.s`
Purpose: warning-path test that an ASI load bumps required hardware capability. Important symbols/config: `lda [%g0] #ASI_P, %g1`. Dependencies/integration: assembler must associate opcode/ASI use with architecture capability diagnostics. Risks/study notes: this is about metadata/warnings, not encoding failure.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/asi.s`
Purpose: broad positive coverage for SPARC ASI-addressed loads. Important symbols/config: many `lduwa` forms using numeric ASIs and symbolic names such as `ASI_AIUP`, `ASI_PRIMARY_NOFAULT_LITTLE`, etc. Dependencies/integration: parser must map ASI names to constants and accept both numeric and symbolic forms. Risks/study notes: mainly enumeration coverage; useful when ASI tables change.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/call-relax.s`
Purpose: relaxation test for turning `call` into shorter forms when possible. Important symbols/config: labels `foo`/`bar`, one internal `call bar, 0` and one `_undefined` call. Dependencies/integration: tests call relaxation without breaking undefined-symbol relocation behavior. Risks/study notes: defined vs undefined target contrast is the core point.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/cbcond-diag.s`
Purpose: negative coverage for CBCOND immediate range checking. Important symbols/config: `cwbe %o1, +32,1f` and `cwbe %o1, -17,1f`, both outside simm5. Dependencies/integration: immediate parsing and range diagnostics for CBCOND encodings. Risks/study notes: compact overflow boundary test.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/cbcond.s`
Purpose: exhaustive-ish positive coverage for CBCOND mnemonics and register/immediate second operands. Important symbols/config: long matrix of `cw*` and `cx*` conditions with immediates spanning valid simm5 values and branch target `1f`. Dependencies/integration: tests mnemonic aliases, integer-width variants, and immediate encoding. Risks/study notes: ideal reference set for CBCOND parser behavior.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/cfr.s`
Purpose: tests read/write access to `%cfr`. Important symbols/config: `wr` with register and immediate operands, plus several `rd %cfr, reg`. Dependencies/integration: validates ASR name recognition and operand forms. Risks/study notes: low complexity, focused on special-register namespace.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/crypto.s`
Purpose: positive coverage for SPARC crypto extension instructions. Important symbols/config: hash op mnemonics, AES/DES/Kasumi/Camellia forms, CRC, and full `mpmul/montmul/montsqr` immediate space 0..31. Dependencies/integration: opcode table coverage for v9e/v9m-era crypto and matrix-math instructions. Risks/study notes: immediate-range completeness is the important part for the `*mul/*sqr` families.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/dcti-couples.s`
Purpose: architecture-policy test around paired delayed-control-transfer instructions. Important symbols/config: back-to-back `bcc`/`b` and later `b`/`b`, with comments about unpredictability or deprecation on certain architectures. Dependencies/integration: assembler warning/acceptance policy for DCTI couples across SPARC levels. Risks/study notes: semantic comments are the test’s meaning; behavior is version-sensitive.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/edge.s`
Purpose: positive VIS EDGE instruction coverage. Important symbols/config: `edge8/edge8cc/edge8n`, `edge8l*`, `edge32*` families across several G/L/O regs. Dependencies/integration: tests mnemonic variants and operand parsing for VIS media extensions. Risks/study notes: mostly table coverage.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/flush.s`
Purpose: syntax coverage for `flush` addressing forms. Important symbols/config: bracketed and unbracketed base+index/base+imm permutations. Dependencies/integration: parser must normalize multiple accepted syntaxes to the same addressing mode. Risks/study notes: useful for dialect-compatibility regressions.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/fpcmpshl-diag.s`
Purpose: negative tests for FPCMP*SHL instructions. Important symbols/config: bad imm2 value `4` and invalid floating-register class/number selections (`%f33`, `%f53`, etc.). Dependencies/integration: checks both immediate range and even/double-register alignment rules. Risks/study notes: these instructions are register-encoding-sensitive, so bad-register diagnostics matter.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/fpcmpshl.s`
Purpose: positive coverage for FPCMP*SHL instruction family. Important symbols/config: `fpcmpule/ugt/eq/ne` for 8/16/32, plus `de` and `ur` variants; immediates are expressed as literals and foldable arithmetic. Dependencies/integration: tests expression folding in immediate operands as well as opcode recognition. Risks/study notes: the arithmetic immediates ensure the parser is not restricted to raw numerals.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/gotop32.s`
Purpose: 32-bit GOTOP relocation test. Important symbols/config: symbol `sym`, `%gdop_hix22`, `%gdop_lox10`, and memory reference tagged `%gdop(sym)`. Dependencies/integration: assembler must emit the 32-bit GOT-data-operation relocation sequence correctly. Risks/study notes: ABI/relocation specific.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/gotop64.s`
Purpose: 64-bit counterpart to `gotop32.s`. Important symbols/config: same relocation operators but with `ldx`. Dependencies/integration: ensures relocation names work with 64-bit load forms and sparc64 object semantics. Risks/study notes: any difference from 32-bit handling is intentional and ABI-driven.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/hpcvis3.s`
Purpose: large positive corpus for HPC/VIS3 and related later-SPARC instructions. Important symbols/config: `ldx ... %efsr`, fused FP ops, addxc family, count/mask ops, SIMD shifts, `pdistn`, `movdtox/movxtod`, `xmulx`, floating compare ops, `flcmps/flcmpd`, `lzd`. Dependencies/integration: broad opcode-table and register-class coverage across several extension sets. Risks/study notes: breadth makes it good smoke coverage but weak for pinpointing a single regression.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/hwcaps-bump.s`
Purpose: verifies hardware-capability bumping for opcodes tied to newer features. Important symbols/config: writes to `%mcdper` and `%mwait`. Dependencies/integration: instruction parsing must also annotate architecture/hwcap requirements. Risks/study notes: warning/feature bookkeeping rather than encoding is the focus.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/ima.s`
Purpose: minimal positive test for IMA instructions. Important symbols/config: `fpmaddx` and `fpmaddxhi`. Dependencies/integration: opcode recognition and FP register constraint enforcement for this narrow extension. Risks/study notes: tiny smoke test only.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/imm-plus-rreg.s`
Purpose: parser test for address expressions using `%rN` aliases in `imm + reg` forms. Important symbols/config: loads/stores using `%r8` and `%r18` rather than `%g/%o/%l/%i` aliases. Dependencies/integration: register-name parser must accept raw architectural register numbers in memory operands. Risks/study notes: useful dialect/compatibility guard.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/ld_st_fsr.s`
Purpose: positive test for `ld`/`st` with `%fsr`. Important symbols/config: `ld [%g3], %fsr` and `st %fsr, [%g3]`. Dependencies/integration: special treatment of FSR in generic load/store parser. Risks/study notes: simple but catches special-register routing mistakes.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/ldd_std.s`
Purpose: positive coverage for `ldd/ldda/std/stda`. Important symbols/config: plain and ASI-tagged forms, using `%o0/%o2` pairs. Dependencies/integration: doubleword memory op parsing, register pairing, and ASI syntax. Risks/study notes: paired-register correctness matters.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/ldm-stm-diag.s`
Purpose: negative diagnostics for `ldm/stm` family displacement overflow. Important symbols/config: `0x401` in simm10 field for `ldmsh` and `stmh`. Dependencies/integration: immediate-range enforcement in newer memory-stream instructions. Risks/study notes: very targeted boundary test.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/ldm-stm.s`
Purpose: positive coverage for `ldm*/stm*` and ASI variants across signed/unsigned/word/xword forms. Important symbols/config: many base+reg, base+imm, immediate-only, and `%asi` forms for `ldmsh/ldmuh/ldmsw/ldmux/...` and stores. Dependencies/integration: exercises parser normalization and opcode matrix for this extension. Risks/study notes: broad addressing-form coverage is the main value.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/ldmf-stmf-diag.s`
Purpose: negative tests for floating `ldmf/stmf` family. Important symbols/config: simm10 overflow, invalid `%f` destination alignment for `ldmfd/stmfd`. Dependencies/integration: checks both address range and double-register constraints. Risks/study notes: paired with the positive file below.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/ldmf-stmf.s`
Purpose: positive coverage for `ldmfs/ldmfd` and store counterparts with and without ASI. Important symbols/config: scalar `%f1` and double `%f32` forms across several addressing styles. Dependencies/integration: FP register-class enforcement plus memory-stream opcode parsing. Risks/study notes: `%f32` indicates double-register alignment expectations.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/ldtw_sttw.s`
Purpose: positive coverage for twinword load/store instructions. Important symbols/config: `ldtw`, `ldtwa`, `sttw`, `sttwa` with numeric ASI and `%asi`. Dependencies/integration: opcode table and ASI/address parsing for twinword ops. Risks/study notes: small but ABI-level load/store extension coverage.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/ldtxa.s`
Purpose: positive test of `ldtxa` across many TWINX ASI names. Important symbols/config: `#ASI_TWINX_*` constants in both base-only and base+index forms. Dependencies/integration: symbolic ASI table correctness and instruction acceptance. Risks/study notes: mostly an enumeration harness.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/ldx_efsr.s`
Purpose: single-instruction test for loading `%efsr`. Important symbols/config: `ldx [%g3], %efsr`. Dependencies/integration: special-register routing for extended FSR with 64-bit load. Risks/study notes: minimal smoke test.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/ldx_stx.s`
Purpose: positive coverage for 64-bit generic loads/stores and ASI variant. Important symbols/config: `ldx`, `ldxa`, `stx`, `stxa`, and `ldx/stx` with `%fsr`. Dependencies/integration: 64-bit memory op parsing plus special `%fsr` acceptance. Risks/study notes: `%fsr` reuse in 64-bit forms can regress separately from GPR loads.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/leon.s`
Purpose: LEON-specific `pwr` syntax test. Important symbols/config: `pwr` with register, zero, and `-1` forms targeting `%psr`. Dependencies/integration: LEON extension opcode and immediate parsing. Risks/study notes: architecture gating likely matters even though the file is tiny.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/mcdper.s`
Purpose: tests reads and writes of `%mcdper`. Important symbols/config: `rd %mcdper` and both `wr reg,imm` / `wr reg,reg`. Dependencies/integration: ASR namespace and special-register operand handling. Risks/study notes: mirrors other special-register smoke tests.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/membar.s`
Purpose: tests `membar` immediate and symbolic mask syntax. Important symbols/config: numeric masks `0`, `127`, and ORed tokens like `#Sync|#MemIssue|...`. Dependencies/integration: parser must fold symbolic barrier masks correctly. Risks/study notes: symbolic mask grammar is the important coverage.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/mism-1.s`
Purpose: negative architecture-mismatch test starting from `-Av6`. Important symbols/config: expects mismatch errors for sparclite (`divscc`, `scan`), v9 (`movrz`), v9a (`shutdown`), v9b (`edge8n`), and v9e (`aes_kexpand0`). Dependencies/integration: ISA-version checking rather than opcode parsing alone. Risks/study notes: messages allow either generic mismatch text or architecture name.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/mism-2.s`
Purpose: continuation of mismatch testing starting from `-Av9b`. Important symbols/config: expects failures for v9d `addxc`, v9e crypto, v9v `fnumaddd`, and v9m `xmpmul`. Dependencies/integration: architecture progression logic above v9b. Risks/study notes: useful to catch wrong feature-to-ISA mapping.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/mwait.s`
Purpose: tests `%mwait` register writes plus `mwait` instruction forms. Important symbols/config: `wr ... %mwait`, `mwait %g1`, `mwait 0x3`. Dependencies/integration: special register plus standalone opcode parsing. Risks/study notes: immediate/register overloads are both covered.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/natural-32.s`
Purpose: tests “natural” register/instruction aliases in a 32-bit context. Important symbols/config: `%ncc`, `ldn/ldna/stn/stna`, `slln/srln/sran`, `casn/casna`, `clrn`. Dependencies/integration: assembler alias expansion for natural-width operations. Risks/study notes: paired with `natural.s`; differences likely come from test harness/target expectations elsewhere.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/natural.s`
Purpose: same natural-register coverage as `natural-32.s`. Important symbols/config: identical opcode set and `%ncc` branch form. Dependencies/integration: confirms alias handling in the generic/default case. Risks/study notes: likely intended for a different target matrix than the explicit 32-bit variant.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/on-diag.s`
Purpose: negative diagnostics for `onadd/onsub/onmul/ondiv`. Important symbols/config: invalid source/destination FP register selections (`%f1`, `%f17`, etc.). Dependencies/integration: even/double-register and operand-class checking for ON instructions. Risks/study notes: register numbering constraints are the central check.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/on.s`
Purpose: positive test for `onadd/onsub/onmul/ondiv`. Important symbols/config: legal `%f0/%f8/%f16/%f24/%f32` combinations. Dependencies/integration: opcode recognition and FP register constraints. Risks/study notes: complements `on-diag.s` closely.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/pause.s`
Purpose: tests `%pause` register writes and `pause` instruction immediates. Important symbols/config: `wr ... %pause`, `pause 8`, `pause 300`, `pause 0x234`. Dependencies/integration: special-register namespace and immediate operand parsing. Risks/study notes: includes larger immediates to pin accepted range.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/pc2210.s`
Purpose: relocation test for `%pc22` and `%pc10`. Important symbols/config: symbol `sym`, `sethi %pc22(sym)`, `or %pc10(sym)`. Dependencies/integration: emits SPARC PC-relative relocation pairs used in synthesized address materialization. Risks/study notes: relocation spelling and pairing are the key details.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/pcrel.s`
Purpose: SPARC data-relocation test for `%r_disp8/16/32`. Important symbols/config: labels `1`, `2`, `3`, `4`, global `foo`, and data entries mixing raw symbol arithmetic with relocation wrappers. Dependencies/integration: verifies relocation emission in `.word/.byte/.half` and alignment-sensitive data layout. Risks/study notes: juxtaposing raw expressions and `%r_disp*` forms makes comparison straightforward.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/pcrel64.s`
Purpose: 64-bit extension of `pcrel.s`. Important symbols/config: adds `.xword` plus `%r_disp64` cases alongside `%r_disp32/16/8`. Dependencies/integration: sparc64 relocation emission in both aligned and unaligned data contexts. Risks/study notes: mixed 32/64-bit relocations in one file help catch width-specific regressions.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/plt.s`
Purpose: PLT relocation coverage for 32-bit SPARC. Important symbols/config: `call foo`, `call bar + 4`, `%r_plt32(foo)`, `%r_plt32(bar + 4)`, plus `.uaword`. Dependencies/integration: tests both call-site relocations and explicit PLT reloc expressions in data. Risks/study notes: addends on PLT relocations are the interesting edge.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/plt64.s`
Purpose: 64-bit PLT relocation coverage. Important symbols/config: `%r_plt64`, `.xword`, `.uaxword`, and a remaining `%r_plt32(bar + 4)`. Dependencies/integration: checks 64-bit relocation emission and mixed-width support. Risks/study notes: the mixed 32/64-bit data forms are deliberate.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/pr19910-1.s`
Purpose: regression test that `U` integer suffixes are accepted in reloc expression operands. Important symbols/config: `%hi(0x4000U)` and `%lo` with parenthesized arithmetic. Dependencies/integration: expression lexer/parser must treat `U` as an unsigned literal suffix, not an error. Risks/study notes: comments explain the intended bug fix precisely.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/pr19910-2.s`
Purpose: companion negative test for mistyped `V` suffix. Important symbols/config: `%hi(0x4000V)` and `%lo((0x4000V + 0x4U))`. Dependencies/integration: ensures the parser still rejects invalid suffixes and reports a meaningful error. Risks/study notes: paired with the previous file to keep the acceptance boundary clear.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/pr20732.s`
Purpose: literal-suffix handling test for `set` with decimal constants. Important symbols/config: `1000000000`, `1000000000L`, `1000000000LL`. Dependencies/integration: expression parser should accept integer suffixes uniformly. Risks/study notes: simple regression guard.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/pr4587.s`
Purpose: crash/regression test ensuring illegal extra operand to `fcmps` yields an error instead of assembler faulting. Important symbols/config: function `main`, `zero` constant, and `fcmps %f0, %f0, %f0`. Dependencies/integration: operand-count validation for FP compare. Risks/study notes: comments document the historical crash mode.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/prefetch.s`
Purpose: positive coverage for `prefetch` and `prefetcha`. Important symbols/config: legal prefetch-function values `0..31` and symbolic hints `#n_reads`, `#one_read`, etc., plus ASI-tagged forms. Dependencies/integration: parser must accept both numeric and symbolic function selectors and ASI syntax. Risks/study notes: symbolic hint mapping is the interesting part.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/rdasr.s`
Purpose: tests `rd` from many ancillary state registers. Important symbols/config: `%pcr`, `%pic`, `%dcr`, `%gsr`, `%softint`, `%tick_cmpr`, `%sys_tick`, `%sys_tick_cmpr`, `%cfr`, `%entropy`. Dependencies/integration: ASR name table and architecture gating. Risks/study notes: broad namespace smoke test.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/rdhpr.s`
Purpose: tests `rdhpr` for hyperprivileged registers. Important symbols/config: `%hpstate`, `%htstate`, `%hintp`, `%htba`, `%hver`, `%hstick_*`, `%hmcdper`, `%hmcddfr`, `%hva_mask_nz`. Dependencies/integration: hyperprivileged register-name parsing. Risks/study notes: mostly namespace coverage.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/rdpr.s`
Purpose: tests `rdpr` for privileged register set. Important symbols/config: `%tpc/%tnpc/%tstate/%tt/%tick/%tba/%pstate/%tl/%pil/%cwp/.../%pmcdper`. Dependencies/integration: privileged register parser and architecture checks. Risks/study notes: wide coverage of privileged namespace.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/reloc64.s`
Purpose: extensive sparc64 relocation-expression coverage. Important symbols/config: `%uhi/%ulo`, `%hh/%hm/%lm/%lo`, `%h44/%m44/%l44`, `%hix/%lox`, `%h34/%l34` applied to constants, symbols, and symbol+constant expressions. Dependencies/integration: core relocation expression parser and emission for 64-bit address materialization sequences. Risks/study notes: this is a high-value ABI test because it mixes many relocation families and addended-symbol forms.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/rle.s`
Purpose: positive test for OSA2017 RLE instructions. Important symbols/config: `rle_burst` and `rle_length`. Dependencies/integration: opcode recognition for a small extension. Risks/study notes: minimal smoke coverage only.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/save-args.s`
Purpose: syntax test for `save` argument variants. Important symbols/config: bare `save`, canonical `save %sp, -96, %sp`, and reordered alias `save -96, %sp, %sp`. Dependencies/integration: synthetic-instruction normalization. Risks/study notes: catches alias parsing regressions.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/set64.s`
Purpose: broad test of sparc64 synthetic constant materialization (`set`, `setuw`, `setsw`, `setx`). Important symbols/config: many boundary constants, symbol operands, and comments about unsupported large base-10 literals. Dependencies/integration: synthetic instruction expander, sign/zero-extension policy, and relocation choice for 64-bit constants. Risks/study notes: very valuable for immediate splitting edge cases.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/sparc5vis4.s`
Purpose: positive corpus for SPARC5/VIS4 instructions. Important symbols/config: `subxc/subxccc`, many `fpadd*`, `fpsub*`, `fpcmp*`, `fpmax/min*`, and `faligndata`. Dependencies/integration: opcode table coverage for VIS4-era SIMD/FP extensions. Risks/study notes: mainly mnemonic/regclass smoke coverage.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/sparc6-diag.s`
Purpose: negative diagnostics for SPARC6 instructions. Important symbols/config: bad `dictunpack` immediate, invalid non-double FP regs in `dictunpack` and `fps*64x` ops. Dependencies/integration: immediate range and double-register alignment checks. Risks/study notes: tightly scoped operand-validator coverage.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/sparc6.s`
Purpose: positive coverage for SPARC6 instructions. Important symbols/config: `dictunpack`, `fpsll64x/fpsra64x/fpsrl64x`, byte-reversal ops, and `sha3`. Dependencies/integration: opcode recognition and proper double-FP register handling. Risks/study notes: complements the diag file directly.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/splet-2.s`
Purpose: positive syntax test for Sparclet coprocessor context registers. Important symbols/config: `cwrcxt` and `crdcxt` across `%ccsr/%ccfr/%cccrcr/%ccpr/%ccsr2/%cccrr/%ccrstr`. Dependencies/integration: coprocessor-register name parsing. Risks/study notes: narrow extension coverage.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/splet.s`
Purpose: large Sparclet extension corpus. Important symbols/config: ASR reads/writes, `scan`, `shuffle`, multiply-accumulate families, coprocessor ops (`cpush/cpull/crdcxt/cwrcxt`), and full `cb*` branch family. Dependencies/integration: broad coverage of Sparclet-only opcodes, aliases, immediates, and coprocessor register names. Risks/study notes: many comments encode semantic intent; it is both a syntax test and a dialect reference.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/synth.s`
Purpose: synthetic instruction alias test common to v8/v9. Important symbols/config: `not` and `neg` in two-operand and single-operand forms. Dependencies/integration: synthetic expander behavior. Risks/study notes: tiny but fundamental alias coverage.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/synth64.s`
Purpose: sparc64 synthetic instruction coverage. Important symbols/config: `iprefetch`, `signx`, `clruw`, `cas/casl/casx/casxl`, and `clrx` addressing variants. Dependencies/integration: tests 64-bit synthetic mnemonics and alias/address normalization. Risks/study notes: `clrx` permutations are useful for parser consistency.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/ticc-imm-reg.s`
Purpose: tests V8 `ta` alias semantics with register and immediate arithmetic. Important symbols/config: forms like `ta %o0`, `%o0 + %o2`, `%l0 + -10`, `127`, and `10 + %i0`. Dependencies/integration: synthetic trap-condition instruction parsing and expression folding. Risks/study notes: operator normalization is the key edge.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/unalign.s`
Purpose: unaligned relocation generation test. Important symbols/config: `.uaword`, `.uahalf`, and mixed-byte padding with symbols `fred/jim/baz/bar`. Dependencies/integration: object emission for relocations in unaligned data directives. Risks/study notes: ABI-facing and linker-sensitive.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/v8-movwr-imm.s`
Purpose: tests `mov` and `wr` aliases toward special registers using register and immediate operands. Important symbols/config: `%asr1/%y/%psr/%wim/%tbr` with `%l0`, `%g0`, `0`, and `-1`. Dependencies/integration: alias expansion and operand-order normalization. Risks/study notes: important for compatibility with manual-specified V8 aliases.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/v8branch.s`
Purpose: tests automatic nop insertion around FP compare/branch hazards. Important symbols/config: sequence `fcmps` followed by `fbe`, with comments about inserted `nop`. Dependencies/integration: scheduler/hazard handling in assembler output rather than raw parsing. Risks/study notes: semantic code-generation behavior, not just syntax, is under test.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/v8plus.s`
Purpose: minimal syntax test for `return %i7+8`. Important symbols/config: single synthetic `return`. Dependencies/integration: alias expansion for V8plus. Risks/study notes: tiny smoke test.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/v9branch1.s`
Purpose: acceptance test for maximum legal v9 branch distances. Important symbols/config: `brz,pt` and `bne,pt` with `.skip` padding up to limit-minus-padding in both forward and backward directions. Dependencies/integration: relocation range calculation for v9 branch encodings. Risks/study notes: boundary math is deliberate; off-by-one bugs show up here.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/v9branch2.s`
Purpose: overflow-diagnostic setup for `brz,pt` forward distance. Important symbols/config: `.skip (128 * 1024 - 12)` around label `1`. Dependencies/integration: branch range checker should reject a just-too-large displacement. Risks/study notes: paired with `v9branch1.s` for limit comparison.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/v9branch3.s`
Purpose: overflow-diagnostic setup for `brz,pt` backward distance. Important symbols/config: label `1`, `.skip (128 * 1024)`, then backward branch. Dependencies/integration: backward range checking. Risks/study notes: another off-by-one boundary test.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/v9branch4.s`
Purpose: overflow-diagnostic setup for `bne,pt` forward distance. Important symbols/config: `.skip (1024 * 1024 - 12)`. Dependencies/integration: larger-condition-branch range enforcement. Risks/study notes: complements `v9branch1.s` for the longer-range branch class.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/v9branch5.s`
Purpose: overflow-diagnostic setup for `bne,pt` backward distance. Important symbols/config: label `1`, `.skip (1024 * 1024)`, backward branch. Dependencies/integration: reverse-direction range logic. Risks/study notes: boundary-focused.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/vxworks-pic.s`
Purpose: PIC relocation syntax test for VxWorks GOT symbols. Important symbols/config: `__GOTT_BASE__`, `__GOTT_INDEX__`, `__GOT_BASE__` in both load and `sethi/or` forms. Dependencies/integration: platform-specific relocation/symbol-name handling. Risks/study notes: target-ABI compatibility rather than generic SPARC syntax.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/window.s`
Purpose: positive coverage for window-management instructions. Important symbols/config: `saved`, `restored`, `allclean`, `otherw`, `normalw`, `invalw`. Dependencies/integration: opcode recognition for register-window control instructions. Risks/study notes: minimal extension smoke test.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/wrasr.s`
Purpose: broad write-side special-register test for `wr`. Important symbols/config: many targets including `%pcr/%pic/%dcr/%gsr/%softint* /%tick_cmpr/%sys_tick/%cfr/%pause/%mwait` with reg-reg, reg-imm, and imm-reg forms. Dependencies/integration: special-register namespace, overloaded `wr` syntaxes, and architecture gating. Risks/study notes: very good breadth for ASR write parsing.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/wrhpr.s`
Purpose: broad hyperprivileged write test for `wrhpr`. Important symbols/config: many `%h*` targets and forms with omitted middle operand, immediate, and register variants. Dependencies/integration: parser support for all `wrhpr` operand shapes and register names. Risks/study notes: namespace breadth is the main value.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/wrpr.s`
Purpose: broad privileged-register write test for `wrpr`. Important symbols/config: full `%tpc`..`%ver`/`%pmcdper` matrix with 1-, 2-, and 3-operand syntactic variants. Dependencies/integration: privileged register table and `wrpr` syntax normalization. Risks/study notes: extremely broad parser smoke coverage.

## `sources/binutils-gdb/gas/testsuite/gas/sparc/xcrypto.s`
Purpose: positive coverage for OSA2015 extended crypto instructions. Important symbols/config: `xmpmul`, `xmontmul`, `xmontsqr` over immediate range 0..31. Dependencies/integration: opcode recognition and immediate range handling for xcrypto family. Risks/study notes: completeness across the selector range is the point.

## `sources/binutils-gdb/gas/testsuite/gas/symver/symver0.s`
Purpose: symbol-versioning directive test for plain `@version1`. Important symbols/config: repeated `.symver bar,bar@version1`, object `foo1`, relocation `.long foo`, later `.symver foo,foo@version1`. Dependencies/integration: `.symver` directive semantics and interaction with symbol references/size. Risks/study notes: duplicate directives likely check idempotence.

## `sources/binutils-gdb/gas/testsuite/gas/symver/symver1.s`
Purpose: `.symver` coverage for triple-`@` and default-version forms. Important symbols/config: `.symver bar,bar@@@version1`, `foo@@@version1`, `foo1@@@version1`, `foo2@@version1`. Dependencies/integration: parser must distinguish hidden/default-version spellings and attach them to symbols correctly. Risks/study notes: dense directive matrix for version syntax edge cases.

## `sources/binutils-gdb/gas/testsuite/gas/symver/symver10.s`
Purpose: tests `.symver ... ,remove` on a global object plus coexistence with a non-default version. Important symbols/config: `foo`, `foo@@version2,remove`, `foo@version1`. Dependencies/integration: version-node creation and symbol removal semantics. Risks/study notes: ABI-visible; removal behavior is easy to regress.

## `sources/binutils-gdb/gas/testsuite/gas/symver/symver11.s`
Purpose: weak-symbol variant of the previous remove test, plus data reference through `.dc.a foo`. Important symbols/config: `.weak foo`, `.symver ... remove`, `.balign 8`, `.dc.a foo`. Dependencies/integration: versioning must coexist with weak binding and data relocation emission. Risks/study notes: reference emission after removal is the interesting edge.

## `sources/binutils-gdb/gas/testsuite/gas/symver/symver12.s`
Purpose: tests ordering of `.symver` directives before the symbol definition. Important symbols/config: `foo@@VERS_2`, `foo@VERS_1`, `foo@VERS_2`, then global function `foo`. Dependencies/integration: deferred symbol-version attachment and default/non-default coexistence. Risks/study notes: order sensitivity is the key behavior under test.

## `sources/binutils-gdb/gas/testsuite/gas/symver/symver13.s`
Purpose: tests `.symver` directives after definition, combined with `.hidden foo`. Important symbols/config: `foo@VERS_2`, `foo@@VERS_2`, `foo@VERS_1`, `.hidden`. Dependencies/integration: versioning must interact correctly with visibility changes. Risks/study notes: another ordering/attribute-combination regression guard.

## `sources/binutils-gdb/gas/testsuite/gas/symver/symver14.s`
Purpose: negative/edge test for multiple triple-`@` version assignments on one symbol. Important symbols/config: global `foo` with `.symver foo,foo@@@version1` and `.symver foo,foo@@@version2`. Dependencies/integration: conflict handling in version alias generation. Risks/study notes: ambiguous defaults are the core issue.

## `sources/binutils-gdb/gas/testsuite/gas/symver/symver15.s`
Purpose: simple multi-version alias test with two non-default versions for `foo`. Important symbols/config: `.symver foo,foo@version1` and `.symver foo,foo@version2`. Dependencies/integration: multiple version aliases on an undefined/base symbol. Risks/study notes: likely checks that GAS records both without needing a concrete definition here.

## `sources/binutils-gdb/gas/testsuite/gas/symver/symver16.s`
Purpose: versioning-with-remove test for both global and undefined symbols plus address constants. Important symbols/config: defined object `foo`, undefined/global `bar`, both versioned with `remove`, and `.dc.a foo/.dc.a bar`. Dependencies/integration: relocation generation to removed-version symbols and mixed definition states. Risks/study notes: unusually rich edge-case mix.

## `sources/binutils-gdb/gas/testsuite/gas/symver/symver17.s`
Purpose: mixed triple-`@` and single-`@` version alias test without a definition. Important symbols/config: `.symver foo,foo@@@version1` and `.symver foo,foo@version2`. Dependencies/integration: directive parser and version-alias bookkeeping for undefined symbols. Risks/study notes: compact ambiguous-state test.

## `sources/binutils-gdb/gas/testsuite/gas/symver/symver2.s`
Purpose: default-version alias test on referenced symbol `foo`. Important symbols/config: object `foo1`, `.long foo`, `.symver foo,foo@@version1`. Dependencies/integration: verifies `.symver` after a relocation reference still versions the symbol correctly. Risks/study notes: simpler baseline than later symver cases.

## `sources/binutils-gdb/gas/testsuite/gas/symver/symver3.s`
Purpose: degenerate `.symver foo,foo` test. Important symbols/config: object `foo1`, `.long foo`, identity `.symver`. Dependencies/integration: parser acceptance/normalization of a no-op-looking symver directive. Risks/study notes: useful to define behavior on odd but parseable input.

## `sources/binutils-gdb/gas/testsuite/gas/symver/symver4.s`
Purpose: malformed/edge `.symver` spelling with trailing `@`. Important symbols/config: `.symver foo,foo@`. Dependencies/integration: directive parser and diagnostic path. Risks/study notes: likely negative behavior test via expected outputs elsewhere.

## `sources/binutils-gdb/gas/testsuite/gas/symver/symver5.s`
Purpose: malformed/edge `.symver` spelling with `@@@` and no version name. Important symbols/config: `.symver foo,foo@@@`. Dependencies/integration: parser validation. Risks/study notes: tiny but important directive-syntax edge.

## `sources/binutils-gdb/gas/testsuite/gas/symver/symver6.s`
Purpose: version-alias test where `foo1` is aliased to both default and non-default versioned names of `foo`. Important symbols/config: `.symver foo1,foo@@version1` and `.symver foo1,foo@version1`. Dependencies/integration: aliasing one base symbol to versioned names of another. Risks/study notes: conflict/default handling is the interesting behavior.

## `sources/binutils-gdb/gas/testsuite/gas/symver/symver7.s`
Purpose: visibility-attribute test on versioned symbols. Important symbols/config: `foo@@version2,local` and `foo@version1,hidden` on a defined global object. Dependencies/integration: `.symver` attribute modifiers (`local`, `hidden`). Risks/study notes: visibility layering with default version selection is subtle.

## `sources/binutils-gdb/gas/testsuite/gas/symver/symver8.s`
Purpose: inverse visibility combination of `symver7.s`. Important symbols/config: `foo@@version2,hidden` and `foo@version1,local`. Dependencies/integration: same attribute paths with roles swapped. Risks/study notes: paired file ensures symmetry.

## `sources/binutils-gdb/gas/testsuite/gas/symver/symver9.s`
Purpose: tests `remove` on non-default version while keeping a default version. Important symbols/config: `foo@@version2` and `foo@version1,remove`. Dependencies/integration: version pruning semantics. Risks/study notes: default/non-default interplay is the key check.

## `sources/binutils-gdb/gas/testsuite/gas/tic4x/addressing.s`
Purpose: manual catalog of TI C3x/C4x addressing modes, register classes, conditions, and syntax variants. Important symbols/config: labeled sections by operand type (`Type_BI`, `Type_ind`, etc.), `.ifdef TEST_C4X`, extensive examples for indirect/direct/register/immediate/circular/bit-reversed addressing. Dependencies/integration: tightly coupled to the operand classes documented in `opclasses.h` and the TIC4X opcode tables. Risks/study notes: this is a high-value readable reference for how GAS maps TI dialect syntax to operand classes.

## `sources/binutils-gdb/gas/testsuite/gas/tic4x/allopcodes.S`
Purpose: generated macro-driven exhaustive opcode/operand-permutation test for TIC3x/TIC4x. Important symbols/config: includes `opclasses.h`, uses many `*_CLASS` macros under feature flags like `TEST_C3X/TEST_C4X/TEST_ENH/TEST_IDLE2/TEST_LPWR`. Dependencies/integration: depends directly on the macro taxonomy in `opclasses.h` and acts as a broad assembler smoke suite. Risks/study notes: rebuild process is noted in comments; failures often indicate macro or opcode-table drift rather than a hand-coded test bug.

## `sources/binutils-gdb/gas/testsuite/gas/tic4x/data.s`
Purpose: directive/data-emission syntax test for TIC4x. Important symbols/config: `.byte/.hword/.int/.long/.word/.string/.ascii/.asciz/.block/.space/.align` with TI-style literals like `0FFFFABCDH` and character arithmetic. Dependencies/integration: expression parser and data directive emitters, including mixed string/numeric arguments. Risks/study notes: helpful for TI-syntax literal handling, not instruction semantics.

## `sources/binutils-gdb/gas/testsuite/gas/tic4x/float.s`
Purpose: tests TIC4x floating literal syntax in instructions and data directives. Important symbols/config: `ldf` with GAS `0e...` and TI `0.5` styles, plus `.float/.single/.double/.ldouble/.ieee`. Dependencies/integration: numeric lexer/parser and floating constant encoding across several directives. Risks/study notes: includes odd forms like `0e-1.0e25`; good lexer stress.

## `sources/binutils-gdb/gas/testsuite/gas/tic4x/opclasses.h`
Purpose: macro library and operand-class specification used to generate TIC4x opcode tests. Important symbols/config: detailed comment table mapping symbolic operand classes to bit fields, then many macros (`A_CLASS`, `SC_CLASS`, `M_CLASS`, etc.) that emit representative instruction permutations under feature flags. Dependencies/integration: central dependency for `allopcodes.S`; effectively documents the assembler’s TIC operand taxonomy and parallel-instruction forms. Risks/study notes: dense and declarative; changes here can invalidate many generated expectations, so it is a key study file for understanding TIC4x test generation.
