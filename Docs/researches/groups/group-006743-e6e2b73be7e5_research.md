## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p3/arithmetic.s`
- Purpose: MC assembler/disassembler coverage for new SVE2p3/SME2p3 arithmetic ops: `addqp`, `addsubp`, `sabal`, `uabal`, and predicated `subp`.
- Important symbols/configuration: dual feature gating via `-mattr=+sve2p3` and `+sme2p3`; `CHECK-INST`, `CHECK-ENCODING`, `CHECK-ERROR`, and `CHECK-UNKNOWN` validate accepted syntax, exact bytes, missing-feature diagnostics, and fallback disassembly.
- Dependencies/integration: exercises `llvm-mc`, object emission, `llvm-objdump`, and re-disassembly round-trip; `movprfx` pairs probe interaction with destructive/update forms.
- Risks/study notes: coverage is boundary-oriented (`z0`/`z31`, all element widths, `p0`/`p7`) but mostly positive-path; useful for studying opcode-field changes across element sizes and how feature-disabled decoding becomes `<unknown>`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p3/bfmmla-diagnostics.s`
- Purpose: negative diagnostics for `bfmmla`, specifically rejecting unsupported element widths.
- Important symbols/configuration: assembled with `-mattr=+sve-b16mm`; only `z*.h` is intended to be valid, while `.b`, `.s`, and `.d` forms must raise `invalid element width`.
- Dependencies/integration: uses `FileCheck` line-relative matching to pin exact error locations and ensure no duplicate diagnostics.
- Risks/study notes: focused narrowly on operand typing, not encoding; good reference for assembler semantic checks distinct from feature gating.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p3/bfmmla.s`
- Purpose: encoding/disassembly test for `bfmmla` under `sve-b16mm`.
- Important symbols/configuration: checks several register numbers plus a `movprfx`-preceded form; missing-feature path must say `instruction requires: sve-b16mm`.
- Dependencies/integration: validates encoder, decoder, objdump pretty-printing, and byte-for-byte re-encoding round-trip.
- Risks/study notes: only half-precision form is covered, matching the diagnostics file; useful to compare with other SVE matrix instructions that also use `movprfx` compatibility rules.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p3/cvt-diagnostics.s`
- Purpose: negative tests for SVE2p3 conversion instructions: `fcvtzsn`, `fcvtzun`, `scvtf`, `scvtflt`, `ucvtf`, and `ucvtflt`.
- Important symbols/configuration: validates bad vector-list shapes, wrong source/destination widths, and `movprfx` incompatibility diagnostics; vector-list rule requires two consecutive SVE vectors starting at an even register.
- Dependencies/integration: assembler semantic checking only; `FileCheck` verifies exact wording for invalid operand, invalid width, and unpredictability errors.
- Risks/study notes: this file documents several operand contracts more clearly than the positive tests, especially tuple-register constraints and the fact that these ops are not allowed after `movprfx`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p3/cvt.s`
- Purpose: positive MC coverage for SVE2p3/SME2p3 conversion instructions, including narrowing/interleaving FP-to-int and integer-to-FP conversions.
- Important symbols/configuration: feature-gated by `+sve2p3` or `+sme2p3`; covers `fcvtzsn`, `fcvtzun`, `scvtf`, `scvtflt`, `ucvtf`, `ucvtflt` across supported size progressions.
- Dependencies/integration: tests full assembler/object/disassembler pipeline and re-encoding stability; tuple operands like `{ z0.h, z1.h }` are central syntax.
- Risks/study notes: positive coverage is systematic across lower and upper register ranges; pairing with the diagnostics file is necessary to understand invalid tuple shapes and `movprfx` restrictions.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p3/directive-arch-negative.s`
- Purpose: verifies `.arch` can enable then disable `sve2p3`, and that subsequent instructions are rejected.
- Important symbols/configuration: `.arch armv9-a+sve2p3` followed by `.arch armv9-a+nosve2p3`; `addqp` is used as the probe instruction.
- Dependencies/integration: exercises assembler directive state management rather than opcode encoding.
- Risks/study notes: narrow but important for feature-lifetime semantics; confirms later directives override earlier ones.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p3/directive-arch_extension-negative.s`
- Purpose: same feature-disable scenario as above, but via `.arch_extension`.
- Important symbols/configuration: `.arch_extension sve2p3` then `.arch_extension nosve2p3`; failure is checked on `addqp`.
- Dependencies/integration: covers extension toggling path separate from full `.arch` parsing.
- Risks/study notes: useful to distinguish base-arch selection from incremental extension enable/disable behavior.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p3/directive-cpu-negative.s`
- Purpose: verifies `.cpu` feature toggles correctly remove `sve2p3` support.
- Important symbols/configuration: `.cpu generic+sve2p3` then `.cpu generic+nosve2p3`.
- Dependencies/integration: tests CPU-string parsing and how it feeds feature bits used by instruction validation.
- Risks/study notes: complements `.arch` and `.arch_extension` tests; together these three files cover all major user-facing feature-selection directives.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p3/dot-diagnostics.s`
- Purpose: negative diagnostics for new SVE2p3 `sdot`/`udot` forms, including indexed-lane variants.
- Important symbols/configuration: rejects unsupported widths, bad source/dest width combinations, out-of-range lane indices, and invalid indexed register ranges such as `z8.b[0]`.
- Dependencies/integration: pure assembler validation with exact message checking.
- Risks/study notes: especially valuable for learning lane constraints: `.b[index]` lane must be in `[0,7]`, and indexed forms impose tighter register selection rules than unindexed ones.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p3/dot.s`
- Purpose: positive encoding/disassembly coverage for SVE2p3/SME2p3 `sdot` and `udot`, both plain and indexed.
- Important symbols/configuration: covers representative registers, lane indices `0`, `1`, and `7`, and `movprfx` interaction cases.
- Dependencies/integration: uses the standard MC/object/objdump/re-encoding harness and missing-feature fallback to `<unknown>`.
- Risks/study notes: the file shows opcode-family separation between signed and unsigned dot products and between indexed and non-indexed encodings.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p3/luti6-diagnostics.s`
- Purpose: negative tests for `luti6` lookup-table instructions.
- Important symbols/configuration: covers invalid width pairings, invalid tuple element types, out-of-range lane indices for the 16-bit form, and `movprfx` incompatibility.
- Dependencies/integration: assembler semantic checks only.
- Risks/study notes: highlights that the 8-bit form takes a scalar vector register operand `zN`, while the 16-bit form uses a lane-qualified `zN[index]`, with allowed indices restricted to `[0,1]`.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p3/luti6.s`
- Purpose: positive MC test for `luti6` 8-bit and 16-bit lookup-table reads.
- Important symbols/configuration: 8-bit form is `luti6 zd.b, { zn.b, zn+1.b }, zm`; 16-bit form is `luti6 zd.h, { zn.h, zn+1.h }, zm[idx]`. Feature gating differs slightly: byte form requires `sve2p3`, halfword form accepts `sme2p3 or sve2p3`.
- Dependencies/integration: standard encode/decode/object pipeline coverage.
- Risks/study notes: the differing feature diagnostic text between byte and halfword cases is notable and likely tied to instruction availability rules in the backend tables.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p3/qshrn-diagnostics.s`
- Purpose: exhaustive negative diagnostics for narrowing saturating shift-right families: `sqrshrn`, `sqrshrun`, `sqshrn`, `sqshrun`, `uqrshrn`, `uqshrn`.
- Important symbols/configuration: checks invalid widths, mismatched tuple suffixes, invalid tuple element types, immediate ranges that depend on source width, even-register tuple rules, and `movprfx` incompatibility.
- Dependencies/integration: assembler semantic coverage with precise error wording.
- Risks/study notes: immediate range is one of the key encoded semantics here: `[1,8]` for `.h -> .b` and `[1,16]` for `.s -> .h` in covered cases.

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p3/qshrn.s`
- Purpose: positive encoding/disassembly coverage for the SVE2p3/SME2p3 narrowing saturating shift-right instruction families.
- Important symbols/configuration: exercises all six mnemonics, multiple immediates including low and max legal values, and both `.b <- { .h, .h }` and `.h <- { .s, .s }` forms where supported.
- Dependencies/integration: standard MC round-trip harness with feature-disabled `<unknown>` checks.
- Risks/study notes: good file for studying opcode partitioning across signed/unsigned and rounding/non-rounding variants because operands stay mostly constant while encodings change systematically.

## `sources/llvm-project/llvm/test/MC/AArch64/adr-diagnostics.s`
- Purpose: negative diagnostics for `adr`/`adrp` relocatable-expression parsing.
- Important symbols/configuration: rejects unary minus on symbols, multiplication, addition of two symbols, and subtraction against an undefined symbol.
- Dependencies/integration: assembler expression parser and relocation-validity rules, not instruction encoding.
- Risks/study notes: this file documents a strict boundary: `adr`/`adrp` accept relocatable expressions, not arbitrary arithmetic on labels.

## `sources/llvm-project/llvm/test/MC/AArch64/adr.s`
- Purpose: positive relocation test for `adr` and `adrp` in ELF objects.
- Important symbols/configuration: checks plain symbol references and symbol-plus-constant forms, including constants written directly or folded from 64-bit arithmetic expressions.
- Dependencies/integration: `llvm-mc` object emission plus `llvm-objdump -r` relocation display; expects `R_AARCH64_ADR_PREL_LO21` and `R_AARCH64_ADR_PREL_PG_HI21`.
- Risks/study notes: the file shows what arithmetic the assembler can constant-fold into relocation addends without losing relocatability.

## `sources/llvm-project/llvm/test/MC/AArch64/adrp-annotation.s`
- Purpose: Mach-O disassembly annotation test for `adrp`.
- Important symbols/configuration: uses a `.data_region` padded by `.space 0x4124`, then checks that `adrp x0, #0x5000` is annotated as page target `0x9000`.
- Dependencies/integration: Apple triple, Mach-O object emission, and `llvm-objdump --macho`.
- Risks/study notes: narrow platform-specific coverage; useful if studying how objdump prints resolved page addresses on Mach-O.

