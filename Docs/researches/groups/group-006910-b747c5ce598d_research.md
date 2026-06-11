## `sources/llvm-project/llvm/test/MC/ARM/thumb-mov.s`
Purpose: exercises Thumb `mov`/`movs` parsing, aliasing, and encoding around `sp`/`pc`, including ARMv7 vs ARMv8 differences and the `movs pc, lr` alias to `subs pc, lr, #0` or `eret`. Key coverage is split by `thumbv7`/`thumbv8` RUN lines and `CHECK-V7`/`CHECK-V8` prefixes. Integration role is MC assembler diagnostics plus encoder selection (`tMOVr`, `t2MOVr`); risk is high brittleness because stdout/stderr ordering and near-miss diagnostic text are asserted exactly.

## `sources/llvm-project/llvm/test/MC/ARM/thumb-movwt-reloc.s`
Purpose: verifies `movw`/`movt` with `:lower16:` and `:upper16:` on Thumbv8-M Base emit both preserved assembly syntax and correct relocations. Important symbols are `function`, `external`, and `test`; relocation checks assert `R_ARM_THM_MOVW_ABS_NC` and `R_ARM_THM_MOVT_ABS`. Study note: this is primarily a relocation contract test between `llvm-mc` and `llvm-readobj`, not an encoding range test.

## `sources/llvm-project/llvm/test/MC/ARM/thumb-neon-crypto.s`
Purpose: checks Thumbv8 + `+neon,+crypto` encodings for AES, SHA1/SHA256, and polynomial multiply instructions. Important symbols are the instruction mnemonics themselves (`aesd`, `sha1c`, `vmull.p64`) and the required feature gate in the RUN line. Integration role is encoder coverage for ARM crypto NEON forms; risk is feature-coupling, since disabling either `+neon` or `+crypto` would invalidate most of the file.

## `sources/llvm-project/llvm/test/MC/ARM/thumb-neon-v8.s`
Purpose: validates Thumbv8 NEON encodings for ARMv8 floating-point min/max, rounding, and conversion instructions plus alias spellings like `vrint*.f32.f32`. Important coverage includes scalar/vector `d` and `q` register forms and round-to-integer variants (`vrintn/x/a/z/m/p`). Study note: the file is mostly about parser normalization and exact opcode bytes, not diagnostics.

## `sources/llvm-project/llvm/test/MC/ARM/thumb-not-mclass.s`
Purpose: ensures ARM M-profile targets reject Thumb instructions not valid on M-class, specifically immediate `blx` and `setend`. Dependencies are `llvm-mc` with `thumbv7m-apple-darwin` and `thumbv6m`, and `FileCheck` against stderr. Risk: intentionally generic diagnostics (`instruction requires: !armv*m`, `invalid instruction`) mean this guards policy more than detailed matcher behavior.

## `sources/llvm-project/llvm/test/MC/ARM/thumb-only-conditionals.s`
Purpose: checks conditionally executed Thumb instructions that only make sense inside IT blocks, including barriers and coprocessor instructions. Important configuration is `thumbv7-apple-ios`, and key symbols are IT masks (`itte`, `itet`, `itt`) paired with conditional mnemonics like `dmbeq`, `cdpgt`, `mcrrle`. Study note: it verifies that assembler canonicalizes barrier immediates to names like `ish`, `nsh`, and `sy`.

## `sources/llvm-project/llvm/test/MC/ARM/thumb-shift-encoding.s`
Purpose: stress-tests `printT2SOOperand()` formatting and encoding for shifted-register operands in Thumb2 ALU instructions. Only `sbc.w` and `and.w` are instantiated here, but the header comment ties the operand printer to many other opcodes. Risk: this is a narrow formatting/encoding regression test; any refactor of operand pretty-printing or shift canonicalization can break the exact expected assembly text.

## `sources/llvm-project/llvm/test/MC/ARM/thumb-st_other.s`
Purpose: proves Thumb functions do not use ELF `st_other` bits to encode Thumb state. The single symbol `main` is emitted with `.thumb_func`, and `llvm-readobj --symbols` must report `Other: 0`. Integration role is ELF symbol-table ABI validation rather than instruction encoding.

## `sources/llvm-project/llvm/test/MC/ARM/thumb-state-on-hidden-func.s`
Purpose: verifies symbol Thumb/ARM state comes from definition/type context, not from a later `.hidden` directive. Important symbols are `hidden_arm_func`, `thumb_symbol_before_type`, and `thumb_symbol_after_type`, with symbol values showing low-bit clear/set expectations. Risk: this is subtle symbol-table behavior; changes in when MC marks a symbol as Thumb can regress hidden/local symbols without affecting code bytes.

## `sources/llvm-project/llvm/test/MC/ARM/thumb-types.s`
Purpose: checks ELF symbol typing and generated mapping symbols (`$t`, `$d`, `$a`) across `.thumb`, `.arm`, `.data`, and `.tdata`. Important symbols include `implicit_function`, `implicit_data`, `arm_function`, `explicit_function`, `indirect_function`, and TLS object `tls`. Study note: this file is useful for understanding how MC infers section-local mapping symbols and function low bits from mode and `.type`.

## `sources/llvm-project/llvm/test/MC/ARM/thumb.s`
Purpose: baseline Thumbv6 Darwin encoding test for common instructions and aliases, including `trap`, `bkpt`, `nop`, `blx`, and `mov r0, pc`. Dependencies are just `llvm-mc -show-encoding` and `FileCheck`. Integration role is smoke coverage for core Thumb1 encoder paths; risk is low but the `nop` alias intentionally checks the canonical printed form `mov r8, r8`.

## `sources/llvm-project/llvm/test/MC/ARM/thumb1-branch-reloc.s`
Purpose: verifies relocation kinds for Thumb1 conditional and unconditional branches to externals and same-section globals. Important relocations are `R_ARM_THM_JUMP11` and `R_ARM_THM_JUMP8`, and the `.text.insection` case checks only the global target needs relocation. Study note: this distinguishes relocation emission from branch encoding width.

