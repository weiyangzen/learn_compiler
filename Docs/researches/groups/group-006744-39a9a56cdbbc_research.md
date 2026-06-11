## `sources/llvm-project/llvm/test/MC/AArch64/arm64-advsimd.s`
- Purpose: exhaustive MC assembler/disassembler encoding test for AArch64 AdvSIMD/NEON syntax, including arithmetic, reductions, lane moves, aliases, FP16 vector ops, widening/narrowing, modified immediates, indexed forms, shifts, table lookups, crypto-adjacent polynomial multiply, and verbose syntax variants.
- Important symbols/configuration: single `foo:` anchor; `RUN` uses `llvm-mc -triple arm64-apple-darwin -mattr=crypto,fullfp16 -output-asm-variant=1 -show-encoding | FileCheck`. Coverage depends on `crypto` and `fullfp16` being enabled.
- Dependencies/integration role: exercises AArch64 MC parser, printer, alias canonicalization, feature gating, and encoder bit layouts. Heavy use of `CHECK` lines makes this a regression net for opcode tables and pretty-print normalization.
- Risks: very broad file means small backend changes can break many checks; alias-heavy regions (`dup`/`mov`/`ins`/`umov`, verbose syntax) are sensitive to printer canonicalization rather than encoding bugs; duplicated patterns can hide missing corner cases outside covered lane/immediate combinations.
- Study notes: useful as a catalog of canonical printed forms and feature-sensitive encodings. Pay attention to sections testing alias collapse (`mov` vs `ins`/`umov`), half-precision vector ops, and shift/narrow families because they encode many operand-shape rules.

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-aliases.s`
- Purpose: validates assembler/disassembler alias rules for scalar and vector AArch64 instructions, especially cases where canonical output differs from input mnemonic.
- Important symbols/configuration: `RUN` uses `-mattr=neon -output-asm-variant=1 -show-encoding -print-imm-hex`; `foo:` groups cases such as `mov` from `add/orrr`, `tst/cmn/cmp`, `neg/negs`, `mvn`, bitfield aliases, shift aliases, extend aliases, multiply aliases, conditional-select aliases, system op aliases, and AdvSIMD comparison/shift aliases.
- Dependencies/integration role: couples parser and pretty-printer behavior to alias tables in AArch64 MC; also checks system-instruction mnemonic expansion (`ic`, `dc`, `at`, `tlbi`) and verbose AdvSIMD syntax lowering.
- Risks: these tests lock down printer preference, not just correctness, so benign canonicalization changes will fail; some cases intentionally prefer one overlapping encoding family (`MOVZ/MOVN` vs `ORR`) and are easy to regress when immediate-selection heuristics change.
- Study notes: good reference for “which spelling wins” in LLVM. The SYS/TLBI block is especially useful for operand-count and Rt=31 alias behavior.

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-arithmetic-encoding.s`
- Purpose: focused encoding test for core scalar arithmetic instructions and related aliases on AArch64.
- Important symbols/configuration: `RUN` invokes `llvm-mc -triple arm64-apple-darwin -mattr=neon -show-encoding`; `foo:` covers add/sub with carry, immediate and shifted-register forms, extend forms, divide, variable shifts, one-operand bit ops, multiply-add/high, move-immediate, conditional compare/select, and scalar saturating narrow.
- Dependencies/integration role: validates opcode emission, shift/extend encoding fields, SP/WSP special cases, condition-code handling, and alias printing (`cmp`, `cmn`, `mov`).
- Risks: some checks mix raw encoding-only assertions with mnemonic assertions, so failures may be harder to localize; SP/WSP and extend cases are frequent sources of parser/printer mismatches.
- Study notes: a compact map of major scalar arithmetic encoding families. The extend-form blocks are the best quick reference for how W-register sources interact with X-register destinations.

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-arm64-fixup.s`
- Purpose: verifies emitted fixup kinds for PC-relative `adr`/`adrp` operands on Mach-O AArch64.
- Important symbols/configuration: `foo:`, local label `Lbar`, external-style `_printf@page`; `RUN` uses `llvm-mc --show-encoding`.
- Dependencies/integration role: checks that assembler emits `fixup_aarch64_pcrel_adr_imm21` for `adr` and `fixup_aarch64_pcrel_adrp_imm21` for `adrp`, which feeds relocation lowering later.
- Risks: tiny file covers only two fixup classes and only Mach-O page syntax; does not validate final relocation records.
- Study notes: useful minimal reference for separating same-page `adr` from page-based `adrp` fixup generation.

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-basic-a64-instructions.s`
- Purpose: spot-check encoding of CRC extension instructions.
- Important symbols/configuration: `RUN` enables `-mattr=+crc`; covers `crc32*` and `crc32c*` byte/halfword/word/xword variants.
- Dependencies/integration role: guards feature-gated instruction availability and opcode fields for CRC32 instructions in the base A64 ISA extension set.
- Risks: narrow scope; only positive encoding cases, no diagnostic coverage here.
- Study notes: quickest file to confirm operand width conventions, especially that `crc32x/crc32cx` consume an X source but still write W destinations.

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-be-datalayout.s`
- Purpose: validates big-endian object emission for `.xword` data on `aarch64_be`.
- Important symbols/configuration: `RUN` pipes object output through `llvm-readobj --section-data`; symbol `foo` emits one `.xword 0x123456789abcde`.
- Dependencies/integration role: tests MC object writer byte order rather than instruction encoding.
- Risks: minimal single-sample coverage; only demonstrates section data endianness, not instruction stream endianness.
- Study notes: useful sanity check that BE targets serialize 64-bit constants as `00 12 34 56 78 9A BC DE`.

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-bitfield-encoding.s`
- Purpose: verifies encoding and canonical alias printing for bitfield and extract-immediate instructions.
- Important symbols/configuration: `foo:` covers `bfm/sbfm/ubfm` plus alias forms `bfxil/sbfx/ubfx/sbfiz/ubfiz/lsl`, and `extr`.
- Dependencies/integration role: exercises alias-selection logic and bitfield immediate interpretation in the MC layer.
- Risks: aliases can obscure the underlying opcode under test; only a few immediates are sampled.
- Study notes: good reference for how LLVM prefers human-facing aliases over raw `*bfm` mnemonics when immediates match recognizable patterns.

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-branch-encoding.s`
- Purpose: broad encoding/fixup test for AArch64 branching and exception-generation instructions.
- Important symbols/configuration: `foo:` and `L1:` labels; covers `ret/br/blr/bl/b.cond/cbz/cbnz/tbz/tbnz`, immediate range edge cases, `brk/hlt/hvc/smc/svc/dcps*`, and labels that collide with mnemonic-like names (`lsl`, `lsr`, `uxth`).
- Dependencies/integration role: validates PC-relative fixup kinds (`call26`, `branch26`, `branch19`), immediate encoding boundaries, condition-name normalization (`cs`->`hs`, `cc`->`lo`), and symbol parsing robustness.
- Risks: mixed fixup and fully resolved immediate cases can be brittle if printer formatting changes; no negative diagnostics here for out-of-range branches.
- Study notes: especially valuable for seeing the exact fixup kind chosen by each branch family and for confirming accepted condition-code aliases.

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-compact-unwind-fallback.s`
- Purpose: regression test that unsupported/odd CFI patterns fall back to DWARF unwind instead of asserting during compact-unwind generation.
- Important symbols/configuration: Mach-O iOS object generation; functions `_cfi_dwarf0`..`_cfi_dwarf3` use `.cfi_startproc/.cfi_endproc`, noncanonical CFA definitions, repeated `.cfi_def_cfa*`, and offsets.
- Dependencies/integration role: exercises interaction between MC CFI parsing, compact unwind encoder, and DWARF FDE emission.
- Risks: checks only fallback behavior (`0x03000000`) and one visible DWARF CFA detail, not semantic unwind correctness beyond that.
- Study notes: useful if modifying compact-unwind eligibility rules; each function models a different reason compact encoding should be rejected.

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-compact-unwind-signal-frame.s`
- Purpose: verifies that `.cfi_signal_frame` forces DWARF-mode compact unwind and emits a signal-frame CIE augmentation.
- Important symbols/configuration: two globals `_f` and `_g`; `_f` uses `.cfi_signal_frame`, `_g` is ordinary. `RUN` inspects both unwind info and DWARF frames.
- Dependencies/integration role: ties assembler CFI directives to Mach-O compact unwind mode selection and DWARF CIE augmentation string generation (`"zRS"`).
- Risks: narrow positive-path test; does not probe mixed complex frame states beyond signal-vs-nonsignal.
- Study notes: good minimal reference for why signal handlers cannot use ARM64 compact unwind encodings.

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-condbr-without-dots.s`
- Purpose: confirms parser acceptance of undotted conditional branch mnemonics and canonical printing with dotted forms.
- Important symbols/configuration: tests `beq/bne/.../bal` against label `lbl`; output is normalized to `b.eq`, `b.ne`, etc.
- Dependencies/integration role: purely parser/printer alias normalization for conditional branches.
- Risks: no encoding assertions, only textual normalization.
- Study notes: useful when tracing legacy/ARM-style mnemonic acceptance in the AArch64 parser.

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-crypto.s`
- Purpose: encoding test for AArch64 crypto extension instructions: AES and SHA1/SHA256.
- Important symbols/configuration: dual `RUN` lines enable `crypto` and `+crypto,+fuse-aes`; `foo:` covers base and verbose syntax for `aese/aesd/aesmc/aesimc`, `sha1*`, `sha256*`.
- Dependencies/integration role: tests feature-gated instruction tables, operand-shape parsing (`q`, `s`, `v` forms), and canonical printing.
- Risks: limited to positive cases and a narrow subset of crypto ISA; does not cover diagnostics when features are absent.
- Study notes: helpful for seeing mixed scalar/vector operand conventions in SHA instructions, which are less obvious than AES forms.

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-diagno-predicate.s`
- Purpose: negative test for feature-predicate diagnostics when required ISA extensions are disabled.
- Important symbols/configuration: `RUN` uses `not llvm-mc -triple arm64-linux-gnu -mattr=-fp-armv8,-crc`; sample instructions require `fp-armv8`, `neon`, `aes`, and `crc`.
- Dependencies/integration role: validates MC feature checking and user-facing error text for unavailable instructions.
- Risks: exact diagnostic wording is locked in; if feature naming changes, tests fail even if behavior is still correct.
- Study notes: concise reference for which LLVM feature bit guards `fcvt`, NEON `fmla`, `pmull`, and CRC instructions.

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-diags.s`
- Purpose: large negative test suite for AArch64 assembler diagnostics across addressing modes, immediates, unpredictable cases, system instruction operand rules, relocations, and operand counts.
- Important symbols/configuration: `RUN` captures stderr and checks both some successful output and many errors; `foo:` plus numerous malformed instructions drive parser and semantic validation.
- Dependencies/integration role: stress-tests front-end validation, range checks, unpredictable-instruction diagnostics, special relocation syntax rejection, SYS/TLBI operand requirements, NEON operand counting, and conflict detection for writeback/exclusive ops.
- Risks: very diagnostic-text specific and therefore brittle; combines many unrelated failure classes in one file, making regressions noisier to isolate.
- Study notes: this is the best file for understanding LLVM’s semantic validator boundaries. The load/store “unpredictable” sections and SYS/TLBI arity rules are especially valuable.

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-directive_loh.s`
- Purpose: tests Mach-O `.loh` directive parsing, accepted LOH kinds, alternative numeric syntax, and rejection on non-Darwin targets.
- Important symbols/configuration: labels `L1`..`L4`, global `_fct1`; known LOH kinds like `AdrpAdrp`, `AdrpLdr`, `AdrpAddLdr`, etc.; `UNKNOWN` checks expect “unknown directive” on ELF/Windows triples.
- Dependencies/integration role: exercises assembler-directive parsing for linker optimization hints and target-specific directive availability.
- Risks: no object-level validation of emitted LOH payloads, only textual acceptance/echo and parser errors.
- Study notes: useful map of LOH mnemonic-to-numeric IDs and argument counts.

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-elf-reloc-condbr.s`
- Purpose: validates ELF relocation type selection for conditional branches under LP64 and ILP32 AArch64.
- Important symbols/configuration: single `b.eq somewhere`; `RUN` compares `R_AARCH64_CONDBR19` vs `R_AARCH64_P32_CONDBR19`.
- Dependencies/integration role: ties assembler fixup lowering to ABI-specific relocation names.
- Risks: only one relocation family is covered.
- Study notes: good minimal example of how ILP32 affects relocation namespace without changing source syntax.

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-elf-relocs.s`
- Purpose: comprehensive ELF relocation syntax and emission test for AArch64, especially `:lo12:`/GOT/TLS/TLSDESC/auth relocation forms in instruction operands and data directives.
- Important symbols/configuration: multiple `RUN` lines for plain assembly, `-show-encoding`, and object reloc dump; covers `add`, `adrp`, many `ldr*` widths, `adr/ldr` GOT forms, `.hword/.word/.xword` relocations, TLS local-dynamic/local-exec/TLSDESC/authenticated variants, and local symbols `local0`..`local3`.
- Dependencies/integration role: critical integration test across parser syntax, fixup generation, ELF relocation mapping, ABI variant handling, and printer normalization of relocation expressions.
- Risks: dense and relocation-name specific; authenticated relocation support and local-symbol GOT behavior are easy regression points; some comments document subtle linker-stage constraints rather than assembler-only behavior.
- Study notes: this is the main reference for AArch64 ELF relocation spellings accepted by LLVM MC. The width-specific `LDST*_ABS/TPREL/DTPREL` blocks are especially instructive.

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-fp-encoding-error.s`
- Purpose: ensures invalid FP immediate spelling `#-0.0` is rejected for scalar `fmov`.
- Important symbols/configuration: `RUN` expects failure on iOS 8 triple; tests `fmov s0, #-0.0` and `fmov d0, #-0.0`.
- Dependencies/integration role: guards immediate-parser validation for FP move encodings.
- Risks: tiny scope, only one invalid constant pattern.
- Study notes: useful reminder that not every textual FP literal has an encodable `fmov` immediate alias.

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-fp-encoding.s`
- Purpose: extensive encoding and feature-gating test for scalar FP/FP16 instructions, conversions, moves, rounding, compares, and scalar narrowing helpers.
- Important symbols/configuration: `RUN` checks both failure without `fullfp16` and success with `-mattr=neon,v8.2a,fullfp16`; `foo:` covers arithmetic, fused ops, comparisons, conditional select, many int/FP conversions with optional scale, `fmov` register/immediate/lane forms, rounding ops, and `sqxtn/sqxtun/uqxtn`.
- Dependencies/integration role: validates feature predicates, opcode encoding, immediate canonicalization, scalar lane move aliases, and half-precision enablement in the MC layer.
- Risks: printer wording and feature-diagnostic text are both asserted; FP16 and non-FP16 paths coexist, so backend changes can create widespread churn.
- Study notes: best file for understanding exactly which scalar half-precision instructions require `fullfp16` and how LLVM canonicalizes `fmov` zero/immediate forms.

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-ilp32.s`
- Purpose: checks that ordinary code emits ILP32-specific relocations when targeting `aarch64-*_ilp32`.
- Important symbols/configuration: one function `foo`, global object `sizes`; compares `R_AARCH64_P32_ADR_PREL_PG_HI21`/`R_AARCH64_P32_ADD_ABS_LO12_NC` against LP64 relocation names.
- Dependencies/integration role: integration test between codegen-like assembly, object writer, and ABI-specific relocation selection.
- Risks: only tests two relocation kinds in a small real-code snippet.
- Study notes: useful if changing ILP32 ABI plumbing; source instructions stay identical while relocation namespace changes.

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-large-relocs.s`
- Purpose: validates MOVW-class large relocation modifiers (`abs_g0..g3`, `prel_g0..g3`, `_nc` variants) in both assembly printing and ELF relocation emission.
- Important symbols/configuration: `movz/movk` samples across 16-bit chunks and signed/PC-relative families; object checks expect `R_AARCH64_MOVW_*` relocations.
- Dependencies/integration role: exercises modifier parsing, generic `fixup_aarch64_movw` creation, and ELF relocation selection by relocation suffix and register width.
- Risks: only chunked MOV relocations are covered; no negative tests for illegal modifier/register combinations.
- Study notes: compact reference for the correspondence between `#:abs_gN:` / `#:prel_gN:` syntax and emitted relocation names.

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-leaf-compact-unwind.s`
- Purpose: tests Mach-O compact unwind emission for several leaf/noncanonical ARM64 functions when noncanonical compact unwind generation is enabled.
- Important symbols/configuration: `RUN` uses `-emit-compact-unwind-non-canonical=true`; functions `_foo1`..`_foo4` vary from frameless leaf to large stack, callee-saved spills, and GOT/LOH usage. `.cfi_*` directives define unwind state; `_bar` is a common symbol.
- Dependencies/integration role: integrates MC assembly, CFI interpretation, compact unwind encoder, and LOH parsing in one object-level test.
- Risks: encoding values (`0x02000000`, `0x02009000`, etc.) are opaque and easy to break if unwind heuristics change; not a semantic execution test.
- Study notes: valuable as real-ish examples of what frame shapes still qualify for compact unwind and how saved-register sets map into compact encodings.

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-logical-encoding.s`
- Purpose: encoding test for logical immediate and shifted-register instruction families, including alias-sensitive cases like `orr wzr/xzr`.
- Important symbols/configuration: `foo:` covers `and/ands/eor/orr` immediates and shifted register forms for `and/ands/bic/bics/eon/eor/orr/orn` with all shift kinds, plus masks near all-ones boundaries.
- Dependencies/integration role: checks logical-immediate decoder/encoder, shift field encoding, and immediate pretty-printing in hex/canonical mask form.
- Risks: immediate-encoding space is huge; this samples representative masks but not exhaustive patterns. Alias interactions with `mov` are intentionally not the focus here.
- Study notes: useful for seeing which masks LLVM accepts as logical immediates and for comparing `shifted register` opcode family deltas across base mnemonics.