## `sources/llvm-project/llvm/test/MC/AArch64/adrp-auth-relocation.s`
- Purpose: tests authenticated GOT-page relocation syntax on `adrp`.
- Important symbols/configuration: `adrp x0, :got_auth:sym` should emit `R_AARCH64_AUTH_ADR_GOT_PAGE`; ILP32 must reject it.
- Dependencies/integration: ELF relocation generation via `llvm-readobj -r`, plus triple-specific validation for `_ilp32`.
- Risks/study notes: clearly separates syntax acceptance from ABI support; ILP32 limitation is part of the expected behavior.

## `sources/llvm-project/llvm/test/MC/AArch64/adrp-relocation.s`
- Purpose: relocation coverage for several `adrp` relocation kinds in LP64 and ILP32.
- Important symbols/configuration: tests plain page relocations, GOT page, GOTTPREL page, and TLSDESC page forms.
- Dependencies/integration: object emission plus relocation dumping; checks both standard and `R_AARCH64_P32_*` relocation names.
- Risks/study notes: the comment explains an important design point: the assembler does not resolve these locally because final page relationships depend on link-time placement.

## `sources/llvm-project/llvm/test/MC/AArch64/adrp-relocation2.s`
- Purpose: targeted test for the `:pg_hi21_nc:` relocation modifier.
- Important symbols/configuration: single instruction `adrp x0, :pg_hi21_nc:sym` expecting `R_AARCH64_ADR_PREL_PG_HI21_NC`.
- Dependencies/integration: object relocation emission via `llvm-readobj`.
- Risks/study notes: very focused ABI test; useful as the minimal reference for this specific modifier spelling.