## `sources/llvm-project/llvm/test/MC/ARM/thumb1-relax-8m-baseline.s`
Purpose: checks that a far Thumb1 `b` on `thumbv6m` errors as out-of-range, but `thumbv8m.base` accepts it because branch relaxation is available. The file’s only real symbol is `Lfar2`, separated by `.space 2050`. Integration role is assembler relaxation policy by architecture level; risk is target-specific behavior drift.

## `sources/llvm-project/llvm/test/MC/ARM/thumb1-relax-adr.s`
Purpose: ensures Mach-O Thumb1 `adr` needing relocation is rejected as `unsupported relocation type`. Important symbol pair is `_func1` and referenced `_func2`, with line-number-based diagnostic matching. Study note: this is format-specific, not a generic Thumb1 range test.

## `sources/llvm-project/llvm/test/MC/ARM/thumb1-relax-bcc.s`
Purpose: covers conditional Thumb1 branch relaxation on Mach-O vs ELF. Mach-O must reject the relocation, while ELF upgrades to `bne.w` and emits `R_ARM_THM_JUMP19`. Risk: this depends on object-format-specific relocation capabilities and exact disassembly text from `llvm-objdump`.

## `sources/llvm-project/llvm/test/MC/ARM/thumb1-relax-br.s`
Purpose: similar to the previous file but for unconditional `b`. Mach-O lacks a representable Thumb1 relocation and must reject, while Mach-O/ELF after relaxation use wide `b.w` with `ARM_THUMB_RELOC_BR22` or `R_ARM_THM_JUMP24`. Study note: the inline FIXME shows ELF support was considered separately from Mach-O limitations.

## `sources/llvm-project/llvm/test/MC/ARM/thumb1-relax-ldrlit.s`
Purpose: confirms literal `ldr r0, _func2` requiring relocation is unsupported for Mach-O Thumb1. Integration role is negative coverage for relocation creation, not literal pool encoding itself. Risk is minimal but diagnostic wording is exact.

## `sources/llvm-project/llvm/test/MC/ARM/thumb1-relax.s`
Purpose: collects multiple Thumb1 fixup range/alignment failure cases for `ldr`, `b`, `bne`, and `adr`. Key symbols are `Lhere`, `Lmisaligned`, `Lfar1`, and `Lfar2`, with `.space` and `.balign` crafting both out-of-range and misaligned PC-relative offsets. Study note: this is a good map of Thumb1 immediate-addressing constraints enforced at assembly time.

## `sources/llvm-project/llvm/test/MC/ARM/thumb2-b.w-encodingT4.s`
Purpose: regression test for Thumb2 `b.w` T4 encoding on a large positive offset. Important setup is `.thumb_func _foo` plus `.space 0x37c6` to put `_foo` at the right origin before assembling `b.w 0x3680c`. Integration role is exact immediate-bit placement in the encoder.

## `sources/llvm-project/llvm/test/MC/ARM/thumb2-b.w-target.s`
Purpose: checks `b.w` target expressions involving labels, forward references, and a `0x1000000` additive term. Important symbols are `start`, `1`, and `2`, and the test asserts final resolved immediates in disassembly. Risk: expression folding around local labels and current-location arithmetic is easy to regress.

## `sources/llvm-project/llvm/test/MC/ARM/thumb2-beq-fixup.s`
Purpose: verifies `beq.w` relocations against ARM- and Thumb-state function symbols, internal and global. Important symbols are `thumb_caller`, `internal_arm_fn`, `global_arm_fn`, `internal_thumb_fn`, and `global_thumb_fn`; only three relocations remain because the internal Thumb target can be resolved locally. Study note: this is about fixup kind stability (`R_ARM_THM_JUMP19`) across target-state combinations.

## `sources/llvm-project/llvm/test/MC/ARM/thumb2-branch-ranges.s`
Purpose: exercises out-of-range diagnostics for Thumb2 unconditional and conditional branches, while distinguishing cases that remain relocatable when the target is an ARM function. Important thresholds are documented in comments: about ±16MB for `b.w` and ±1MB for `beq.w`. Risk: highly sensitive to whether MC decides to resolve locally or defer to relocation.

## `sources/llvm-project/llvm/test/MC/ARM/thumb2-branches.s`
Purpose: comprehensive Thumb2 branch encoding matrix for narrow/wide suffixes, auto-width selection, IT-block context, conditional/unconditional forms, and alignment rules for ARM-mode targets. Important symbols are mostly immediates; the `blne.w` in an IT block and repeated sections emphasize parser/encoder normalization. Study note: this is one of the core behavioral specs for Thumb2 branch width and predication interactions.

## `sources/llvm-project/llvm/test/MC/ARM/thumb2-bxj-v8.s`
Purpose: checks ARMv8-A Thumb availability of `bxj sp`, and that earlier profiles either reject the instruction or specifically diagnose `sp` as unpredictable. Dependencies are multiple triples with `UNDEF` and `ARM_MODE` prefixes. Risk: mixes feature gating and operand-validity diagnostics, so matcher priority matters.

## `sources/llvm-project/llvm/test/MC/ARM/thumb2-bxj.s`
Purpose: baseline positive/negative test for `bxj r2`: valid on v6T2/v7A/v7R/v8A, invalid on v7M. Integration role is pure feature-gate coverage for a single opcode. Study note: useful paired with the v8-specific `sp` case above.

## `sources/llvm-project/llvm/test/MC/ARM/thumb2-cbn-to-next-inst.s`
Purpose: verifies `cbz`/`cbnz` targeting the immediately following instruction are rewritten to `nop` when the encoding cannot represent zero-distance branches. Important labels are `start`, `L1`–`L4`, and the disassembly asserts both rewritten NOPs and valid nearby branches. Risk: relaxation/canonicalization bugs here affect control-flow semantics subtly.

