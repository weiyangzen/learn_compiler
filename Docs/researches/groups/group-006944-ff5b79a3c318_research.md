## `sources/llvm-project/llvm/test/MC/Sparc/sparc64-ctrl-instructions.s`
- Purpose: exhaustive MC encoding test for SPARC64 control-flow and conditional-move families. It validates integer branches, annul and prediction modifiers, floating-point branches, register-conditional branches, synthetic return spelling, and conditional integer/FP moves against exact emitted bytes.
- Important symbols/configuration: `! RUN: llvm-mc %s -triple=sparc64-unknown-linux-gnu -show-encoding | FileCheck %s`; label `.BB0`; condition-code domains `%icc`, `%xcc`, `%fcc0..%fcc3`; mnemonics include `b*`, `fb*`, `mov*`, `fmovs*`, `br*`, `movr*`, `fmovr*`, and `return %i7 + 8` checked as `rett`.
- Dependencies: depends on SPARC64 assembler parsing, alias canonicalization in printed assembly, branch-displacement fixup formatting (`A` placeholders), and FileCheck matching of normalized output.
- Integration role: acts as a regression matrix for the Sparc backend’s asm matcher + encoder, especially around modifier folding like `,a`, `,pn`, `,pt`, `%asi`-free branch forms, and alternate spellings like `movre`/`movrz`, `fb`/`fba`.
- Risks: very brittle to printer changes; duplicated expectations intentionally test aliases but make maintenance noisy; broad coverage here can hide missing negative tests for illegal modifier combinations or unsupported `%fcc` values.
- Study notes: read this as a catalog of encoding bitfields by condition-code class. The repeated `0b0100...` / `0b0110...` patterns show how prediction and CC-domain bits move independently from branch condition bits.

## `sources/llvm-project/llvm/test/MC/Sparc/sparcv8-instructions.s`
- Purpose: small SPARCv8 encoding check for floating-point compare instructions and their exception-signaling variants.
- Important symbols/configuration: `-triple=sparc`; checks `fcmps/fcmpd/fcmpq` and `fcmpes/fcmped/fcmpeq` with exact encodings.
- Dependencies: `llvm-mc` SPARC v8 instruction definitions and the printer used by `-show-encoding`.
- Integration role: verifies baseline FP compare opcode selection before v9-specific extensions complicate the instruction space.
- Risks: narrow coverage only covers one operand pattern and no diagnostics; regressions in register parsing or alternate spellings would not be caught.
- Study notes: useful as a minimal example of how scalar width and exception behavior are encoded in the low opcode bits.

## `sources/llvm-project/llvm/test/MC/Sparc/sparcv9-asi-names.s`
- Purpose: verifies that SPARCv9 ASI symbolic names, both short and long forms, map to the same encoded ASI values in `casxa` memory atomic forms.
- Important symbols/configuration: `-triple=sparcv9`; two groups labeled `!! Short names` and `!! Long names`; ASIs like `#ASI_N`, `#ASI_NUCLEUS`, `#ASI_PRIMARY_NOFAULT_LITTLE`; canonical output sometimes prints alias mnemonics `casx`/`casxl`.
- Dependencies: depends on the assembler’s ASI-name table, expression parsing for `#ASI_*`, and pretty-printer normalization.
- Integration role: regression coverage for symbolic ASI parsing, which is ABI/tooling relevant because ASI tags affect memory-space semantics.
- Risks: only atomic `casxa` is exercised, so ASI name bugs in other instruction classes could slip through; canonical print aliases may obscure source-vs-output differences.
- Study notes: the file is mainly a name-resolution table encoded as tests. Matching short and long forms to identical bytes is the key behavior.

## `sources/llvm-project/llvm/test/MC/Sparc/sparcv9-atomic-instructions.s`
- Purpose: validates a small set of SPARCv9 atomic and memory-ordering instructions.
- Important symbols/configuration: `-triple=sparcv9`; checks `membar` with numeric and symbolic flag combinations plus `swapa` and `ldstuba` with `%asi`.
- Dependencies: assembler support for `membar` bitmask syntax, named membar flags, and alternate-space memory op encodings.
- Integration role: anchors backend behavior for atomic primitives and their textual flag decomposition, which matters to both codegen and hand-written assembly.
- Risks: no negative cases for illegal `membar` flag mixes or out-of-range immediates; only `%asi` register form is covered for the memory ops.
- Study notes: the `membar` lines show how LLVM prints numeric masks back into canonical symbolic flag sets.

