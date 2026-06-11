## `sources/llvm-project/llvm/test/MC/AArch64/arm64-memory.s`
- Purpose: exhaustive MC encoding regression for AArch64 scalar/vector memory forms on Darwin, covering indexed, unscaled, unprivileged, pre/post-indexed, register-offset, literal, exclusive/acquire-release, pair loads/stores, and assembler aliasing to `ldur/stur`.
- Important symbols/config: `foo:` is the only local label used both as a literal target and as a base for relocation-style pageoff operands like `_foo@PAGEOFF`; the test runs with `llvm-mc -triple arm64-apple-darwin -show-encoding` and validates exact encodings with `FileCheck`.
- Dependencies: assembler parser/encoder, Darwin-specific modifier parsing (`@PAGEOFF`), system register naming for prefetch operands, and FileCheck bit-pattern matching (`0bAAAA...`) for relocatable fields.
- Integration role: broad regression net for the AArch64 MC layer, especially operand parsing and instruction selection between scaled `ldr/str` and unscaled `ldur/stur` aliases for negative or unaligned immediates.
- Risks: very brittle to pretty-printing or mnemonic canonicalization changes; alias tests can fail if assembler preference rules shift; pageoff checks only validate encoding shape, not relocation objects.
- Study notes: the final alias block is the key semantic part: plain `ldr/str` syntax is expected to lower to unscaled encodings when the offset is negative or misaligned.

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-nv-cond.s`
- Purpose: verifies that the `nv` condition code is accepted and encoded for a small set of conditional instructions, including branch, compare, select, and FP select.
- Important symbols/config: uses `-triple arm64 -mattr=neon`; `fcsel` needs FP/NEON enabled, while `csel`, `ccmp`, and `b.nv` exercise integer/branch condition parsing.
- Dependencies: AArch64 condition-code parser and encoder, plus canonical pretty-printing of `nv`.
- Integration role: guards acceptance of an uncommon condition code that could be rejected by parser cleanup or enum normalization.
- Risks: narrow surface area; does not prove runtime meaning, only parser/encoding support.
- Study notes: all checks are exact encodings, so this is primarily a syntax/bitfield regression rather than a semantic one.

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-optional-hash.s`
- Purpose: checks parser tolerance for omitted `#` markers and other optional syntactic sugar in immediates, shifts, extends, barriers, and memory operands.
- Important symbols/config: examples include `add sp, sp, 32`, `adds x3, x4, 1024, lsl 12`, `uxtx 0`, `dmb 3`, and bracketed memory operands without `#`.
- Dependencies: AArch64 operand parser normalization and constant-expression handling (`(0x54321) >> 16`).
- Integration role: protects assembler compatibility with looser accepted syntax while still canonicalizing output to the standard printed form.
- Risks: mostly parser-facing; failures may come from formatting changes rather than encoding bugs.
- Study notes: the `CHECK-COUNT-2` lines show two equivalent constant-expression spellings must collapse to the same `movz` encoding.

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-separator.s`
- Purpose: validates AArch64’s multi-character statement separator `%%` in the lexer/parser.
- Important symbols/config: one source line contains `mov x0, x1 %% mov x1, x0`; checks only require that both instructions appear separately with encodings.
- Dependencies: lexer statement-splitting for Darwin ARM64 assembly syntax and normal emission through `llvm-mc`.
- Integration role: catches tokenizer regressions that would merge or truncate adjacent statements on one line.
- Risks: formatting-sensitive; the label check is minimal and does not stress nested/commented separators.
- Study notes: this is a pure parsing test, not an opcode test.

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-simd-ldst.s`
- Purpose: very large coverage test for AdvSIMD/NEON structured load/store syntax and encodings, including multiple structures (`ld1/st1` through `ld4/st4`), post-increment forms, replicate loads (`ld1r`-`ld4r`), lane loads/stores, and verbose ARM syntax equivalents.
- Important symbols/config: runs with `-mattr=neon -output-asm-variant=1 -show-encoding`; labels partition cases (`_ld1st1_multiple`, `_ld2st2_multiple`, `ld3r`, `_ld1`, `verbose_syntax`, etc.).
- Dependencies: NEON parser, register-list parser, lane-index parser, post-index immediate/register handling, printer variant 1 formatting, and encoder support for many structured memory opclasses.
- Integration role: core regression suite for one of the densest AArch64 syntax areas; also verifies that compact dotted syntax and verbose `{ vN.T }` syntax round-trip to the same encodings.
- Risks: highly brittle to printer whitespace/case changes; sheer size makes maintenance expensive and obscures isolated failures; coverage is wide but mostly positive-path.
- Study notes: the file is organized by operand family. The repeated verbose-syntax block is important because it proves alternate accepted spellings, not new instruction classes.

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-small-data-fixups.s`
- Purpose: validates Mach-O relocations for small-width data differences involving symbols in `.byte` and `.short` expressions.
- Important symbols/config: `foo`, `bar`, and `baz` define data; `foo - bar` is emitted into 8-bit and 16-bit fields; test runs `llvm-mc -filetype=obj` then `llvm-readobj -r`.
- Dependencies: Darwin Mach-O object writer, relocation selection for subtractor/unsigned relocation pairs, and section offset accounting.
- Integration role: protects linker-facing object emission for symbol-difference expressions in small data fields.
- Risks: relocation layout is target-format specific and brittle to emitter changes; no positive linkage/runtime validation beyond relocation table contents.
- Study notes: both `.byte` and `.short` generate paired `ARM64_RELOC_SUBTRACTOR` + `ARM64_RELOC_UNSIGNED`, differing only by relocation offset/length metadata.

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-spsel-sysreg.s`
- Purpose: checks valid and invalid system-register uses around `SPSel`, `DAIFSet`, and `ESR_EL1`.
- Important symbols/config: uses `not llvm-mc` so the file intentionally mixes successful encodings with later diagnostics; valid cases cover `msr` immediate, `msr` register, and `mrs`.
- Dependencies: system register tables, writable/readable classification, immediate-range validation for pstate-like operands, and diagnostic text.
- Integration role: regression test for operand-kind discrimination between pstate immediates and ordinary system registers.
- Risks: error strings are exact-match sensitive; only a few system registers are sampled.
- Study notes: `DAIFSet` accepts an immediate but is not readable; `ESR_EL1` is readable/writable as a system register but does not accept immediate form.

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-system-encoding.s`
- Purpose: large system-instruction and system-register encoding suite, including barriers, `sys/sysl`, `msr/mrs`, debug registers, generic `S<op0>_<op1>_C...` aliases, v8.3-era registers, and some expected diagnostics.
- Important symbols/config: dual RUN lines compare baseline and `-mattr=+ccidx` output (`CHECK` vs `CHECK-V83`); the file also uses `not llvm-mc` to capture intentional errors such as invalid `c16` and writes to readonly registers.
- Dependencies: AArch64 system-register name tables, feature gating, canonical name printing (`CurrentEL`), barrier immediate/name aliases, generic system-instruction operand parsing, and debug-register encodings.
- Integration role: central regression surface for privileged/system namespace support in the MC layer; also verifies feature-conditional exposure of newer registers like `CCSIDR2_EL1`.
- Risks: very formatting-sensitive and table-driven; changes to canonical capitalization or register aliases can trigger widespread failures; positive coverage dominates, so edge-case diagnostics are selective.
- Study notes: this file is effectively a snapshot of the assembler’s system-register database. The `CHECK-V83` split shows how feature flags expose extra names without changing baseline behavior.

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-tls-modifiers-darwin.s`
- Purpose: verifies Darwin TLS page/pageoff modifier parsing and pretty-printing for TLV references.
- Important symbols/config: uses `_var@TLVPPAGE` and `_var@TLVPPAGEOFF` with `adrp`, `ldr`, and `add`; target is `arm64-apple-ios7.0`.
- Dependencies: Darwin-specific TLS relocation modifier parsing and instruction printers.
- Integration role: protects Apple TLS syntax acceptance in the assembler frontend.
- Risks: checks are printer-oriented and do not inspect emitted relocations/object data.
- Study notes: the `adrp` check intentionally matches truncated printed spelling `_var@TLVPPAG`, reflecting current canonical output behavior.

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-v128_lo-diagnostics.s`
- Purpose: negative test for invalid vector-lane operands involving high register numbers in scalar-by-element multiply instructions.
- Important symbols/config: all three instructions are expected to fail under `-mattr=neon`, each with `error: invalid operand for instruction`.
- Dependencies: NEON operand validation for element forms and shape compatibility between vector/scalar destinations and lane sources.
- Integration role: ensures the assembler rejects malformed lane-operand combinations rather than silently reinterpreting them.
- Risks: diagnostics are generic, so the exact rejected condition is not documented by the test.
- Study notes: the file name suggests `v128_lo`/lane constraints; the visible assertions only prove rejection, not which structural rule caused it.

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-variable-exprs.s`
- Purpose: object-generation smoke test for symbol aliases and variable expressions in AArch64 Mach-O assembly.
- Important symbols/config: defines aliases such as `b = a`, `d2 = d`, `d3 = d + 4`, `e = a + 4`, `f = g`; mixes `.data`, `.text`, and `__DWARF,__debug_frame`.
- Dependencies: assembler expression evaluator, absolute/symbol alias handling, global symbol export of aliases, section-relative symbol resolution, and object writer support for DWARF section expressions.
- Integration role: protects non-instruction assembly semantics, especially alias binding before definition and cross-section expression materialization.
- Risks: there are no FileCheck assertions, so success criteria are “assembles without error”; regressions in exact symbol table layout would not be caught here.
- Study notes: `d2 = d` before `d` is visibly testing forward aliasing; the `debug_frame` use shows expressions must remain usable outside normal text/data sections.

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-vector-lists.s`
- Purpose: validates vector register list range syntax like `{v0.8B-v3.8B}` and rejects malformed list/range spellings.
- Important symbols/config: positive cases expand `ST4` range syntax into explicit four-register lists; negative cases cover wrong vector count, mixed separators, mismatched suffixes, and incomplete ranges.
- Dependencies: register-list parser, suffix consistency checks, and diagnostic text.
- Integration role: covers a convenience syntax layer on top of structured vector memory instructions.
- Risks: narrow opcode coverage (`ST4` only), but good parser-focused negative coverage.
- Study notes: the main behavior under test is syntactic expansion of ranges, not the store instruction itself.

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-verbose-vector-case.s`
- Purpose: checks that verbose vector element suffixes are case-insensitive for `pmull`/`pmull2`.
- Important symbols/config: uses lower-case and upper-case `h/b/q/d` suffix spellings under `-mattr=crypto`; both forms must print back canonically in lower-case with identical encodings.
- Dependencies: crypto extension gating, vector-type parser, and case normalization in the printer.
- Integration role: parser usability regression for one crypto instruction family.
- Risks: tiny scope; does not generalize case-insensitivity across all vector instructions.
- Study notes: the duplicated check blocks are intentional: same opcodes, different input case.