## `sources/llvm-project/llvm/test/MC/ARM/thumb2-diagnostics.s`
Purpose: large negative test suite for Thumb2 parser and matcher diagnostics: malformed IT blocks, coprocessor immediate ranges, branch ranges, `movw/movt` operand rules, invalid `pc`/`sp` usage, ARM-only instructions, and more. Important configuration is dual `thumbv7`/`thumbv8` runs to compare near-miss messages. Study note: this file is diagnostic-contract heavy, so even benign matcher reordering can break it.

## `sources/llvm-project/llvm/test/MC/ARM/thumb2-dsp-diag.s`
Purpose: validates DSP instruction gating on `thumbv7em` and rejects them on `thumbv7m`, while also checking a rotate form (`sxtb16 ... ror #8`) that is valid only with DSP support. Key mnemonics are `sxtab`, `sxtah`, `uxtab16`, `uxtb16`. Integration role is feature predicate enforcement plus encoding on the DSP-enabled profile.

## `sources/llvm-project/llvm/test/MC/ARM/thumb2-exception-return-mclass.s`
Purpose: ensures exception-return style instructions (`srsdb`, `rfeia`, `subs pc, lr, #42`) are rejected on M-class Thumb targets. The test is small but ABI-relevant because these instructions intersect exception semantics. Study note: it guards architecture-profile exclusions, not encoding bytes.

## `sources/llvm-project/llvm/test/MC/ARM/thumb2-ldr.w-str.w.s`
Purpose: exhaustive validation of Thumb2 pre/post-indexed `ldr/str` forms, covering invalid operands, `.w` suffix equivalence, condition codes, `sp`/`pc` cases, and immediate ranges. Important themes are writeback hazards (`Rt == Rn`), allowed offset range `[-255,255]`, and exact encoding parity between suffixed/unsuffixed spellings. Risk: large diagnostic surface and some `TODO` comments indicate intentional divergence from GAS warnings.

## `sources/llvm-project/llvm/test/MC/ARM/thumb2-ldrb-ldrh.s`
Purpose: negative test for Thumb2 byte/halfword loads to `pc`, which are reserved for preload hints or otherwise invalid. Coverage spans `ldrb`, `ldrsb`, `ldrh`, and `ldrsh`, with immediate, negative, and `pc`-relative addressing. Study note: diagnostics are intentionally loose here; the file just checks that assembly fails.

## `sources/llvm-project/llvm/test/MC/ARM/thumb2-ldrd-strd-post-imm8s4-invalid.s`
Purpose: rejects post-indexed `ldrd/strd` offsets that are not scaled-by-4 values in Thumbv8. Important examples are `#2` and `#-2`, both invalid. Integration role is operand-shape enforcement for doubleword memory ops.

## `sources/llvm-project/llvm/test/MC/ARM/thumb2-ldrd.s`
Purpose: regression test that `ldrd` destination registers must differ. The same error is asserted across plain, post-indexed, and writeback forms. Risk: easy matcher regression because all forms share the same semantic check.

## `sources/llvm-project/llvm/test/MC/ARM/thumb2-ldrexd-strexd.s`
Purpose: checks encoding of Thumb `ldrexd`/`strexd` on A/R profiles and their rejection on v7M. Important dependencies are multiple architecture triples and the `!armv*m` predicate. Study note: this is one of several files distinguishing M-profile from A/R exclusives.

## `sources/llvm-project/llvm/test/MC/ARM/thumb2-mclass.s`
Purpose: encodes M-profile `mrs`/`msr` system register forms for v6M and v7M, including naming differences like `apsr_nzcvq` only appearing on v7M checks. Important registers include `apsr`, `xpsr`, `msp`, `psp`, `primask`, and `control`. Risk: parser aliases are profile-dependent, so canonical spelling expectations matter.

## `sources/llvm-project/llvm/test/MC/ARM/thumb2-pldw.s`
Purpose: single-instruction encoding test for `pldw [r0, #257]` with `+mp`. Integration role is lightweight coverage that Thumb-side prefetch write intent parses and encodes once enabled. Study note: very narrow feature probe.

## `sources/llvm-project/llvm/test/MC/ARM/thumb2-strd.s`
Purpose: rejects `strd` when a data register operand is `sp`, which is outside the allowed register class. All three addressing forms are tested. Integration role is operand-class validation for Thumb doubleword stores.

## `sources/llvm-project/llvm/test/MC/ARM/thumb2be-b.w-encoding.s`
Purpose: checks endian-sensitive byte layout for `b.w` fixups under little-endian `thumbv7` and big-endian `thumbebv7`. Important artifact is the same `fixup_t2_uncondbranch` with different emitted byte order. Study note: this is binary-tooling relevant because fixup placement must match endianness.

## `sources/llvm-project/llvm/test/MC/ARM/thumb2be-beq.w-encoding.s`
Purpose: big-/little-endian comparison for conditional branch fixup layout (`fixup_t2_condbranch`). It is the conditional counterpart to the prior `b.w` test. Risk: byte-order regressions here may not show up in textual assembly, only in object bytes.

## `sources/llvm-project/llvm/test/MC/ARM/thumb2be-movt-encoding.s`
Purpose: validates endian-dependent emitted bytes and fixup placement for `movt r9, :upper16:(_bar)`. Important relocation/fixup kind is `fixup_t2_movt_hi16`. Integration role is relocation ABI correctness for big-endian Thumb object emission.

## `sources/llvm-project/llvm/test/MC/ARM/thumb2be-movw-encoding.s`
Purpose: same as above, but for `movw` and `fixup_t2_movw_lo16`. Study note: together with the `movt` file, this documents how halfword-immediate relocations are byte-swapped in BE Thumb code.