## `sources/llvm-project/llvm/test/MC/Sparc/sparcv9-instructions.s`
- Purpose: broad compatibility test showing which mnemonics are rejected under SPARC v8 but accepted or feature-gated under SPARCv9, with exact printed canonical forms and encodings for accepted v9 instructions.
- Important symbols/configuration: dual RUN lines, `not llvm-mc ... -triple=sparc` with `V8` error checks and `llvm-mc ... -triple=sparcv9` with `V9` encoding checks; covers arithmetic aliases (`addc`→`addx`, `subc`→`subx`), wider loads/stores (`lduw`, `ldsw`, `ldx`, `ldq`), ASI-tagged accesses, privileged register ops `wrpr/rdpr`, `rd`/`wr` special registers, `prefetch/prefetcha`, and trap-control ops `done/retry/saved/restored`.
- Dependencies: SPARC feature gating, alias mapping, expression evaluation in immediates like `(130+1)`, ASI parsing, and error-message stability.
- Integration role: key cross-version contract test for the assembler frontend; it verifies both acceptance/rejection and canonical output spelling across many v9-only instruction families.
- Risks: error text and column positions are brittle; coverage is wide but mostly positive for v9, so malformed operand variants inside each family are not exercised here; alias canonicalization can change expected text frequently.
- Study notes: this file is best read as a v8/v9 delta map. The `V8` checks tell you which functionality is feature-gated versus completely unknown to v8 parsing.

## `sources/llvm-project/llvm/test/MC/Sparc/sparcv9-synthetic-instructions.s`
- Purpose: tests SPARCv9 synthetic-instruction lowering, especially `setx`, `setuw`, and `setsw`, and confirms those synthetics are unavailable in v8 mode.
- Important symbols/configuration: dual `V8`/`V9` RUN lines; constants cover tiny immediates, full 32-bit values, full 64-bit values, arithmetic expressions, and relocatable expressions like `(.BB1-.BB0)` and `.`; output checks verify multi-instruction expansions using `sethi`, `or`, `sllx`, and `sra`.
- Dependencies: assembler synthetic expander, constant-range analysis, relocation expression handling (`%hi/%lo/%hh/%hm`), and v9 feature gating.
- Integration role: validates frontend macro expansion rules that hand-written assembly may depend on, especially 64-bit constant materialization.
- Risks: expansion policy is printer-sensitive and can change if the backend chooses shorter encodings; no object-level relocation checks here, only textual expansion.
- Study notes: this file is the clearest view of LLVM’s heuristic ladder for constant materialization: small signed immediates collapse to `mov`, 32-bit values use `sethi/or`, and true 64-bit values use split high/high-mid plus `sllx`.

## `sources/llvm-project/llvm/test/MC/SystemZ/asm-match.s`
- Purpose: debug-only matcher trace test for the SystemZ assembler, ensuring operand debug dumps and match-class reporting are correct under assertions builds.
- Important symbols/configuration: `// REQUIRES: asserts`; `llvm-mc -debug-only=asm-matcher`; checks matcher logs for opcodes like `SLLG`, `LLILL`, `LGR`, `LG`, `STMG`, `MVC`, `MVCK`, `J`, `BRASL`, plus the final pretty-printed assembly.
- Dependencies: LLVM built with assertions/debug logging, SystemZ asm matcher instrumentation, and stable operand pretty-print classes like `MCK_GR64`, `MCK_BDXAddr64Disp20`, `ImmTLS`.
- Integration role: this is not an encoding test; it validates internal matcher diagnostics that help debug tablegen-generated assembler matching behavior.
- Risks: extremely brittle to internal debug text changes; provides no coverage in release builds; failures may reflect logging churn rather than semantic regressions.
- Study notes: useful for understanding how LLVM classifies SystemZ operands internally, especially memory forms and TLS immediates.