## `sources/llvm-project/llvm/test/MC/AArch64/arm64_32-compact-unwind.s`
- Purpose: verifies compact unwind section layout for the `arm64_32` ILP32 target.
- Important symbols/config: uses `.cfi_startproc/.cfi_endproc` around a trivial `_test_compact_unwind` and inspects raw `__LD,__compact_unwind` bytes with `llvm-objdump -s`.
- Dependencies: AArch64_32 object writer, CFI-to-compact-unwind lowering, Mach-O section emission, and ILP32 pointer-size handling.
- Integration role: regression for ABI-sensitive unwind metadata encoding on the non-LP64 Apple ARM variant.
- Risks: raw byte checks are brittle and opaque; only the simplest no-frame function is covered.
- Study notes: the comment states the key invariant: address references in compact unwind become pointer-sized in ILP32 mode.

## `sources/llvm-project/llvm/test/MC/AArch64/arm64e-authenticated-pointer-reloc.s`
- Purpose: validates assembly syntax, section data encoding, and relocation records for arm64e authenticated pointer relocations in Mach-O.
- Important symbols/config: `.quad _gN@AUTH(...)` forms cover IA/IB/DA/DB keys, discriminator immediates, optional `addr`, symbol names with spaces, and addends like `(_g4 + 7)`.
- Dependencies: arm64e pointer-auth syntax parser, Mach-O `ARM64_RELOC_AUTHENTICATED_POINTER` emission, addend packing into section data, and `llvm-readobj --expand-relocs --section-data`.
- Integration role: ABI-critical coverage for authenticated pointer constants in data sections.
- Risks: exact raw section bytes and relocation ordering are highly format-specific; the test samples only `.quad` data relocations, not instruction relocations.
- Study notes: each authenticated pointer occupies one relocation plus encoded inline metadata/addend bits in the 64-bit constant payload.