## `sources/llvm-project/llvm/test/MC/AArch64/alias-addsubimm.s`
- Purpose: aliasing and negative-immediate behavior tests for add/sub immediate instructions and compare aliases.
- Important symbols/configuration: contrasts default printing with `-M no-aliases`; `+no-neg-immediates` must reject syntactic forms that rely on negative-immediate rewriting.
- Dependencies/integration: assembler parsing, alias canonicalization, feature-bit `NegativeImmediates`, and printer behavior.
- Risks/study notes: this file is a compact specification for how `add #-N` rewrites to `sub #N`, and how `cmp`/`cmn` map to `subs/adds` with zero register operands.

## `sources/llvm-project/llvm/test/MC/AArch64/alias-logicalimm.s`
- Purpose: aliasing tests for logical-immediate complement forms like `bic`, `orn`, `eon`, and `bics`.
- Important symbols/configuration: uses `#~2`/`#~3` spellings and verifies canonical printing as `and`/`orr`/`eor` with complemented masks; `+no-neg-immediates` must reject complement syntax.
- Dependencies/integration: immediate parser, alias lowering, and canonical instruction printer.
- Risks/study notes: demonstrates that “negative immediates” feature control also affects bitwise complement syntaxes, not just arithmetic negatives.

## `sources/llvm-project/llvm/test/MC/AArch64/align-code.s`
- Purpose: section-alignment behavior test for AArch64 code/data sections.
- Important symbols/configuration: several custom sections use instruction contents, `.byte`, and `.balign`; expected `AddressAlignment` differs by section flags and explicit alignment.
- Dependencies/integration: object section metadata inspected with `llvm-readobj -S --sd`.
- Risks/study notes: shows executable sections default to 4-byte alignment on AArch64, while writable non-exec section `sec05` stays at alignment 1.