## `sources/llvm-project/llvm/test/MC/ARM/thumb_func-implies-thumb.s`
Purpose: tests directive semantics of `.thumb_func`, specifically when it switches mode implicitly and when the labeled form does not. Important symbols are `foo`, `bar`, and `baz`; the third case proves instructions emitted after plain `.thumb_func` are assembled in Thumb before the eventual label. Risk: this is parser/directive-state behavior, not symbol-table-only behavior.

## `sources/llvm-project/llvm/test/MC/ARM/thumb_rewrites.s`
Purpose: checks Thumb canonical rewrites and aliases for arithmetic/logical instructions, often collapsing three-operand forms into architectural two-operand Thumb spellings. Key examples are `add`, `adds`, `subs`, `ands`, `eors`, `rors`, and `sp` special cases. Study note: useful for understanding how the assembler normalizes user syntax to encodable Thumb1 forms.

## `sources/llvm-project/llvm/test/MC/ARM/thumb_set-diagnostics.s`
Purpose: negative tests for `.thumb_set` syntax, redefinition rules, and cyclic symbol dependencies. The split-file setup creates three independent source snippets (`a.s`, `redef.s`, `cycle.s`) to isolate parser errors and symbol-resolution errors. Risk: diagnostic column positions and multi-note chains are asserted precisely.

## `sources/llvm-project/llvm/test/MC/ARM/thumb_set.s`
Purpose: positive `.thumb_set` coverage across ARM and Thumb function aliases, absolute expressions, undefined/data aliases, and symbol-table low-bit semantics. Important symbols include `arm_func`, `thumb_func`, `alias_*`, `seedless`, `eggsalad`, `faceless`, `alpha`, and `beta`. Integration role is ELF symbol emission plus asm-printer round-tripping of `.thumb_set`.

## `sources/llvm-project/llvm/test/MC/ARM/thumbv7em.s`
Purpose: validates v7E-M-only `msr` operands with `_g` and `_nzcvqg` flag subsets, and rejects them on plain v7M. Important configuration is `thumbv7em` positive vs `thumbv7m` negative. Study note: the file isolates architectural expansion of APSR-related operand names.

## `sources/llvm-project/llvm/test/MC/ARM/thumbv7m.s`
Purpose: checks v7M-only `mrs`/`msr` system registers `basepri`, `basepri_max`, and `faultmask`, while ensuring v6 targets reject them. Integration role is profile-gated system-register parsing. Risk: low, but names and exact instruction validity are architecture-sensitive.

## `sources/llvm-project/llvm/test/MC/ARM/thumbv8.1m-vmrs-vmsr.s`
Purpose: encodes new ARMv8.1-M `vmrs`/`vmsr` system registers spanning FP status (`fpscr_nzcvqc`), security-extension registers (`fpcxtns`, `fpcxts`), and MVE registers (`vpr`, `p0`) under different feature combinations. Important dependencies are `+8msecext`, `+mve`, and `+vfp2` toggles. Study note: this file is a dense feature-matrix contract for matcher predicates.

## `sources/llvm-project/llvm/test/MC/ARM/thumbv8.1m.s`
Purpose: huge ARMv8.1-M coverage file for low-overhead loop instructions (`bf`, `bfl`, `bfcsel`, `wls`, `dls`, `le`), FP16 `vmov.f16`, and conditional select family (`csel`, `csinc`, `csinv`, `csneg`) plus diagnostics. Important feature switches are default v8.1-M, `+fp-armv8d16sp,+fullfp16`, and `-lob`. Risk: very high; this file binds exact encoding tables, operand rules, and feature diagnostics for many new instructions.

## `sources/llvm-project/llvm/test/MC/ARM/thumbv8m.s`
Purpose: broad Thumbv8-M baseline/mainline coverage for Thumb2 availability, DSP gating, barriers, branches, divide, exclusives, acquire/release, security-extension instructions, lazy VFP load/store multiple, and new non-secure system registers. Important configuration is comparison across `thumbv8m.base`, `thumbv8m.main`, and `thumbv8m.main +dsp`. Study note: this is effectively a spec matrix for v8-M profile deltas.

## `sources/llvm-project/llvm/test/MC/ARM/tls-directives.s`
Purpose: validates Mach-O TLS section directives and indirect-symbol plumbing for thread-local data, vars, bss, and pointers. Important sections are `__thread_data`, `__thread_vars`, `__thread_bss`, and `__thread_ptr`, with symbols `_b`, `_c`, and indirect symbol `_a`. Integration role is object-format section typing rather than instruction assembly.

## `sources/llvm-project/llvm/test/MC/ARM/udf-arm-diagnostics.s`
Purpose: negative ARM-mode tests for `udf`, rejecting predicated form `udfpl` and out-of-range immediate `#65536`. Integration role is parser diagnostic coverage for undefined-instruction trap encoding. Study note: the predication rule is shared conceptually with Thumb variants but diagnostics differ by mode.

## `sources/llvm-project/llvm/test/MC/ARM/udf-arm.s`
Purpose: baseline ARM encoding test for `udf #0`. It is a one-instruction confirmation of correct ARM-mode bytes. Risk is minimal.

## `sources/llvm-project/llvm/test/MC/ARM/udf-thumb-2-diagnostics.s`
Purpose: negative Thumb2 tests for `udf`, including illegal predication, narrow immediate overflow (`#256`), and wide immediate overflow on `udf.w`. Important distinction is that matcher reports both arm-mode and immediate-range near misses for plain `udf #256`. Integration role is diagnostic differentiation between 16-bit and 32-bit forms.

## `sources/llvm-project/llvm/test/MC/ARM/udf-thumb-2.s`
Purpose: positive Thumb2 encoding check for both narrow `udf #0` and wide `udf.w #0`. Study note: it complements the diagnostic file by proving the parser selects both encodings correctly.

## `sources/llvm-project/llvm/test/MC/ARM/udf-thumb-diagnostics.s`
Purpose: negative Thumb1 `udf` diagnostics: predication is rejected as unsupported in Thumb1, and immediate is limited to `[0,255]`. Integration role is Thumb1-specific parser behavior. Risk is low.