## `sources/llvm-project/llvm/test/MC/AArch64/arm64e-subtype.s`
- Purpose: checks that an `arm64e` object gets the correct Mach-O CPU subtype/caps in the header.
- Important symbols/config: trivial `_foo: ret` body; `llvm-objdump --macho -d -p` is used to inspect both disassembly and Mach header.
- Dependencies: target triple `arm64e-apple-ios`, Mach-O header emission, and objdump header decoding.
- Integration role: protects object-file identity for arm64e, which matters for downstream linker/loader behavior.
- Risks: minimal functional coverage beyond header tagging.
- Study notes: the critical assertion is `cpusubtype E PAC00`, not the `ret` instruction.

## `sources/llvm-project/llvm/test/MC/AArch64/arm64e.s`
- Purpose: feature-gating test for pointer authentication instructions.
- Important symbols/config: same `pacia x0, x1` line is assembled once for generic `arm64--` expecting failure, and once for `arm64e--` expecting success and exact encoding.
- Dependencies: target-feature inference from triple (`pa` availability) and instruction matcher gating.
- Integration role: ensures arm64e enables PA instructions while generic arm64 still rejects them by default.
- Risks: only one PA instruction is sampled.
- Study notes: the error text explicitly names the required feature: `instruction requires: pa`.