## `sources/llvm-project/llvm/test/MC/AArch64/align-fill-byte-zero.s`
- Purpose: regression test for `.balign <N>, 0` fill behavior on AArch64.
- Important symbols/configuration: after one `add`, `.balign 0x10, 0` should materialize zero-filled instruction words, disassembling as `udf #0x0`.
- Dependencies/integration: checks both assembly text emission and object disassembly.
- Risks/study notes: this documents target behavior for zero fill in code sections: zeros are not silently replaced with `nop`; they remain literal zero bytes.

## `sources/llvm-project/llvm/test/MC/AArch64/align.s`
- Purpose: validates `.p2align` code padding in little- and big-endian AArch64 object output.
- Important symbols/configuration: padding inserted between `mov` instructions must decode as two `nop`s before the final aligned `mov`.
- Dependencies/integration: object emission plus objdump disassembly under both `aarch64` and `aarch64_be`.
- Risks/study notes: useful for confirming that executable alignment padding is architecture-appropriate instruction fill, not raw zeros.

## `sources/llvm-project/llvm/test/MC/AArch64/arch_directive.s`
- Purpose: textual assembly output test for `.arch` and `.arch_extension` directives.
- Important symbols/configuration: enabling `+lse` via `.arch` and separately via `.arch_extension` must allow `cas`; emitted assembly should preserve directive ordering.
- Dependencies/integration: tests parser plus assembly printer rather than binary encoding.
- Risks/study notes: confirms directives are round-tripped into printed assembly, which matters for tools that re-emit parsed source.

## `sources/llvm-project/llvm/test/MC/AArch64/arm-btie.s`
- Purpose: alias-printing test for `bti`/`bti r`/`hint #32` under `+btie`, `+bti`, and no feature.
- Important symbols/configuration: with `+btie`, the preferred printed alias is `bti r`; with only `+bti`, it prints plain `bti`; without feature support it disassembles as `hint #32`.
- Dependencies/integration: assembler/disassembler alias selection driven by feature bits.
- Risks/study notes: same encoding has three textual presentations depending on enabled architectural knowledge, making this a useful printer-behavior reference.

## `sources/llvm-project/llvm/test/MC/AArch64/arm-mops-go-diagnostics.s`
- Purpose: negative diagnostics for FEAT_MOPS_GO `setgo*` instructions.
- Important symbols/configuration: destination and size registers must differ; `sp` and `xzr` are invalid in operand positions tested.
- Dependencies/integration: requires `+mops-go,+mte` feature context even for negative tests.
- Risks/study notes: documents semantic constraints beyond simple register-class parsing, especially the “registers must be different” rule.

## `sources/llvm-project/llvm/test/MC/AArch64/arm-mops-go.s`
- Purpose: positive encode/decode coverage for FEAT_MOPS_GO instructions `setgop`, `setgom`, `setgoe` and their `n`, `t`, `tn` variants.
- Important symbols/configuration: every instruction is gated by both `mops-go` and `mte`; all use post-indexed writeback syntax `[x3]!, x2!`.
- Dependencies/integration: full MC/object/objdump/re-encoding test path with `<unknown>` when features are disabled.
- Risks/study notes: opcode-family differences are isolated mostly in the second byte, making the file a good map of variant-bit layout.