## `sources/llvm-project/llvm/test/MC/ARM/udf-thumb.s`
Purpose: single Thumb1 encoding test for `udf #0`. It serves as the minimal positive counterpart to the Thumb1 diagnostics file.

## `sources/llvm-project/llvm/test/MC/ARM/unpred-control-flow-in-it-block.s`
Purpose: verifies MC rejects instructions that write `pc` or otherwise cause control flow when placed inside an IT block and not in the last slot. Important coverage includes `add pc`, `b*`, `bl*`, `bx`, `ldm ... pc`, `ldr pc`, `mov pc`, `pop {..,pc}`, `tbb`, and `tbh`. Study note: this is semantic UNPREDICTABLE enforcement, not generic predication parsing.

## `sources/llvm-project/llvm/test/MC/ARM/unwind-stack-diagnostics.s`
Purpose: checks unwind directive consistency: `.cantunwind` cannot coexist with `.personality`. Important symbol is `multiple_personality_disorder`, with three `.personality` directives producing notes on the eventual `.cantunwind` error. Integration role is assembler-side EH metadata validation.

## `sources/llvm-project/llvm/test/MC/ARM/v7k-dsp.s`
Purpose: tiny regression ensuring `usad8` is accepted for `thumbv7k-apple-watchos2.0`. The file acts as a feature-profile smoke test for DSP on v7k. Risk is minimal.

## `sources/llvm-project/llvm/test/MC/ARM/variant-diagnostics.s`
Purpose: rejects an invalid symbol variant suffix in `bx target(invalid)`. Important configuration is `.arch armv7`, and the only asserted behavior is variant-name validation. Study note: this touches relocation-expression parsing more than instruction encoding.

## `sources/llvm-project/llvm/test/MC/ARM/vcvt-fixed-point-errors.s`
Purpose: enforces that fixed-point `vcvt` forms require source and destination VFP registers to be the same physical register. The file enumerates many `f16`/`f32`/`f64` and signed/unsigned combinations to prove the semantic check is shared broadly. Risk: repetitive by design, guarding against matcher holes in any variant.

## `sources/llvm-project/llvm/test/MC/ARM/vfp-aliases-diagnostics.s`
Purpose: negative tests for VFP load/store alias mnemonics when given `{s0}` instead of required `d` register lists. Important aliases are `fstmeax`, `fldmfdx`, `fstmfdx`, `fldmeax`, and predicated `fstmiax*`. Integration role is operand-class diagnostics for alias spellings.

## `sources/llvm-project/llvm/test/MC/ARM/vfp-aliases.s`
Purpose: positive alias canonicalization test for the same VFP aliases, showing they print as `fstmiax`, `fldmiax`, `fstmdbx`, and `fldmdbx`. Important detail is conditional alias normalization (`cs` becomes canonical `hs`). Study note: this is asm-printer normalization, not just acceptance.

## `sources/llvm-project/llvm/test/MC/ARM/vfp4.s`
Purpose: validates VFP4 fused multiply/add/sub encodings across ARM, Thumb, and Thumb-v7EM restrictions. Important configuration is `+neon,+vfp4` versus `-mcpu=cortex-m4`, with `q` register forms additionally requiring `mve.fp` on v7EM. Risk: mixed architecture and feature requirements make matcher precedence important.

## `sources/llvm-project/llvm/test/MC/ARM/virtexts-arm.s`
Purpose: ARM-mode virtualization-extension encoding test for `hvc` immediates and predicable `eret` forms. Important feature is `-mattr=virtualization`; unlike Thumb, ARM `eret` is checked under multiple condition codes. Integration role is encoder plus predication coverage for virtualization instructions.

## `sources/llvm-project/llvm/test/MC/ARM/virtexts-thumb.s`
Purpose: Thumb virtualization-extension coverage for `hvc`, `eret`, and the alias equivalence between `eret` and `subs pc, lr, #0`. Important interaction is use of IT blocks to predicate `eret*` because Thumb syntax differs from ARM. Study note: this file ties architectural aliasing directly to identical encodings.

## `sources/llvm-project/llvm/test/MC/ARM/vldm-vstm-diags.s`
Purpose: negative operand-shape tests for `vldm`/`vstm`, covering bad base register, bad register list type, mixed `s`/`d` lists, and D16 vs D32 range diagnostics. Important configuration is default vs `-mattr=-d32`. Integration role is matcher near-miss quality for vector register list instructions.

## `sources/llvm-project/llvm/test/MC/ARM/vlstm-vlldm-8.1m.s`
Purpose: positive encoding test for ARMv8.1-M lazy load/store multiple forms using full `{d0-d31}` lists. It runs in both ARM and Thumb modes. Study note: the exact list width differentiates v8.1-M from v8-M mainline.

## `sources/llvm-project/llvm/test/MC/ARM/vlstm-vlldm-8m.s`
Purpose: positive encoding tests for ARMv8-M mainline lazy load/store multiple using `{d0-d15}`, including the shorthand form with omitted register list. Important mnemonics are `vlstm` and `vlldm`. Integration role is canonical default-list expansion.

## `sources/llvm-project/llvm/test/MC/ARM/vlstm-vlldm-diag.s`
Purpose: negative tests for lazy load/store multiple register-list shape and base-register validity. Important contract is that only exactly `{d0-d15}` or `{d0-d31}` are accepted, and `pc` cannot be the base. Risk: parser must reject many almost-valid contiguous lists with clear diagnostics.

## `sources/llvm-project/llvm/test/MC/ARM/vmov-pair-diags.s`
Purpose: verifies paired `vmov` between core and single-precision registers requires sequential `s` registers. It checks both source and destination ordering diagnostics. Integration role is semantic validation of pair-transfer forms.