## `sources/llvm-project/llvm/test/MC/SystemZ/directive-insn-vector.s`
- Purpose: tests `.insn` directive support for SystemZ vector instruction formats and confirms that raw encoded directives disassemble back to expected vector mnemonics.
- Important symbols/configuration: object-generation pipeline `llvm-mc ... -filetype=obj | llvm-objdump --mcpu=z14 -d`; covers `.insn` formats `vrv`, `vri`, `vrx`, `vrs`, `vrr`, `vsi`; examples include `vgef`, `vftci`, `vl`, `vlgvb/vlgvg`, `vlr`, `wfchdbs`, `vlrl`.
- Dependencies: `.insn` parser, format-specific operand packing, vector register parsing, and disassembler correctness for z14.
- Integration role: regression coverage for “escape hatch” assembly authoring via `.insn`, important for bring-up or unsupported mnemonic cases.
- Risks: only positive examples; format coverage is partial; reliance on objdump output ties test behavior to disassembler canonicalization.
- Study notes: compare the format tag (`vrr`, `vrx`, etc.) with operand order to understand the encoding template each directive expects.

## `sources/llvm-project/llvm/test/MC/SystemZ/directive-insn.s`
- Purpose: broad `.insn` directive coverage for many scalar SystemZ instruction formats, including PC-relative immediates, GR/FP mixes, and memory forms.
- Important symbols/configuration: same `llvm-mc | llvm-objdump` structure; formats include `e`, `ri`, `rie`, `ril`, `rilu`, `ris`, `rr`, `rre`, `rrf`, `rrs`, `rs`, `rsi`, `rse`, `rsy`, `rx`, `rxe`, `rxf`, `rxy`, `s`, `si`, `siy`, `sil`, `ss`, `sse`, `ssf`; comments note GAS-compatible PC-relative interpretation for several immediates.
- Dependencies: `.insn` directive dispatcher, per-format operand validation, label resolution, and disassembler canonical output.
- Integration role: central low-level conformance test for direct encoding support, which is important when users need opcodes before mnemonic support or want exact format control.
- Risks: easy to break with disassembler spelling changes; format names are only tested with representative instructions, not exhaustive edge cases.
- Study notes: the comments about GAS are significant: LLVM intentionally mirrors GNU assembler semantics for some immediate fields that are treated as PC-relative.

## `sources/llvm-project/llvm/test/MC/SystemZ/fixups-bad-z13.s`
- Purpose: negative test ensuring certain z13 vector instructions reject unsupported absolute-address fixups in object emission.
- Important symbols/configuration: `not llvm-mc -triple s390x-unknown-unknown -mcpu=z13 -filetype=obj`; instructions `vleg`, `vleih`, `vleif`, `vrepi` with symbol `src`; all expect `error: Unsupported absolute address`.
- Dependencies: SystemZ fixup validation during object writing, not just parser acceptance.
- Integration role: guards relocation-layer behavior for vector immediates/address operands that cannot legally encode absolute symbolic references.
- Risks: only checks one error class; does not prove legal relocatable forms work.
- Study notes: this distinguishes parser validity from fixup legality. The assembly syntax is accepted far enough to produce a relocation decision, then rejected.

## `sources/llvm-project/llvm/test/MC/SystemZ/fixups-out-of-range-01.s`
- Purpose: verifies range checking for symbolic displacement fixups in classic 12-bit and 20-bit address forms.
- Important symbols/configuration: `la %r1, b-a(%r1)` must exceed unsigned-12 range; `lay %r1, d-c(%r1)` must exceed signed-20 range; later `lay %r1, b-a(%r1)` is explicitly in range; `.comm` sizes set exact symbol distances.
- Dependencies: assembler expression folding, range validation for displacement fixup kinds, and deterministic common-symbol sizing.
- Integration role: regression test for out-of-range diagnostics produced from symbol differences, not just numeric immediates.
- Risks: depends on exact object layout implied by `.comm` sizes; if section-placement semantics changed, expected distances would shift.
- Study notes: this is a compact example of using symbol allocation sizes to synthesize specific displacement magnitudes.