## `sources/llvm-project/llvm/test/MC/AArch64/arm-poe2-tlbid-diagnostics.s`
- Purpose: negative diagnostics for `plbi` operations when optional register operands are used incorrectly.
- Important symbols/configuration: first run with `+poe2` only to ensure register-taking spellings are rejected; second run with `+poe2,+tlbid` still rejects ops that never take a register.
- Dependencies/integration: exercises feature-combination-sensitive operand validation.
- Risks/study notes: this file shows that `tlbid` expands the operand space only for some `plbi` opcodes, not uniformly across the mnemonic family.

## `sources/llvm-project/llvm/test/MC/AArch64/arm-poe2-tlbid.s`
- Purpose: positive encode/decode tests for `plbi` spellings that require both `poe2` and `tlbid`.
- Important symbols/configuration: all shown forms take an `x0` register operand even though they decode to generic `sys` instructions when features are absent.
- Dependencies/integration: full MC round-trip testing; missing `tlbid` produces semantic error rather than generic feature-missing text.
- Risks/study notes: useful for distinguishing architectural alias validation from raw system-instruction encoding, since disabled-feature disassembly still prints `sys ...`.

## `sources/llvm-project/llvm/test/MC/AArch64/arm-poe2.s`
- Purpose: broad MC coverage for FEAT_POE2 system registers and instructions, plus `tchange*` and large `plbi` alias families.
- Important symbols/configuration: includes many `mrs`/`msr` aliases for new registers, `tchangef`/`tchangeb` register and immediate forms with optional `nb`, and extensive `plbi` op variants with and without register operands and `nxs` suffixes.
- Dependencies/integration: assembler/disassembler/objdump round-trip under `+poe2`; disabled-feature paths often disassemble as raw `sys`/unknown encodings while assembler errors mention specific aliases.
- Risks/study notes: this is mostly a table-driven conformance corpus. It is valuable for register-name spellings and encoding bytes, but not for behavior; pair it with diagnostics files for operand rules.

## `sources/llvm-project/llvm/test/MC/AArch64/arm-tev.s`
- Purpose: positive MC coverage for FEAT_TEV instructions `tenter` and `texit`.
- Important symbols/configuration: tests immediate form `tenter #32`, optional `nb` modifier, and `texit` with/without `nb`.
- Dependencies/integration: standard feature-gated assembler/disassembler/object round-trip.
- Risks/study notes: small but complete for the visible TEV instruction surface in this prompt.

## `sources/llvm-project/llvm/test/MC/AArch64/arm32-elf-relocs.s`
- Purpose: large ILP32 ELF relocation conformance test covering arithmetic, TLS, ADRP, load/store, and literal data relocations.
- Important symbols/configuration: checks printed syntax and emitted `R_AARCH64_P32_*` relocations for `:lo12:`, `:dtprel_lo12:`, `:tprel_lo12:`, `:tlsdesc_lo12:`, GOT/ADRP forms, and `.hword`/`.word` symbol references.
- Dependencies/integration: `llvm-mc` for ILP32 target, `llvm-objdump -r` for relocation inspection, and one encoding-level fixup check for a non-TLS `ldr q`.
- Risks/study notes: this file is effectively a relocation catalog for AArch64 ILP32 syntax. It is dense but high-value for ABI/toolchain work because it shows both accepted assembler spellings and exact relocation names.

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-adr.s`
- Purpose: Darwin-style `arm64` syntax test for `adr`/`adrp`, including fixup generation and invalid offset diagnostics.
- Important symbols/configuration: immediate encodings for `#0` and `#1`, symbolic targets, and reserved-word-like labels (`lsl`, `ror`, `uxtb`) that must still parse as symbols in this context.
- Dependencies/integration: `llvm-mc -show-encoding` output plus separate stderr checks for out-of-range or non-encodable immediates.
- Risks/study notes: useful for understanding parser disambiguation and fixup kinds `fixup_aarch64_pcrel_adr_imm21` vs `fixup_aarch64_pcrel_adrp_imm21`.