## `sources/llvm-project/llvm/test/MC/ARM/vmov-vmvn-illegal-cases.s`
Purpose: rejects illegal immediate constants for vector-immediate `vmov`/`vmvn` forms and invalid destination register classes. Important cases include constants that are not representable by NEON immediate encodings. Study note: this complements the positive replicate test below.

## `sources/llvm-project/llvm/test/MC/ARM/vmov-vmvn-replicate.s`
Purpose: positive NEON immediate replication test, proving wide constants canonicalize to smaller lane-based forms like `vmov.i8`, `vmov.i16`, or `vmov.i32`, and likewise for `vmvn`. Important insight is that large repeated-pattern immediates are printed in their canonical smallest-form representation. Risk: both parser and pretty-printer behavior are locked down here.

## `sources/llvm-project/llvm/test/MC/ARM/vmovhr.s`
Purpose: tests `vmov.f16` transfers between half-precision scalar `s` registers and core registers on Thumbv8.2-A with FP16 enabled, including `sp` acceptance and `pc` rejection. Important mnemonics are directional `vmov.f16 r, s` and `vmov.f16 s, r`. Study note: register-class constraints are asymmetric and explicitly asserted.

## `sources/llvm-project/llvm/test/MC/ARM/vmrs_vmsr.s`
Purpose: large feature/profile matrix for VFP system-register moves, covering `APSR_nzcv`/`fmstat`, `fpsid`, `mvfr*`, `fpscr`, `fpexc`, and register restrictions across ARMv7-A, Thumbv7-A, Thumbv7-M, ARMv8-A, and Thumbv8-M, with and without VFP. Risk: this file encodes matcher policy on both feature availability and whether `sp`/`pc` are legal in each mode.

## `sources/llvm-project/llvm/test/MC/ARM/vorr-vbic-illegal-cases.s`
Purpose: rejects illegal immediate constants for NEON `vorr`/`vbic` immediate forms. Important difference is that `vorr` failures often surface as invalid instruction plus near-miss register-class notes, while `vbic` largely reports invalid operand. Study note: representability rules for NEON logical immediates are stricter than simple bitmask size.

## `sources/llvm-project/llvm/test/MC/ARM/vpush-vpop.s`
Purpose: checks ARM and Thumb encodings for `vpush`/`vpop` on `d` and `s` register lists, and that optional size suffixes are ignored in canonical printing. Integration role is multi-register VFP stack operation coverage across both instruction sets. Risk: asm-printer normalization is asserted twice due to suffixed/unsuffixed duplicates.

## `sources/llvm-project/llvm/test/MC/ARM/vscclrm-asm.s`
Purpose: exercises ARMv8.1-M Security Extension `vscclrm` register-list syntax and encoding, including `s`/`d` ranges, optional `vpr`, IT-block predication, and many invalid list shapes. Important features are `+8msecext` and optional `+mve.fp`. Study note: the register-list parser is the main target; ordering, contiguity, and mixed-class rules are heavily specified.

## `sources/llvm-project/llvm/test/MC/ARM/vstrldr_sys.s`
Purpose: covers ARMv8.1-M system-register memory transfers for FP status, security FP context (`fpcxts`, `fpcxtns`), and MVE predicate/state (`vpr`, `p0`) with normal, pre-indexed, post-indexed, conditional, and invalid forms across feature combinations. Important dependencies are `+vfp2`, `+mve`, and `+8msecext`. Risk: very broad matcher surface; address-mode legality and feature gating are both tightly asserted.

## `sources/llvm-project/llvm/test/MC/AVR/dwarf-asm-no-code.s`
Purpose: ensures an AVR assembly file containing only data does not generate code-related DWARF relocations or ranges, though `.debug_line` still exists. Important setup is `-g` with a `.data` section and no `.text`. Integration role is debug-info emission policy for pure-data assembly.

## `sources/llvm-project/llvm/test/MC/AVR/elf_header.s`
Purpose: checks AVR ELF header flags for many `-mcpu` values, especially architecture bits like `EF_AVR_ARCH_AVR2`, `AVR25`, `XMEGA6`, and `AVRTINY`, plus common `EF_AVR_LINKRELAX_PREPARED`. Integration role is object-header ABI validation rather than instruction encoding. Study note: this is the architecture-to-ELF-flags lookup table in test form.

## `sources/llvm-project/llvm/test/MC/AVR/error.s`
Purpose: targeted negative tests for AVR operand validity and CPU-feature gating, including avrtiny register restrictions, bad `ldi` destination, and `lpm` feature requirements. Important configuration is separate `avrtiny` and `avr2` runs. Risk is low but it documents backend-specific register classes clearly.

## `sources/llvm-project/llvm/test/MC/AVR/hex-immediates.s`
Purpose: proves AVR disassembly respects the `--print-imm-hex` flag, printing `ldi r24, 0x42` versus decimal `66`. Integration role is objdump presentation, not MC parsing. Study note: useful for toolchain UX consistency.

## `sources/llvm-project/llvm/test/MC/AVR/inst-adc.s`
Purpose: single-opcode encoding and round-trip disassembly test for `adc` across low and high register combinations. Important pattern is paired `show-encoding` and object/disassembly verification. Integration role is basic instruction-table coverage.

## `sources/llvm-project/llvm/test/MC/AVR/inst-add.s`
Purpose: same pattern as above for `add`. Study note: these per-opcode files are granular regressions for the AVR encoder and disassembler.

## `sources/llvm-project/llvm/test/MC/AVR/inst-adiw.s`
Purpose: tests `adiw` encoding, immediate edge values, allowed register pairs, and relocation emission via `R_AVR_6_ADIW`. Important operands include `r24`, `r26`, `r28`, `r30`, symbolic `SYMBOL`, and even `r25` as a relocatable expression target. Risk: combines instruction semantics with relocation plumbing, so failures may come from either layer.