## `sources/llvm-project/llvm/test/MC/AArch64/arm64ec-disallowed-regs.s`
- Purpose: warning-only diagnostic suite for registers disallowed under the Windows ARM64EC ABI.
- Important symbols/config: runs once as `arm64ec-pc-windows-msvc` expecting warnings and once as plain `aarch64-windows-msvc` expecting none; samples forbidden GPRs (`x13/x14/x23/x24/x28` and `w*`) and SIMD registers (`v16`-`v31`) through many operand spellings.
- Dependencies: ARM64EC target-specific register policy, register-name canonicalization across `x/w/b/h/d/q/v` views, and warning emission without blocking assembly.
- Integration role: enforces ABI register restrictions at assembly time for mixed-ABI Windows targets.
- Risks: warnings are textual and operand-form sensitive; does not verify object emission or runtime calling-convention correctness.
- Study notes: the checks intentionally mention different register classes (`D16`, `Q17`, `B17`) depending on how the same architectural register is referenced in the instruction.

## `sources/llvm-project/llvm/test/MC/AArch64/arm64ec.s`
- Purpose: smoke test that the ARM64EC triple produces COFF ARM64EC output and basic instruction assembly succeeds.
- Important symbols/config: assembles `add x0, x1, x2` to an object and inspects with `llvm-objdump -d -r`.
- Dependencies: ARM64EC COFF backend, triple handling, and disassembler labeling (`file format coff-arm64ec`).
- Integration role: minimal end-to-end confirmation that the target exists and emits the expected file format.
- Risks: extremely shallow; no ARM64EC-specific relocations or diagnostics are exercised here.
- Study notes: pair this with `arm64ec-disallowed-regs.s` for the actual target-specific policy coverage.

## `sources/llvm-project/llvm/test/MC/AArch64/arm64v8.1-diagno-predicate.s`
- Purpose: negative feature-predicate test proving LSE-only instructions are rejected when `-mattr=-lse` overrides `armv8.1a`.
- Important symbols/config: single instruction `casa w5, w7, [x20]`; run line uses `-mattr=armv8.1a -mattr=-lse`.
- Dependencies: feature predicate resolution and diagnostic caret reporting.
- Integration role: guards against accidentally treating architecture version as implicitly enabling a disabled subfeature.
- Risks: only one instruction and one feature combination are covered.
- Study notes: the essential behavior is precedence of explicit `-lse` disablement over broader architecture enables.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.1a-atomic.s`
- Purpose: broad encoding and diagnostic suite for ARMv8.1-A LSE atomics: `CAS*`, `LD<op>`, `ST<op>` aliases, `SWP*`, and `CASP`.
- Important symbols/config: runs with `-mattr=+v8.1a -show-encoding`; positive checks span 8/16/32/64-bit forms and acquire/release variants; negative checks cover wrong base register class, mismatched operand widths, forbidden `xzr` base, and `casp` even/odd pair rules.
- Dependencies: LSE instruction matcher, register-pair validation logic, alias lowering for `stadd`/`stclr`-style mnemonics, and exact diagnostic wording.
- Integration role: central regression coverage for the MC layer’s v8.1 atomic instruction support.
- Risks: formatting-sensitive, and alias coverage is encoding-focused rather than semantic; no feature-disable path here.
- Study notes: the `casp` block is especially valuable because it tests structural register-pair constraints, not just opcode encoding.

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.1a-lor.s`
- Purpose: verifies ARMv8.1 LOR instructions and registers: load-acquire/store-release variants (`ldlar*`, `stllr*`) plus `LOR*` system registers.
- Important symbols/config: positive encodings under `-mattr=+v8.1a`; negative cases reject wrong base register classes, wrong destination widths, immediate MSR forms, writing readonly `LORID_EL1`, and malformed `mrs`.
- Dependencies: LOR feature gating, system-register tables, exclusive/acquire-release instruction matcher, and diagnostics.
- Integration role: covers a less-common architectural extension that spans both memory ops and privileged register namespace.
- Risks: small matrix compared with main system-register tests; relies on exact error text.
- Study notes: this file complements `arm64-system-encoding.s` by feature-gating a newer register family rather than testing the baseline namespace.