## `sources/llvm-project/llvm/test/MC/SystemZ/fixups-out-of-range-02.s`
- Purpose: checks PC-relative fixup range enforcement for halfword-scaled branch/immediate fields of several widths.
- Important symbols/configuration: `-mcpu=zEC12`; comments split cases into 12-bit, 24-bit, 16-bit, and note lack of >32-bit support; uses `.space` to place labels just beyond allowed ranges for `bprp` and `cij`.
- Dependencies: PC-relative fixup computation, halfword scaling, instruction-specific signed bounds, and exact code-size accounting.
- Integration role: protects correctness of branch/immediate validation where architecture encodes offsets in units of 2 bytes rather than raw bytes.
- Risks: sensitive to instruction size assumptions; the “32-bit unsupported” comment means there is an acknowledged validation gap not covered here.
- Study notes: the checked numeric bounds reveal the actual scaled representable intervals, e.g. `-4096..4094` rather than symmetric byte counts.

## `sources/llvm-project/llvm/test/MC/SystemZ/fixups-zEC12.s`
- Purpose: tests zEC12-specific relocation/fixup generation for newer branch formats `bpp` and `bprp`, including `@PLT` variants.
- Important symbols/configuration: two RUN pipelines, one with `--show-encoding` and one with `llvm-readobj -r`; fixup kinds `FK_390_PC16DBL`, `FK_390_PC12DBL`, `FK_390_PC24DBL`; relocations `R_390_PC16DBL`, `R_390_PLT16DBL`, `R_390_PLT12DBL`, `R_390_PLT24DBL`; symbols `branch`, `target`.
- Dependencies: encoder placeholder emission, fixup-kind selection, relocation lowering, and readobj output.
- Integration role: ABI-relevant test for branch relocation semantics on zEC12-era instructions.
- Risks: narrow to a few relocation suffixes; assumes printed fixup offsets remain stable.
- Study notes: useful for mapping fixup-kind names to ELF relocation names and byte offsets inside the instruction.

## `sources/llvm-project/llvm/test/MC/SystemZ/fixups.s`
- Purpose: large relocation and fixup conformance suite for SystemZ, spanning PC-relative branches/calls, GOT/PLT/TLS relocations, symbolic displacements across many address forms, immediate fixups of multiple widths, and data relocations.
- Important symbols/configuration: multiple RUN lines for `--show-encoding`, `llvm-readobj -r`, `llvm-readelf -s`, and `llvm-objdump -d`; covers `larl`, `brasl`, `bras`, many displacement classes (`BD12`, `BD20`, `BDX12`, `BDX20`, `BD12L4`, `BD12L8`, `BDR12`, `BDV12`), immediate fixups `U8/S8/U16/S16/U32/S32`, GOT/PLT/TLS suffixes like `@got`, `@plt`, `@indntpoff`, `@ntpoff`, `@dtpoff`, `@tlsldm`, `@tlsgd`.
- Dependencies: assembler fixup creation, ELF relocation lowering, TLS relocation typing, disassembler output for resolved local deltas, and symbol table typing for TLS symbols.
- Integration role: this is the main ABI-facing MC regression file for SystemZ relocations. It links assembler syntax, internal fixup kinds, object relocations, and final disassembly.
- Risks: very brittle and dense; any relocation naming or offset change breaks many checks; only visible source-side coverage, not linker resolution behavior.
- Study notes: the inline section headers are a practical taxonomy of SystemZ operand/fixup classes. This file is the best prompt-local reference for how LLVM names and lowers each fixup family.

## `sources/llvm-project/llvm/test/MC/SystemZ/gnu-attributes-invalid.s`
- Purpose: negative parser test for `.gnu_attribute` handling on SystemZ.
- Important symbols/configuration: `not llvm-mc -triple s390x`; checks malformed syntax, unknown tag/value pairings, and trailing junk after a valid-looking directive.
- Dependencies: target-specific `.gnu_attribute` parser and exact diagnostic wording.
- Integration role: prevents silent acceptance of malformed attribute metadata that would affect ELF object annotations.
- Risks: only tests a single recognized tag space; diagnostic text changes can cause churn.
- Study notes: the file implies SystemZ only recognizes a constrained set of attribute tag/value combinations, not arbitrary GNU attributes.