## `sources/llvm-project/llvm/test/MC/AVR/inst-and.s`
Purpose: `and` opcode encoding/round-trip coverage over several register pairings. Integration role is standard ALU opcode verification. No relocations or feature gating here.

## `sources/llvm-project/llvm/test/MC/AVR/inst-andi.s`
Purpose: tests immediate-mask encoding for `andi` on high registers and a symbolic immediate placeholder. Important symbol is `BAR`, used only to confirm assembly can carry a relocatable immediate form through object emission. Study note: disassembly prints the resolved placeholder as `0`, so the encoding-side check is the real assertion.

## `sources/llvm-project/llvm/test/MC/AVR/inst-asr.s`
Purpose: `asr` encoding test over representative registers. Integration role is unary shift opcode coverage. Risk is minimal.

## `sources/llvm-project/llvm/test/MC/AVR/inst-bld.s`
Purpose: verifies `bld` bit-load encoding for several registers and bit positions. Important configuration is plain AVR, no feature gates. Study note: checks exact bitfield packing into the opcode.

## `sources/llvm-project/llvm/test/MC/AVR/inst-brbc.s`
Purpose: covers generic `brbc` encoding plus alias disassembly back to specific condition mnemonics (`brvc`, `brcc`, etc.) and relocation emission `R_AVR_7_PCREL`. Important detail is the `.short` values that test disassembler aliasing independently of assembler parsing. Risk: alias naming and relocation offsets are both under test.

## `sources/llvm-project/llvm/test/MC/AVR/inst-brbs.s`
Purpose: companion to `brbc`, but for `brbs`, with aliases like `brvs` and `brcs`. Integration role is branch-condition bit decoding and PC-relative relocation coverage. Study note: the assembler canonical text uses aliases, not raw `brbs`.

## `sources/llvm-project/llvm/test/MC/AVR/inst-brcc.s`
Purpose: verifies `brcc` alias parsing, equivalent `brbc 0`, and relocation emission to labels. Important symbol is `bar`; all four branches end up using the same underlying encoding pattern. Risk: primarily alias-canonicalization and relocation-target formatting.

## `sources/llvm-project/llvm/test/MC/AVR/inst-brcs.s`
Purpose: same branch-alias pattern for `brcs` / `brbs 0`. Integration role is condition-code alias mapping. No special feature dependencies.

## `sources/llvm-project/llvm/test/MC/AVR/inst-break.s`
Purpose: positive feature-gated encoding test for `break` under `-mattr=break`. Integration role is single-instruction feature predicate coverage. Risk is minimal.

## `sources/llvm-project/llvm/test/MC/AVR/inst-breq.s`
Purpose: tests `breq` aliasing to `brbs 1` plus PC-relative relocation/disassembly. Important coverage includes negative offsets and symbolic target `bar`. Study note: disassembly must prefer the condition mnemonic alias.

## `sources/llvm-project/llvm/test/MC/AVR/inst-brge.s`
Purpose: `brge` branch encoding and relocation test. Integration role is one member of the AVR condition-branch family. Very similar structure to adjacent files.

## `sources/llvm-project/llvm/test/MC/AVR/inst-brhc.s`
Purpose: tests `brhc` encoding and PC-relative relocations. Important only in that it maps a different SREG bit/condition code. Risk is low.

## `sources/llvm-project/llvm/test/MC/AVR/inst-brhs.s`
Purpose: `brhs` encoding and relocation coverage, including a negative offset case. Integration role mirrors `brhc` but for the set form. No feature gating.

## `sources/llvm-project/llvm/test/MC/AVR/inst-brid.s`
Purpose: verifies `brid` encoding/relocation for interrupt-disabled condition. Study note: together with `brie`, this confirms aliases for the I flag conditions.

## `sources/llvm-project/llvm/test/MC/AVR/inst-brie.s`
Purpose: verifies `brie` encoding/relocation for interrupt-enabled condition. Integration role is another alias-to-branch-bit mapping regression.

## `sources/llvm-project/llvm/test/MC/AVR/inst-brlo.s`
Purpose: tests `brlo` alias parsing/printing and relocations. Important relation is that `brlo` is the alias form corresponding to carry-set branch semantics. Risk is low.

## `sources/llvm-project/llvm/test/MC/AVR/inst-brlt.s`
Purpose: tests `brlt` branch encoding and relocation, including tiny positive offsets. Integration role is basic conditional branch-family coverage.

## `sources/llvm-project/llvm/test/MC/AVR/inst-brmi.s`
Purpose: verifies `brmi` encoding/relocation, though the checked relocation prefix text appears to omit the leading `R_` in the prompt. Study note: despite the typo-like output text, the intent is standard PC-relative branch relocation coverage.

## `sources/llvm-project/llvm/test/MC/AVR/inst-brne.s`
Purpose: `brne` alias coverage plus equivalence with `brbc 1`. Important symbol is `bar`, and the object disassembly checks relocation placement. Integration role is canonical alias behavior for not-equal branches.

## `sources/llvm-project/llvm/test/MC/AVR/inst-brpl.s`
Purpose: tests `brpl` encoding with both negative and positive displacements. No extra dependencies beyond standard AVR MC/disassembler round-trip. Risk is minimal.

## `sources/llvm-project/llvm/test/MC/AVR/inst-brsh.s`
Purpose: verifies `brsh` encoding/relocation, the alias counterpart to branch-if-carry-clear semantics. Study note: these many one-opcode files collectively enforce disassembler preference for mnemonic aliases.

## `sources/llvm-project/llvm/test/MC/AVR/inst-brtc.s`
Purpose: branch-if-T-clear encoding/relocation test. Important only as one more condition code in the branch family. Integration role is table coverage.

## `sources/llvm-project/llvm/test/MC/AVR/inst-brts.s`
Purpose: branch-if-T-set encoding/relocation companion to `brtc`. Risk is low and structure is standard.

## `sources/llvm-project/llvm/test/MC/AVR/inst-brvc.s`
Purpose: tests `brvc` encoding with negative offsets and symbol target relocation. Integration role is overflow-clear branch coverage.

## `sources/llvm-project/llvm/test/MC/AVR/inst-brvs.s`
Purpose: tests `brvs` encoding and relocation for overflow-set branches. Study note: same structure as other branch-family tests.

## `sources/llvm-project/llvm/test/MC/AVR/inst-bst.s`
Purpose: verifies `bst` bit-store encoding for several registers and bit numbers. Integration role is exact bitfield packing coverage for another bit-manipulation opcode.

## `sources/llvm-project/llvm/test/MC/AVR/inst-call.s`
Purpose: tests long `call` encoding under `-mattr=jmpcall`, including positive, negative, zero, and symbolic targets with `R_AVR_CALL`. Important symbol `r25:` is deliberately reused as a label name to show symbol references parse independently from register names. Risk: symbolic target rendering in disassembly can be non-obvious because addresses are word-oriented.

## `sources/llvm-project/llvm/test/MC/AVR/inst-cbi.s`
Purpose: verifies `cbi` encoding over IO addresses and bit positions, plus symbolic-address expression `bar-2`. Integration role is immediate bitfield encoding and partial relocation/expression acceptance. Study note: unlike many files, the symbolic case is only asserted at encoding time, not as a relocation kind.

## `sources/llvm-project/llvm/test/MC/AVR/inst-cbr.s`
Purpose: checks `cbr` is assembled as canonical `andi` with complemented immediate. Important coverage is printer normalization: input `cbr` disassembles as `andi` with the effective mask. Integration role is alias lowering behavior.

## `sources/llvm-project/llvm/test/MC/AVR/inst-clr.s`
Purpose: verifies `clr` encoding across registers. Study note: `clr` is an alias form, so the disassembler/printer behavior is part of the contract, not just the raw bytes.

## `sources/llvm-project/llvm/test/MC/AVR/inst-com.s`
Purpose: standard unary `com` opcode encoding/round-trip coverage. No feature gates or relocations. Risk is minimal.

## `sources/llvm-project/llvm/test/MC/AVR/inst-cp.s`
Purpose: `cp` encoding test over representative register pairs. Integration role is compare-instruction table coverage. Straightforward.

## `sources/llvm-project/llvm/test/MC/AVR/inst-cpc.s`
Purpose: despite the filename, the body shown uses `cp` mnemonics again and checks their encoding. Study note: based only on the visible prompt, this appears to be redundant or mislabeled test content; do not infer intended unseen corrections.

## `sources/llvm-project/llvm/test/MC/AVR/inst-cpi.s`
Purpose: tests `cpi` immediate encoding on high registers and a symbolic immediate `ear`. Important role is verifying the immediate field layout and that symbolic expressions survive assembly input. Disassembly again prints symbolic immediates as zero placeholders.

## `sources/llvm-project/llvm/test/MC/AVR/inst-cpse.s`
Purpose: verifies `cpse` encoding for skip-if-equal register pairs. Integration role is control-flow-affecting compare opcode coverage, but there are no relocation checks because skip distance is implicit in execution, not encoded as an external target.

## `sources/llvm-project/llvm/test/MC/AVR/inst-dec.s`
Purpose: standard `dec` unary opcode encoding test. Important only as per-instruction backend coverage. Low risk.

## `sources/llvm-project/llvm/test/MC/AVR/inst-des.s`
Purpose: feature-gated encoding test for `des` under `-mattr=des`, across several immediate rounds. Integration role is immediate nibble packing plus feature predicate enforcement. Study note: the file confirms the immediate is encoded directly in opcode bits.

## `sources/llvm-project/llvm/test/MC/AVR/inst-eicall.s`
Purpose: single-instruction feature-gated positive test for `eicall` under `-mattr=eijmpcall`. Integration role is extended indirect call support coverage.

## `sources/llvm-project/llvm/test/MC/AVR/inst-eijmp.s`
Purpose: companion single-instruction test for `eijmp` with the same feature gate. Risk is minimal.

## `sources/llvm-project/llvm/test/MC/AVR/inst-elpm.s`
Purpose: tests `elpm` in implicit, `Z`, and `Z+` forms under `-mattr=elpm,elpmx`, with varying destination registers. Integration role is feature-gated load-from-program-memory semantics plus post-increment encoding. Study note: it covers both zero-operand and explicit-operand parser forms.

## `sources/llvm-project/llvm/test/MC/AVR/inst-eor.s`
Purpose: standard encoding/round-trip test for `eor`. Important only as another ALU instruction table entry. No unusual constraints.

## `sources/llvm-project/llvm/test/MC/AVR/inst-family-set-clr-flag.s`
Purpose: verifies all flag set/clear aliases (`sec`, `sez`, `sen`, `sev`, `ses`, `seh`, `set`, `sei`, and corresponding `cl*`) map to `bset`/`bclr` encodings. Important role is alias symmetry: both generic and named forms must assemble identically and disassemble canonically to the named mnemonics. Risk is low but printer alias preferences are central.

## `sources/llvm-project/llvm/test/MC/AVR/inst-fmul.s`
Purpose: feature-gated `fmul` encoding test under `-mattr=mul`, using only the allowed register range. Integration role is multiply-family coverage for fractional unsigned multiply. Study note: operand range is implicitly documented by the chosen registers.

## `sources/llvm-project/llvm/test/MC/AVR/inst-fmuls.s`
Purpose: feature-gated encoding test for signed fractional multiply `fmuls`. Same structure as `fmul`, but a distinct opcode family. Minimal risk.

## `sources/llvm-project/llvm/test/MC/AVR/inst-fmulsu.s`
Purpose: feature-gated encoding test for mixed signed/unsigned fractional multiply `fmulsu`. Integration role is final coverage point in the AVR fractional multiply family. Study note: these multiply tests are mostly opcode-table sanity checks rather than relocation or alias tests.