## `sources/llvm-project/llvm/test/MC/SystemZ/gnu-attributes.s`
- Purpose: positive round-trip test for a valid SystemZ `.gnu_attribute` directive in both textual asm emission and object contents.
- Important symbols/configuration: `-filetype=asm` and `-filetype=obj` RUN lines; attribute is `.gnu_attribute 8, 2`; object check disassembles the `.gnu.attributes` section bytes.
- Dependencies: attribute emission into ELF `.gnu.attributes`, asm pretty-printing, and objdump byte display.
- Integration role: confirms MC layer writes the target attribute in the expected ELF encoding, not just reprints source text.
- Risks: only one attribute/value pair covered; byte-level section checks are sensitive to format-version changes.
- Study notes: the object-byte dump shows actual GNU attributes section layout, not just the directive surface syntax.

## `sources/llvm-project/llvm/test/MC/SystemZ/insn-bad-z13.s`
- Purpose: massive negative test suite for z13/arch11 SystemZ instruction validation, covering unsupported feature gates, operand range checks, address-form restrictions, register-pair constraints, and arity errors.
- Important symbols/configuration: dual RUN lines for `-mcpu=z13` and `-mcpu=arch11`; checks feature names like `miscellaneous-extensions-2`, `message-security-assist-extension7/8`, `guarded-storage`, `vector-packed-decimal`, `vector-enhancements-1`, `test-pending-external-interrupt`; includes many vector, crypto, decimal, guarded-storage, and conversion instructions.
- Dependencies: tablegen-generated operand validators, feature predicates, addressing-mode matchers, and exact error diagnostics.
- Integration role: hardens the assembler frontend against accepting illegal z13-era encodings or misclassifying operand failures.
- Risks: sheer size makes it hard to maintain and easy to mask duplicated coverage; mostly syntax/validation oriented, not semantic encoding tests; very sensitive to wording changes.
- Study notes: this file is best used as an operand-rule reference. Repeated patterns reveal common validator families: lane-index bounds, displacement bounds, vector-addressing prohibitions, and register-pair requirements.

## `sources/llvm-project/llvm/test/MC/SystemZ/insn-bad-z14.s`
- Purpose: negative validation suite for z14/arch12 additions, especially new feature gates and tightened operand checks beyond z13.
- Important symbols/configuration: checks feature requirements such as `deflate-conversion`, `message-security-assist-extension9`, `miscellaneous-extensions-3`, `enhanced-sort`, `vector-enhancements-2`, `vector-packed-decimal-enhancement`; also validates ranges for immediate/displacement fields and register-pair restrictions on crypto/math ops.
- Dependencies: z14 feature predicate tables, per-instruction operand validators, and error-message stability.
- Integration role: ensures z14-only instruction families are neither accepted too early nor with out-of-range operands.
- Risks: broad but repetitive; relies on exact feature-name strings, so feature-renaming would create large diff churn.
- Study notes: compared with the z13 file, this one shows the next wave of architecture extensions, especially vector enhancement level 2 and packed-decimal enhancement behaviors.

## `sources/llvm-project/llvm/test/MC/SystemZ/insn-bad-z15.s`
- Purpose: negative validation suite for z15/arch13 instructions and newer feature subsets, plus operand checks for new vector load/store byte-reversal families and NNP-related instructions.
- Important symbols/configuration: feature checks include `bear-enhancement`, `nnp-assist`, `processor-activity-instrumentation`, `reset-dat-protection`, `vector-packed-decimal-enhancement-2`; invalid cases cover register pairs (`dfltcc`, `kdsa`, `sortl`), displacement bounds, indexed-address prohibition for `mvcrl`, and many vector memory/immediate forms (`vlbr*`, `vler*`, `vstbr*`, `vstrs*`).
- Dependencies: z15 feature predicates, vector memory-form operand validators, register-pair logic, and consistent diagnostics.
- Integration role: prevents premature or malformed acceptance of z15-era instructions and documents operand contracts for the newest tested vector families.
- Risks: like the other `insn-bad` files, high maintenance cost and strong dependence on exact wording; mostly negative coverage, so legal boundary cases are elsewhere.
- Study notes: this file is useful for seeing how z15 expands the vector memory opcode surface while reusing the same displacement and addressing constraints seen in earlier vector families.
