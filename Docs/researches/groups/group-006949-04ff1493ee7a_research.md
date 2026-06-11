## `sources/llvm-project/llvm/test/MC/SystemZ/invalid-instructions-spellcheck.s`
Exercises SystemZ mnemonic spell-check diagnostics in `llvm-mc`, covering omitted mnemonics, over-distant garbage tokens, single-edit suggestions (`cpdtX`), broader edit-distance suggestion sets, and CPU-feature filtering (`z13` vs `zEC12`). Dependencies are `llvm-mc`, `FileCheck`, and target feature tables; integration role is guarding assembler UX and ensuring unsupported vector mnemonics are not suggested on pre-vector CPUs. Risk/study note: suggestion lists are intentionally heuristic and brittle to mnemonic-table changes, so this is a golden diagnostic test more than a semantic ISA test.

## `sources/llvm-project/llvm/test/MC/SystemZ/lit.local.cfg`
Tiny lit gate that marks the directory unsupported unless `SystemZ` is present in `config.root.targets`. It depends on LLVM lit configuration plumbing and integrates by preventing false failures on builds without the backend. Risk is minimal; study note: this is the standard per-target test-dir enablement pattern.

## `sources/llvm-project/llvm/test/MC/SystemZ/machine-directive-invalid.s`
Negative parser test for `.machine`, checking malformed forms, stack underflow on `pop`, stray operands, numeric garbage, and trailing `+`. It depends on `llvm-mc`’s directive parser and `update_mc_test_checks.py`-generated line assertions; role is locking down directive diagnostics and source locations. Risk/study note: line-column-sensitive checks are precise but can churn if parser tokenization changes.

## `sources/llvm-project/llvm/test/MC/SystemZ/machine-directive.s`
Validates `.machine push/pop` state stacking and CPU-level feature gating: vector instruction `vgbm` should fail outside `z13`, pass inside a pushed `z13` context, fail again after switching to `zEC12`, and pass once the prior state is restored. Dependencies are assembler CPU-feature state handling and `FileCheck`. Study note: this is a focused state-machine test for target feature scoping, not encoding correctness.

## `sources/llvm-project/llvm/test/MC/SystemZ/regs-bad.s`
Large negative operand-parsing suite for SystemZ registers and addressing forms: wrong register classes for GR/FP/access/control instructions, invalid register pairs for 128-bit operands, bad `.insn` register-class acceptance, and invalid `.cfi_offset` register syntax. It depends on operand-class definitions, register parser aliases, `.cfi_*` handling, and diagnostic emission; integration role is protecting the MC parser’s ABI-relevant register typing. Risk/study note: it covers many edge classes in one file, so failures can signal broad parser regressions rather than a single instruction bug.

## `sources/llvm-project/llvm/test/MC/SystemZ/regs-good.s`
Positive counterpart for register parsing and encoding: tests GPR/FPR/access/control register names and numeric aliases, valid even-register-pair rules, memory operand encodings, and `.cfi_offset` register-name mapping with and without `%`. Dependencies include encoder tables, register alias parsing, and CFI register-number mapping; role is pinning canonical encodings and accepted spellings. Study note: duplicated `.cfi_offset` coverage with prefixed/unprefixed names is mainly about parser normalization.

## `sources/llvm-project/llvm/test/MC/SystemZ/reloc-absolute.s`
Covers absolute fixup lowering for many SystemZ addressing forms and `.insn` encodings, checking both `--show-encoding` fixup kinds (`FK_390_U12Imm`, `FK_390_S20Imm`) and final object/disassembly lowering. Key symbols are local objects `a`, `b`, `c` and symbol differences like `b-a`; role is validating assembler-side relocation splitting across BD12/BD20/BDX12/BDX20/SS*/vector formats. Risk/study note: because offsets are symbol differences within one file, this primarily tests fixup selection/placement rather than linker behavior.

## `sources/llvm-project/llvm/test/MC/SystemZ/reloc-directive.s`
Tests explicit `.reloc` assembly printing and emitted ELF relocation records for SystemZ, including native `R_390_*` names and `BFD_RELOC_*` aliases. Dependencies are `.reloc` directive parsing, symbol/addend expression handling, and object writer relocation emission; integration role is keeping manual relocation injection stable for toolchain consumers. Risk/study note: relocation offsets are instruction-stream-position dependent, so unrelated layout changes can break checks.

## `sources/llvm-project/llvm/test/MC/SystemZ/tokens.s`
Negative lexical/syntactic coverage for invalid instruction plus malformed address/register tokens: broken parens, illegal address-register classes, high vector regs in wrong contexts, bad `%` forms, and malformed indexed operands. It depends on the target tokenizer/address parser and diagnostic text; role is protecting parser rejection paths. Study note: because all mnemonics are fake (`foo`), many diagnostics exercise generic token parsing before instruction selection.

## `sources/llvm-project/llvm/test/MC/SystemZ/word.s`
Verifies that `.word` on SystemZ emits a 2-byte datum in an alloc+write section, using `llvm-readobj -S --sd` to inspect section metadata and bytes `ABCD`. Integration role is target-specific data-directive width validation. Risk/study note: this is a quiet ABI/data-layout check; it matters because `.word` is not universally 4 bytes across MC targets.

## `sources/llvm-project/llvm/test/MC/VE/ADD.s`
Encoding/round-trip test for VE integer add family: `addu.l`, `addu.w`, `adds.w.sx`, `adds.w.zx`, and `adds.l` across register, immediate, and parenthesized immediate-source forms. Dependencies are VE parser, encoder, and disassembler; role is pinning opcode bytes and signed/zero-extended variant selection. Study note: immediates `63` and `-64` are common VE boundary values used throughout this directory.

## `sources/llvm-project/llvm/test/MC/VE/AND.s`
Checks VE scalar `and` encodings for register-register, immediate-register, and immediate-in-parentheses operand forms. Integration role is verifying immediate encoding paths and alternate source syntax. Risk/study note: the file is intentionally narrow and does not test invalid immediates or mask variants.

## `sources/llvm-project/llvm/test/MC/VE/ANDM.s`
Tests vector-mask logical `andm` with `%vm` operands, including boundary mask registers `%vm0`, `%vm15`. Dependencies are VE mask-register parsing and encoding tables; role is keeping mask-register lane-order field placement stable. Study note: these mask-only files are useful for distinguishing `%vm` encoding from `%v` vector encoding.

## `sources/llvm-project/llvm/test/MC/VE/ATMAM.s`
Covers atomic memory op `atmam` forms with base+offset memory and plain immediate/address-selector forms (`8192`, `0/1/2`). Role is validating opcode selection and the small control/immediate field in the low bytes. Risk/study note: this pins syntax/encoding, not memory-order semantics.

## `sources/llvm-project/llvm/test/MC/VE/BC.s`
Branch-on-condition family for VE memory-addressed branches: plain `b.*`, floating condition aliases (`baf`, `bgt`, `blt`, `bne`, `beq`, etc.), width suffixes (`l/w/d/s`), and taken/not-taken suffixes. Dependencies are operand decoding of displacement/base syntax and condition-code alias tables; role is locking down a dense alias space. Study note: many checks differ only in final opcode nybbles, so this is mainly a mnemonic-to-opcode map test.

## `sources/llvm-project/llvm/test/MC/VE/BCR.s`
Immediate-PC branch family (`br.*`) with compare-against-register or immediate operands and condition variants. It validates encoding of displacement, condition subtype, and alternate operand ordering (`%s20, 0, -224` vs `23, %s20, -224`). Risk/study note: these are ABI-relevant control-flow encodings but do not test relocation-based symbolic branches.

## `sources/llvm-project/llvm/test/MC/VE/BRV.s`
Tests `brv` with scalar register and parenthesized literal-source forms. Role is verifying the “bit/reduction-style” unary/binary encoding pattern in VE MC. Study note: parenthesized `(32)1`/`(63)0` operands reappear across many VE scalar logical tests.

## `sources/llvm-project/llvm/test/MC/VE/BSIC.s`
Checks `bsic` call/branch-and-save forms with immediate, base-only, index-only, and base+index addresses. Dependencies are VE address parser and control-transfer encoder; role is preserving call-sequence assembly syntax. Study note: whitespace variations are deliberate parser-normalization coverage.

## `sources/llvm-project/llvm/test/MC/VE/BSWP.s`
Tests `bswp` with scalar or parenthesized source plus a trailing mode bit `0/1`. Integration role is pinning the final mode field separately from the source-form encoding. Risk is mostly alias drift in disassembly text.

## `sources/llvm-project/llvm/test/MC/VE/CAS.s`
Atomic compare-and-swap (`cas.l`, `cas.w`) encoding test with memory and immediate-selector forms. It depends on atomic instruction tables and immediate-field packing; role is ensuring correct opcode split by element width and immediate handling. Study note: like other atomic tests here, it is purely MC-layer, not concurrency semantics.

## `sources/llvm-project/llvm/test/MC/VE/CMOV.s`
Covers VE conditional moves across scalar widths and many condition suffixes: `at/af`, ordered compares, NaN-aware compares, and source forms using regs, immediates, and parenthesized immediates. Role is protecting an especially wide alias surface. Risk/study note: disassembly canonicalizes bare `cmov.l` to `cmov.l.at`, so the file also captures canonical pretty-printing.

## `sources/llvm-project/llvm/test/MC/VE/CMP.s`
Scalar compare family test: unsigned compare and signed compare with `.sx/.zx` widening variants. Dependencies are parser aliasing and encoder selection; role is equivalent to `ADD.s` but for compare opcodes. Study note: this file shows the common VE pattern where widening mode changes a single opcode field.

## `sources/llvm-project/llvm/test/MC/VE/CVTDL.s`
Tests scalar conversion to double from long (`cvt.d.l`) with register and immediate sources. Role is verifying immediate-literal acceptance for conversion ops. Risk is low; this is a compact opcode/operand-form golden test.

## `sources/llvm-project/llvm/test/MC/VE/CVTDQ.s`
Covers `cvt.d.q`, converting quad/integer-like inputs to double with reg and immediate sources. Integration role is guarding a less common source-type variant whose opcode differs mainly in the middle byte. Study note: together with adjacent `CVT*` files this maps the VE scalar conversion matrix.

## `sources/llvm-project/llvm/test/MC/VE/CVTDS.s`
Tests `cvt.d.s` from single to double, again allowing register or immediate sources. This ensures the assembler/disassembler agree on source-type suffix handling. Risk/study note: immediate sources for FP conversions are parser conveniences worth preserving.

## `sources/llvm-project/llvm/test/MC/VE/CVTDW.s`
Checks `cvt.d.w` conversions from word to double with boundary immediates. Role is straightforward scalar conversion encoding coverage. Study note: compare with `CVTDL.s` for how source-width affects opcode, not syntax.

## `sources/llvm-project/llvm/test/MC/VE/CVTLD.s`
Covers `cvt.l.d` and rounding-mode suffixes `rz/rp/rm/rn/ra`, using both immediates and `%s63`. Dependencies are rounding-mode parser tables and opcode mode bits; role is pinning canonical spelling and field placement for long-from-double conversions. Risk: suffix aliasing is brittle because many variants only differ by one embedded mode constant.

## `sources/llvm-project/llvm/test/MC/VE/CVTQD.s`
Tests `cvt.q.d` conversions from double to quad/integer-like destination with reg/immediate sources. Role is another point in the scalar conversion matrix; study note: destination register `%s18` shows non-default register fields are encoded correctly too.

## `sources/llvm-project/llvm/test/MC/VE/CVTQS.s`
Checks `cvt.q.s` from single to quad. Dependencies and role match other scalar conversion files. Risk is low; it is mainly opcode differentiation from `CVTQD.s`.

## `sources/llvm-project/llvm/test/MC/VE/CVTSD.s`
Tests `cvt.s.d` from double to single with reg/immediate inputs. Integration role is validating FP narrowing encoding and canonical disassembly. Study note: identical operand patterns across conversion files make opcode-byte deltas the main signal.

## `sources/llvm-project/llvm/test/MC/VE/CVTSQ.s`
Covers `cvt.s.q` from quad/integer-like source to single. Role is preserving parser support for the `q` source-type suffix. Risk is mostly accidental alias collisions with nearby conversion mnemonics.

## `sources/llvm-project/llvm/test/MC/VE/CVTSW.s`
Tests `cvt.s.w` from word to single, including signed boundary immediates. Role is scalar conversion coverage. Study note: these immediate forms help ensure literal parsing is target-wide consistent, not just arithmetic-wide.

## `sources/llvm-project/llvm/test/MC/VE/CVTWD.s`
Broader conversion test for `cvt.w.d.{sx,zx}` plus rounding-mode suffixes. Important symbols are the variant mnemonics and `%s63`; dependencies are rounding-mode and signedness opcode selectors. Integration role is locking down one of the denser scalar-conversion encodings. Risk: many encodings differ only by high-bit modifiers, so this file catches bitfield regressions well.

## `sources/llvm-project/llvm/test/MC/VE/CVTWS.s`
Same structure as `CVTWD.s`, but converting from single (`.s`) instead of double. Role is the complementary half of word-from-FP conversion coverage. Study note: compare opcode bytes against `CVTWD.s` to see source-type contribution isolated from rounding/signedness bits.

## `sources/llvm-project/llvm/test/MC/VE/DIV.s`
Integer divide-family test for unsigned long/word and signed widened variants. Dependencies are the same arithmetic encoder paths exercised in `ADD.s`/`MUL.s`; role is ensuring division mnemonics map to the right opcode family. Risk/study note: no divide-by-zero semantics are involved; this is purely MC.

## `sources/llvm-project/llvm/test/MC/VE/DLD.s`
Covers `dld`, `dldu`, `dldl.sx`, `dldl.zx` memory loads with absolute, base, index, and base+index addressing. Role is validating a particular data-load family and its signedness/width suffixes. Study note: compare with `LD.s`; this is the “double-load” analogue.

## `sources/llvm-project/llvm/test/MC/VE/EQV.s`
Scalar logical equivalence (`eqv`) across register, immediate, and parenthesized literal forms. Dependencies are scalar logical instruction tables and operand parser normalization. Role is one point in the bitwise-op matrix (`and/or/xor/nnd/eqv/mrg`).

## `sources/llvm-project/llvm/test/MC/VE/EQVM.s`
Mask-register equivalence test for `eqvm`. Role is the mask analogue of `EQV.s`, ensuring `%vm` register fields encode/disassemble correctly. Risk is low and localized.

## `sources/llvm-project/llvm/test/MC/VE/FADD.s`
Floating add family for scalar VE: `fadd.d`, `fadd.s`, plus quad `fadd.q`, with mixed register/immediate/parenthesized-source forms. Role is pinning FP arithmetic opcode selection across precisions. Study note: the quad form uses a different destination register in checks, making width-specific register-field handling visible.

## `sources/llvm-project/llvm/test/MC/VE/FCMP.s`
Scalar floating compare test for `.d/.s/.q` precisions and mixed source forms. Dependencies are FP compare alias tables and encoder variants. Role is preserving compare opcode mapping separate from integer `CMP.s`.

## `sources/llvm-project/llvm/test/MC/VE/FDIV.s`
Scalar FP divide test for `.d/.s` precisions. Integration role is straightforward opcode coverage in the FP arithmetic family. Risk/study note: unlike `FADD.s`/`FMUL.s`, no quad variant is present here.

## `sources/llvm-project/llvm/test/MC/VE/FENCE.s`
Tests `fencei`, `fencem`, and `fencec` with allowed small immediates. Dependencies are privileged/system instruction parsing and fixed encodings; role is locking down barrier mnemonic forms. Study note: immediate values are semantic submodes encoded in low bytes, not data operands.

## `sources/llvm-project/llvm/test/MC/VE/FIDCR.s`
Checks `fidcr` with register or immediate source and small control values `0/3/7`. Role is validating packing of a control/immediate field alongside normal operands. Risk is limited but this kind of file catches off-by-one control-field shifts.

## `sources/llvm-project/llvm/test/MC/VE/FMAXMIN.s`
Covers scalar FP max/min (`fmax.d/s`, `fmin.d/s`) with immediate and register source combinations. Role is ensuring max/min opcode split and precision suffix handling. Study note: `fmin` encodings set a variant bit on top of `fmax`.

## `sources/llvm-project/llvm/test/MC/VE/FMUL.s`
Scalar FP multiply family including quad precision `fmul.q`. Dependencies and integration role mirror `FADD.s`. Risk is mainly alias drift in disassembly.

## `sources/llvm-project/llvm/test/MC/VE/FSUB.s`
Scalar FP subtract family with `.d/.s/.q` variants and mixed operand forms. Role is another core FP arithmetic opcode anchor. Study note: files `FADD/FSUB/FMUL/FDIV` together define the scalar FP arithmetic baseline.

## `sources/llvm-project/llvm/test/MC/VE/LCR.s`
Tests `lcr` forms combining registers and immediates in the third operand position. Role is verifying the assembler accepts both register and literal control sources for this control-transfer/control-register-like op. Risk is mostly parser normalization.

## `sources/llvm-project/llvm/test/MC/VE/LD.s`
General scalar load-family test: `ld`, `ldu`, `ldl.sx/zx`, `ld2b.sx/zx`, `ld1b.sx/zx` across absolute, base, index, and base+index addressing. Dependencies are address parser and width/sign variant encoders; integration role is foundational memory-access coverage. Study note: opcode low bytes cleanly encode element size and signedness.

## `sources/llvm-project/llvm/test/MC/VE/LDZ.s`
Unary scalar `ldz` test with register and parenthesized literal sources. Role is keeping the “count-leading-zero / load-zero-style” unary operation syntax stable in MC. Risk is low.

## `sources/llvm-project/llvm/test/MC/VE/LEA.s`
Address-generation test for `lea` and `lea.sl`, including immediate-only, base-only, index-only, base+index, and signed-literal indexed forms. Dependencies are address-expression parser and special `@hi/@lo` use in later symbol tests; role is important because `lea` is a core relocation carrier on VE. Study note: this file is operand-form focused, while later `sym-*.s` files test symbolic relocation flavors.

## `sources/llvm-project/llvm/test/MC/VE/LFRSFR.s`
Tests `lfr` and `sfr` single-operand system-register transfer style instructions with register and immediate forms. Role is preserving privileged/system mnemonic parsing. Risk is minimal.

## `sources/llvm-project/llvm/test/MC/VE/LHM.s`
Checks `lhm.{l,w,h,b}` load-halfword/byte family with memory operands and some canonical disassembly normalization (`lhm.b %s20, %s11`). Dependencies are load-width opcode tables and address syntax. Study note: empty `()` form and bare `%s11` form illustrate disassembler canonical choices.

## `sources/llvm-project/llvm/test/MC/VE/LPMSPM.s`
Minimal test for `lpm` and `spm`, moving to/from processor mode/state registers. Role is locking down single-register privileged instructions. Risk is low but these are easy to regress during table refactors because they are tiny opcode islands.

## `sources/llvm-project/llvm/test/MC/VE/LSV.s`
Vector-scalar lane load `lsv` coverage with explicit vector element selectors, special `%vix`, scalar/immediate sources, and parenthesized literal forms. Dependencies are vector lane syntax parsing and `%vix` special register handling; role is pinning the lane-selector encoding path. Study note: `(%s23)` and immediate element selectors are central to VE vector syntax.

## `sources/llvm-project/llvm/test/MC/VE/LVIX.s`
Tests `lvix`, the special vector-index register load, with register and immediate sources. Role is preserving `%vix` support as a first-class special register concept. Risk is low.

## `sources/llvm-project/llvm/test/MC/VE/LVL.s`
Checks `lvl` with register and signed immediate sources. Role is a small but important control/state instruction test for vector length setting. Study note: signed immediate acceptance (`-64`) is explicitly covered.

## `sources/llvm-project/llvm/test/MC/VE/LVM.s`
Mask-vector load `lvm` coverage with `%vm` destination, scalar or immediate element index, and scalar/immediate source selector forms. Dependencies are mask-register parsing plus lane/immediate encoding. Role is the mask analogue of `LSV.s`.

## `sources/llvm-project/llvm/test/MC/VE/LVS.s`
Tests `lvs`, the inverse vector-to-scalar lane extract, with explicit vector element selectors and `%vix`. Role is pinning vector lane read syntax and field ordering. Risk is low.

## `sources/llvm-project/llvm/test/MC/VE/LZVM.s`
Checks `lzvm` from mask registers `%vm0/%vm1/%vm15` into scalar regs. Role is another mask/scalar bridge instruction anchor. Study note: the low-byte mask-index field is the main thing under test.

## `sources/llvm-project/llvm/test/MC/VE/MAXMIN.s`
Integer max/min family for signed word `.sx/.zx` and long forms, with register, immediate, and parenthesized literal sources. Role is parallel to `FMAXMIN.s` but in the integer domain. Risk/study note: files like this help infer VE’s consistent variant-bit layout across many arithmetic families.

## `sources/llvm-project/llvm/test/MC/VE/MONC.s`
Tiny privileged instruction test for `monc` and `monc.hdb`. Dependencies are mnemonic alias tables and fixed encodings. Role is preserving special monitor/control instruction spellings.

## `sources/llvm-project/llvm/test/MC/VE/MRG.s`
Scalar merge/logical combine (`mrg`) across standard source forms. Role is part of the scalar logical/bit-manipulation baseline. Risk is low; it mainly protects opcode selection against neighboring logical ops.

## `sources/llvm-project/llvm/test/MC/VE/MUL.s`
Integer multiply family coverage: `mulu.l/w`, `muls.w.sx/zx`, `muls.l`, `muls.l.w`. Dependencies are arithmetic encoder tables and signedness suffix parsing. Role is one of the denser scalar arithmetic mapping tests. Study note: `.l.w` is a separate mnemonic family, not just a formatting variant.

## `sources/llvm-project/llvm/test/MC/VE/NEGM.s`
Mask negation `negm` with `%vm` operands. Role is safeguarding mask-unary opcode encoding. Risk is minimal.

## `sources/llvm-project/llvm/test/MC/VE/NND.s`
Scalar `nnd` (nand-like) logical op with register/immediate/parenthesized sources. Role fits the scalar logical op grid. Study note: files `AND/OR/XOR/NND/EQV` are structurally near-identical and mostly differ in opcode.

## `sources/llvm-project/llvm/test/MC/VE/NNDM.s`
Mask-register `nndm` coverage. Integration role is the mask-domain version of `NND.s`. Risk is low.

## `sources/llvm-project/llvm/test/MC/VE/NOP.s`
Single-instruction sanity check for `nop`. Role is ensuring the canonical no-op mnemonic encodes and disassembles stably. Study note: this is often used as a backend smoke test.

## `sources/llvm-project/llvm/test/MC/VE/OR.s`
Scalar bitwise `or` test across core source forms. Dependencies and role match `AND.s`/`XOR.s`. Risk is low.

## `sources/llvm-project/llvm/test/MC/VE/ORM.s`
Mask-register `orm` test. Role is preserving mask logical-or encoding and disassembly. Study note: again, `%vm`-field packing is the real target here.

## `sources/llvm-project/llvm/test/MC/VE/PCNT.s`
Scalar population-count `pcnt` with register and parenthesized literal sources. Role is verifying unary bit-count instruction syntax and encoding. Risk is low.

## `sources/llvm-project/llvm/test/MC/VE/PCVM.s`
Tests scalar `pcvm` from mask regs `%vm0/%vm1/%vm15`. Role is the mask-to-scalar popcount bridge coverage. Study note: this pairs naturally with `LZVM.s` and `TOVM.s`.

## `sources/llvm-project/llvm/test/MC/VE/PFCH.s`
Memory prefetch `pfch` addressing test across absolute, base, index, and base+index forms. Dependencies are address parser and prefetch opcode table. Role is guarding a non-load/store memory op with normal VE address syntax.

## `sources/llvm-project/llvm/test/MC/VE/PFCHV.s`
Vector-ish prefetch control `pfchv` / `pfchv.nc` with immediate/register arguments. Role is validating special cache/prefetch control encodings and suffix `.nc`. Risk is low but the mixed immediate/register operand order is worth pinning.

## `sources/llvm-project/llvm/test/MC/VE/SCR.s`
Tests `scr` with register and immediate third operands. Role mirrors `LCR.s`/`TSCR.s` in the scalar control-transfer/control-register family. Study note: these small files isolate a tiny opcode family that otherwise could be lost in bigger arithmetic tests.

## `sources/llvm-project/llvm/test/MC/VE/SHM.s`
Store-halfword/byte family `shm.{l,w,h,b}` with memory operands. Dependencies are width-specific store encodings and address parser. Role complements `LHM.s` and helps cover small-width memory instructions.

## `sources/llvm-project/llvm/test/MC/VE/SIC.s`
Minimal `sic` single-register instruction test. Role is preserving a core control-flow helper used in later symbol/relocation sequences. Study note: this instruction is important in VE GOT/TLS codegen patterns.

## `sources/llvm-project/llvm/test/MC/VE/SLA.s`
Scalar left-arithmetic-shift family for word `.sx/.zx` and long, using register, immediate, and parenthesized literal sources with shift counts up to `127`. Role is locking down shift-count encoding and signedness mode bits. Risk/study note: VE uses the same common boundary counts `63/64/127` across shift files to catch width-boundary handling.

## `sources/llvm-project/llvm/test/MC/VE/SLD.s`
Scalar shift-left-double `sld` coverage with register and immediate shift counts. Role is the double-width companion to `SLL.s`. Study note: compare opcode suffixes across `SLD/SRD/SLL/SRL` to understand VE shift-family partitioning.

## `sources/llvm-project/llvm/test/MC/VE/SLL.s`
Scalar logical left shift `sll` with register, immediate, and parenthesized literal sources. Role is core shift-encoding coverage. Risk is minimal; immediate-width boundaries are the main content.

## `sources/llvm-project/llvm/test/MC/VE/SMIR.s`
Large system-register name mapping test for `smir`, validating numeric and symbolic aliases like `%usrcc`, `%psw`, `%sar`, `%pmmr`, `%pmcr*`, `%pmc*`. Dependencies are VE special-register name tables and encoder field mapping; integration role is important because these names are ABI/toolchain-visible. Study note: this file is primarily about alias normalization, not instruction diversity.

## `sources/llvm-project/llvm/test/MC/VE/SMVL.s`
Tests `smvl` with `%s11/%s0/%s63`. Role is a tiny vector-length/state instruction encoding anchor. Risk is low.

## `sources/llvm-project/llvm/test/MC/VE/SRA.s`
Scalar arithmetic right shift family for word `.sx/.zx` and long, across standard source forms and immediate shift counts. Role mirrors `SLA.s` but for right shifts. Study note: `.zx` on arithmetic-right-like mnemonics is a target-specific naming detail worth remembering.

## `sources/llvm-project/llvm/test/MC/VE/SRD.s`
Scalar shift-right-double `srd` coverage with reg/immediate counts and parenthesized literals. Integration role is parallel to `SLD.s`. Risk is low.

## `sources/llvm-project/llvm/test/MC/VE/SRL.s`
Scalar logical right shift `srl` coverage. Dependencies and role mirror `SLL.s`/`SRA.s`. Study note: together, the shift files systematically pin boundary count encoding.

## `sources/llvm-project/llvm/test/MC/VE/ST.s`
General scalar store-family test: `st`, `stu`, `stl`, `st2b`, `st1b` across absolute and indexed addresses. Dependencies are address parser and width/store opcode tables; role is the store-side counterpart of `LD.s`. Study note: absolute `32767` checks larger positive displacement handling.

## `sources/llvm-project/llvm/test/MC/VE/SUB.s`
Integer subtract family (`subu.l/w`, `subs.w.sx/zx`, `subs.l`) with mixed source forms. Role is core arithmetic opcode coverage. Risk is minimal.

## `sources/llvm-project/llvm/test/MC/VE/SVL.s`
Tests `svl` on `%s11/%s0/%s63`. Role is another small vector-state instruction anchor. Study note: paired with `LVL.s`/`SMVL.s`.

## `sources/llvm-project/llvm/test/MC/VE/SVM.s`
Scalar-from-mask/vector move `svm` with `%vm` inputs and immediate/register selector. Dependencies are mask-register parsing and small immediate field encoding. Role is the inverse-direction counterpart to `LVM.s`.

## `sources/llvm-project/llvm/test/MC/VE/SVOB.s`
Single-instruction test for `svob`. Role is preserving encoding/disassembly of a rare system/vector op. Risk is low.

## `sources/llvm-project/llvm/test/MC/VE/TOVM.s`
Tests `tovm` from `%vm0/%vm1/%vm15` into a scalar register. Role complements `LZVM.s`/`PCVM.s` and keeps mask-bridge opcodes stable. Study note: these mask-bridge files are useful landmarks when reading VE vector-mask support.

## `sources/llvm-project/llvm/test/MC/VE/TS1AM.s`
Atomic `ts1am.{l,w}` with memory and immediate forms. Role is one member of the `TS*AM` atomic family ensuring width/opcode differentiation and operand packing. Risk is low at the MC layer.

## `sources/llvm-project/llvm/test/MC/VE/TS2AM.s`
Covers `ts2am` with memory and immediate forms. Integration role is identical in structure to `TS1AM.s`, but for a distinct atomic opcode. Study note: nearby files make the family relationship clear.

## `sources/llvm-project/llvm/test/MC/VE/TS3AM.s`
Tests `ts3am` forms, again with memory and selector/immediate operand. Role is completing the atomic `TS*AM` trio. Risk is low.

## `sources/llvm-project/llvm/test/MC/VE/TSCR.s`
Checks `tscr` forms with reg/immediate third operand. Role parallels `SCR.s` and `LCR.s` in a “test-and-set/control register” family. Study note: these tiny files are good opcode anchors for later backend debugging.

## `sources/llvm-project/llvm/test/MC/VE/VADD.s`
Vector unsigned add family with scalar-to-vector, vector special `%vix`, partial-vector aliases (`pvaddu.lo/up`), and optional `%vm` masking. Dependencies are vector operand parser, mask handling, and alias canonicalization. Role is a core vector arithmetic opcode/alias test. Study note: low/high-part (`lo/up`) and masked full-width forms are a recurring VE vector pattern.

## `sources/llvm-project/llvm/test/MC/VE/VADS.s`
Vector signed word add coverage: `vadds.w.sx`, `vadds.w.zx`, alias spellings `vadds.w`, and partial forms `pvadds.lo/up`. Role is preserving both canonical and compatibility spellings plus mask variants. Risk/study note: alias normalization is central here; several distinct spellings intentionally disassemble to one canonical form.

## `sources/llvm-project/llvm/test/MC/VE/VADX.s`
Vector signed long add (`vadds.l`) with scalar/immediate/vector sources and optional mask. Role is the long-width companion to `VADS.s`. Study note: unlike the word file, there is no `.lo/.up` alias variety beyond masked full form.

## `sources/llvm-project/llvm/test/MC/VE/VAND.s`
Vector logical `vand` and partial-vector aliases `pvand.lo/up`. Dependencies are vector `%v`/`%vix`, scalar immediate source parsing, and mask handling. Role is the vector logical-op baseline.

## `sources/llvm-project/llvm/test/MC/VE/VBRD.s`
Vector broadcast family: `vbrd`, `vbrdl`, `vbrdu`, and partial `pvbrd`, with immediate or scalar sources and optional masks. Role is validating lane-fill/broadcast opcode selection across precision/zero/sign variants. Study note: this file is a good reference for `%vix` plus broadcast plus mask syntax together.

## `sources/llvm-project/llvm/test/MC/VE/VBRV.s`
Vector bit-reverse/byte-reverse style op `vbrv` and partial variants `pvbrv.lo/up`. Role is pinning vector unary/partial opcode mapping. Risk is low.

## `sources/llvm-project/llvm/test/MC/VE/VCMP.s`
Vector unsigned compare family `vcmpu.l/w` with partial and masked forms. Dependencies mirror `VADD.s`; role is protecting compare opcode mapping and alias canonicalization. Study note: compare files use the same `lo/up/full` structure as arithmetic files.

## `sources/llvm-project/llvm/test/MC/VE/VCMS.s`
Vector signed word max/min family (`vmaxs.w.*`, `vmins.w.*`) with `.sx/.zx`, alias spellings, partial forms, and masks. Role is a dense alias+opcode test for vector word comparisons/reductions. Risk is higher than average because many spellings are intended to collapse to the same encoding.

## `sources/llvm-project/llvm/test/MC/VE/VCMX.s`
Vector signed long max/min (`vmaxs.l`, `vmins.l`) with scalar/immediate/vector sources and masks. Role is the long-width analogue to `VCMS.s`. Study note: compare this with scalar `MAXMIN.s` to see the vector-specific mask operand added at the end.

## `sources/llvm-project/llvm/test/MC/VE/VCP.s`
Vector copy/pack-style op `vcp` with optional mask and `%vix` handling. Role is ensuring correct operand ordering and masked/unmasked encoding. Risk is low.

## `sources/llvm-project/llvm/test/MC/VE/VCPS.s`
Vector signed word compare family `vcmps.w.*`, including `.sx/.zx`, alias forms, partial variants, and masks. Role is the signed counterpart to `VCMP.s`. Study note: like `VADS.s`, this file is rich in canonicalization behavior.

## `sources/llvm-project/llvm/test/MC/VE/VCPX.s`
Vector signed long compare `vcmps.l` with scalar/immediate/vector sources and mask. Role is the long-width companion to `VCPS.s`. Risk is low.

## `sources/llvm-project/llvm/test/MC/VE/VCVD.s`
Vector convert double-from-single `vcvt.d.s` with optional mask and `%vix` handling. Dependencies are vector conversion opcode tables and mask parsing; role is baseline vector FP conversion coverage. Study note: these conversion files often use `%v63/%v60/%vm2` to show nontrivial field packing.

## `sources/llvm-project/llvm/test/MC/VE/VCVS.s`
Vector convert single-from-double `vcvt.s.d` with mask variants. Role mirrors `VCVD.s`. Risk is low.

## `sources/llvm-project/llvm/test/MC/VE/VDIV.s`
Vector unsigned divide family `vdivu.l/w` with scalar/immediate/vector sources and masks. Dependencies are vector arithmetic encoder tables. Role is vector arithmetic baseline for divide. Study note: mixed operand ordering (`%v22, 63`) is an important syntax variant captured here.

## `sources/llvm-project/llvm/test/MC/VE/VDVS.s`
Vector signed word divide `vdivs.w.sx/zx` plus alias `vdivs.w` and masked forms. Role is preserving alias normalization and opcode mapping in the signed word divide family. Risk is moderate due to alias density.

## `sources/llvm-project/llvm/test/MC/VE/VDVX.s`
Vector signed long divide `vdivs.l` with scalar/immediate/vector sources and mask. Role is the long-width counterpart to `VDVS.s`. Study note: `%s23` in the last form confirms scalar third-source register encoding.

## `sources/llvm-project/llvm/test/MC/VE/VEQV.s`
Vector logical equivalence `veqv` and partial-vector variants. Role is the vector analogue of scalar `EQV.s`, with mask/partial behavior added. Risk is low.

## `sources/llvm-project/llvm/test/MC/VE/VEX.s`
Vector extract/extend-like unary op `vex` with mask variants. Dependencies are vector register parsing and mask-field encoding. Role is a small vector-unary opcode anchor.

## `sources/llvm-project/llvm/test/MC/VE/VFAD.s`
Vector floating add family: `vfadd.d`, canonical `vfadd.s`, and partial `pvfadd.lo/up` forms with masks. Role is baseline vector FP arithmetic coverage and alias normalization (`vfadd.s` disassembles through `pvfadd.up`/`lo` forms). Risk is moderate because precision and partial-lane mode share opcode space.

## `sources/llvm-project/llvm/test/MC/VE/VFCM.s`
Vector FP max/min family `vfmax.*`/`vfmin.*` with partial and masked forms. Dependencies are vector FP opcode/alias tables. Role is protecting a broad floating alias surface. Study note: `.up` and `.lo` reflect packed single-lane half selection.

## `sources/llvm-project/llvm/test/MC/VE/VFCP.s`
Vector FP compare family `vfcmp.d/s` with partial and mask variants. Role is compare coverage for vector FP. Risk is mainly disassembly canonicalization drift.

## `sources/llvm-project/llvm/test/MC/VE/VFDV.s`
Vector FP divide family `vfdiv.d/s` with scalar/immediate/vector sources and partial+mask variants. Role is vector FP arithmetic divide coverage. Study note: immediate source placement in vector FP files is worth noting because it differs from classic SIMD ISAs.

## `sources/llvm-project/llvm/test/MC/VE/VFIA.s`
Vector floating-insert-add-like op `vfia.{d,s}` taking vector, immediate/register scalar, and mode/immediate fields. Role is pinning operand order and precision-bit selection. Risk is low but the mixed-type operands make the parser surface nontrivial.

## `sources/llvm-project/llvm/test/MC/VE/VFIAM.s`
Four-operand vector FP op `vfiam.{d,s}` with two vector sources plus immediate/register control. Dependencies are higher-arity vector parser paths; role is ensuring correct field ordering when both `%vix` and `%s` immediates appear. Study note: this and neighboring files exercise the uncommon 4-operand vector encoding class.

## `sources/llvm-project/llvm/test/MC/VE/VFIM.s`
Tests `vfim.{d,s}`, similar to `VFIA.s` but distinct opcode. Role is preserving mnemonic/opcode split in the vector FP immediate-manipulation family. Risk is low.

## `sources/llvm-project/llvm/test/MC/VE/VFIMA.s`
Checks `vfima.{d,s}`, another 4-operand vector FP op. Role is the multiply/add-like relative of `VFIAM.s`, validating high-arity encoding fields. Study note: `%vix` usage shows special vector register handling survives in four-operand forms.

## `sources/llvm-project/llvm/test/MC/VE/VFIMS.s`
Tests `vfims.{d,s}`, again a 4-operand vector FP instruction family. Role is continuing coverage of neighboring opcodes with same operand grammar. Risk is low.

## `sources/llvm-project/llvm/test/MC/VE/VFIS.s`
Checks `vfis.{d,s}` with vector plus scalar immediate/register control. Integration role parallels `VFIM.s`, but for a different opcode. Study note: these files are best read as one cluster rather than standalone semantics tests.

## `sources/llvm-project/llvm/test/MC/VE/VFISM.s`
Four-operand `vfism.{d,s}` coverage with `%vix` and `%s23` controls. Role is the masked/extended partner in the FP immediate-manipulation cluster. Risk is mostly field-order regressions.

## `sources/llvm-project/llvm/test/MC/VE/VFIX.s`
Dense vector FP-to-word conversion test: `vcvt.w.{d,s}.{sx,zx}` with rounding modes, plus packed/partial forms `pvcvt.w.s.lo/up`. Dependencies are vector conversion, rounding-mode bits, and mask handling; role is a strong regression net for complex opcode composition. Study note: this file shows how VE layers precision, signedness, rounding, and partial-lane mode into one instruction family.

## `sources/llvm-project/llvm/test/MC/VE/VFIXX.s`
Vector FP-to-long conversion `vcvt.l.d` with rounding modes and mask variants. Role is the long-width counterpart to `VFIX.s`. Risk is lower because no `.sx/.zx` split exists, but rounding-mode coverage remains important.

## `sources/llvm-project/llvm/test/MC/VE/VFLT.s`
Vector integer-to-FP conversion from word: `vcvt.d.w`, `vcvt.s.w`, and packed forms `pvcvt.s.w.lo/up/full`. Dependencies are conversion opcode tables and mask handling. Role is vector FP widening coverage. Study note: partial forms only apply to single precision here.

## `sources/llvm-project/llvm/test/MC/VE/VFLTX.s`
Vector integer-to-double conversion from long `vcvt.d.l` with mask variants. Role is the long-width companion to `VFLT.s`. Risk is low.

## `sources/llvm-project/llvm/test/MC/VE/VFMAD.s`
Vector fused multiply-add family `vfmad.d/s` plus partial forms and masked full form with four data operands. Dependencies are high-arity vector parsing and packed/precision mode bits. Role is critical for preserving complex vector FP opcode layouts. Study note: the last form demonstrates five syntactic operands including mask.

## `sources/llvm-project/llvm/test/MC/VE/VFMAX.s`
Vector FP reduction-like first/last element max/min ops `vfrmax.*` / `vfrmin.*` across `.d/.s`, `.fst/.lst`, and optional masks. Role is pinning reduction-direction and precision bits in a compact family. Risk is moderate because many variants differ by small opcode changes.

## `sources/llvm-project/llvm/test/MC/VE/VFMF.s`
Very broad test for `vfmk.d` and packed `vfmk.s.{up,lo}` condition-mask generation with conditions `at/af/gt/lt/ne/eq/ge/le/num/nan/...`. Dependencies are condition-code alias tables, vector/mask operand parsing, and optional source vector/mask operands; role is a major coverage point for VE FP mask-generation syntax. Study note: this is one of the richest alias files in the VE suite and a good map of FP condition naming.

## `sources/llvm-project/llvm/test/MC/VE/VFMK.s`
Tests `vfmk.l` condition-mask generation on long/integer-like vector data for common ordered conditions. Role is the non-packed/non-single analogue to parts of `VFMF.s`. Risk is low but condition alias stability matters.

## `sources/llvm-project/llvm/test/MC/VE/VFMP.s`
Vector FP multiply `vfmul.d/s` with packed partial forms and masks. Role mirrors `VFAD.s`. Study note: partial `.lo/.up` forms again distinguish lower/upper packed single halves.

## `sources/llvm-project/llvm/test/MC/VE/VFMS.s`
Tests `vfmk.w` plus packed aliases `pvfmk.w.lo/up`, i.e. word-domain mask generation on vector data with ordered conditions. Dependencies are condition parser tables and partial-lane mode bits. Role complements `VFMK.s`/`VFMF.s` across element widths.

## `sources/llvm-project/llvm/test/MC/VE/VFMSB.s`
Vector fused multiply-subtract family `vfmsb.d/s` with partial and masked forms. Role is part of the fused-FP opcode cluster (`VFMAD/VFMSB/VFNMAD/VFNMSB`). Risk is field-order and opcode-delta regressions.

## `sources/llvm-project/llvm/test/MC/VE/VFNMAD.s`
Checks vector negative fused multiply-add family `vfnmad.d/s` with partial and mask variants. Role is preserving sign-control opcode selection in the fused FP cluster. Study note: these files primarily differ by one high-order operation bit.

## `sources/llvm-project/llvm/test/MC/VE/VFNMSB.s`
Tests vector negative fused multiply-subtract family `vfnmsb.d/s`. Dependencies and role mirror `VFNMAD.s`. Risk is low.

## `sources/llvm-project/llvm/test/MC/VE/VFSB.s`
Vector FP subtract `vfsub.d/s` with partial packed forms and mask variants. Role is the subtract member of the vector FP arithmetic baseline. Study note: compare with `VFAD.s` for how opcode low byte changes.

## `sources/llvm-project/llvm/test/MC/VE/VFSQRT.s`
Vector FP sqrt `vfsqrt.d/s` with optional mask and `%vix` support. Role is preserving unary FP vector op encoding and canonical disassembly. Risk is low.

## `sources/llvm-project/llvm/test/MC/VE/VFSUM.s`
Vector FP reduction sum `vfsum.d/s` with mask variants. Dependencies are vector reduction opcode tables. Role is ensuring precision and first/packed behavior disassemble correctly.

## `sources/llvm-project/llvm/test/MC/VE/VGT.s`
Complex gather-test family: `vgt`, `vgtu`, `vgtl.sx/zx`, with `.nc` variants, scalar or immediate controls, and optional mask. Dependencies are mixed vector/scalar operand parsing plus nc-mode bits. Role is pinning one of the more irregular vector memory-ish instruction grammars. Study note: files like this are particularly valuable because manual encoder bugs often show up in mixed `%v/%s/immediate` layouts.

## `sources/llvm-project/llvm/test/MC/VE/VLD.s`
Vector load family: `vld`, `vldu`, `vldl.sx/zx`, `vld2d`, `vldu2d`, `vldl2d.sx/zx`, each with optional `.nc`, scalar base vs immediate address, and different destination vectors. Dependencies are vector memory opcode tables and mixed scalar-address parsing. Role is foundational VE vector-memory coverage. Risk is moderate due to the number of sibling opcodes sharing syntax.

## `sources/llvm-project/llvm/test/MC/VE/VLDZ.s`
Vector lane-zero/zero-extend style unary op `vldz` with partial and mask variants. Role is the vector analogue of scalar `LDZ.s`. Study note: the `pvldz.lo/up/full` pattern matches many unary vector ops.

## `sources/llvm-project/llvm/test/MC/VE/VMAXS.s`
Vector reduction max/min on word elements: `vrmaxs.w.fst/lst.{sx,zx}` and `vrmins.w.fst/lst.{sx,zx}` with masks. Dependencies are reduction-direction, signedness, and mask encoding bits. Role is a dense reduction-family coverage file. Risk is alias/canonicalization churn.

## `sources/llvm-project/llvm/test/MC/VE/VMAXX.s`
Vector reduction max/min on long elements: `vrmaxs.l.fst/lst` and `vrmins.l.fst/lst`. Role is the long-element companion to `VMAXS.s`. Study note: fewer signedness variants make this file simpler.

## `sources/llvm-project/llvm/test/MC/VE/VMPD.s`
Vector signed multiply-long-from-word `vmuls.l.w` with scalar/immediate/vector sources and optional mask. Role is preserving a specialized mixed-width multiply encoding. Risk is low but the `.l.w` suffix makes it easy to confuse with nearby families.

## `sources/llvm-project/llvm/test/MC/VE/VMPS.s`
Vector signed word multiply `vmuls.w.sx/zx` plus alias `vmuls.w` and masked forms. Role mirrors scalar `MUL.s` but in vector word domain. Study note: alias coverage is the main extra content beyond raw opcode checks.

## `sources/llvm-project/llvm/test/MC/VE/VMPX.s`
Vector signed long multiply `vmuls.l` with scalar/immediate/vector sources and masks. Role is the long-width partner to `VMPS.s`. Risk is low.

## `sources/llvm-project/llvm/test/MC/VE/VMPY.s`
Vector unsigned multiply `vmulu.l/w` with scalar/immediate/vector sources and masks. Role is the unsigned multiply counterpart to `VMPS/VMPX`. Study note: file structure matches many vector arithmetic tests, making it easy to compare opcode families.

## `sources/llvm-project/llvm/test/MC/VE/VMRG.s`
Vector merge `vmrg` / `vmrg.w` with scalar, immediate, or vector source forms plus masks. Dependencies are vector/scalar mixed operand parsing and width-mode bits. Role is a logical/packing instruction anchor. Risk is mostly canonical disassembly differences (`vmrg.l` vs `vmrg`).

## `sources/llvm-project/llvm/test/MC/VE/VMV.s`
Vector move/insert `vmv` with destination vector, lane selector, source vector, and optional mask. Role is important for vector-lane update syntax and `%vix` handling. Study note: the three- vs four-operand printed forms show how the optional mask defaults.

## `sources/llvm-project/llvm/test/MC/VE/VOR.s`
Vector logical OR and partial variants `pvor.lo/up/full` with scalar literal sources and masks. Role is the vector logical baseline alongside `VAND/VXOR/VEQV`. Risk is low.

## `sources/llvm-project/llvm/test/MC/VE/VPCNT.s`
Vector population count `vpcnt` with partial and mask variants. Role is preserving unary vector bitcount encoding. Study note: these unary vector op files are structurally very similar.

## `sources/llvm-project/llvm/test/MC/VE/VRAND.s`
Vector random/round? unary op `vrand` with optional mask. Since only encoding/disassembly is visible, role is simply pinning the mnemonic and mask behavior. Risk is low; no semantics inferred beyond opcode identity.

## `sources/llvm-project/llvm/test/MC/VE/VRCP.s`
Vector reciprocal `vrcp.d/s` with partial packed forms and masks. Dependencies are unary FP vector op tables. Role is baseline reciprocal encoding coverage. Study note: `.d` is plain, `.s` becomes packed `up/lo/full` forms.

## `sources/llvm-project/llvm/test/MC/VE/VROR.s`
Vector rotate/right-or style unary/binary op `vror` with optional mask. Role is another unary vector opcode anchor. Risk is low.

## `sources/llvm-project/llvm/test/MC/VE/VRSQRT.s`
Vector reciprocal-square-root `vrsqrt.d/s` with packed and mask variants. Role mirrors `VRCP.s` and `VFSQRT.s` but for reciprocal sqrt. Study note: good file for comparing packed single vs double unary FP encodings.

## `sources/llvm-project/llvm/test/MC/VE/VRSQRTNEX.s`
Tests `.nex` variants of reciprocal sqrt (`vrsqrt.*.nex`, `pvrsqrt.*.nex`). Dependencies are extra mode-bit parsing plus same operand grammar as `VRSQRT.s`. Role is protecting a subtle suffix that could easily be dropped during refactors.

## `sources/llvm-project/llvm/test/MC/VE/VRXOR.s`
Vector XOR-reduction-like unary op `vrxor` with masks. Role is a small vector-unary opcode check. Risk is minimal.

## `sources/llvm-project/llvm/test/MC/VE/VSBS.s`
Vector signed word subtract `vsubs.w.sx/zx`, alias `vsubs.w`, and partial masked forms. Role mirrors `VADS.s` for subtraction. Study note: alias canonicalization is again central.

## `sources/llvm-project/llvm/test/MC/VE/VSBX.s`
Vector signed long subtract `vsubs.l` with scalar/immediate/vector sources and mask. Role is the long-width partner to `VSBS.s`. Risk is low.

## `sources/llvm-project/llvm/test/MC/VE/VSC.s`
Complex vector scatter/store family `vsc`, `vscu`, `vscl`, with `.nc` and `.ot` modifiers, scalar/immediate address controls, and optional mask. Dependencies are rich mixed-operand parsing plus mode-bit selection. Role is a key regression test for irregular vector memory syntax. Study note: `.nc` and `.ot` combine orthogonally, which this file explicitly exercises.

## `sources/llvm-project/llvm/test/MC/VE/VSEQ.s`
Vector sequence-generation `vseq` with partial and masked forms. Role is preserving default-mask behavior and packed-lane aliases. Risk is low.

## `sources/llvm-project/llvm/test/MC/VE/VSFA.s`
Tests `vsfa`, a mixed vector/scalar address/arithmetic op with vector inputs, scalar register or parenthesized literal control, and optional mask. Dependencies are mixed operand grammar and high-arity vector encoding. Role is pinning one of the more syntax-heavy VE vector instructions. Study note: the optional fifth operand `%vm11` is the mask.

## `sources/llvm-project/llvm/test/MC/VE/VSHF.s`
Vector shuffle `vshf` with two vector inputs and scalar/immediate shuffle control. Role is important because operand ordering is nontrivial and `%vix` is supported. Risk is field-order regressions.

## `sources/llvm-project/llvm/test/MC/VE/VSLA.s`
Vector arithmetic-left-shift word family `vsla.w.sx/zx`, partial aliases, and masks. Dependencies are packed-lane mode bits and scalar/vector shift-count parsing. Role is vector shift baseline for word elements. Study note: some spellings canonically disassemble to partial `.lo` forms.

## `sources/llvm-project/llvm/test/MC/VE/VSLAX.s`
Vector left-shift long `vsla.l` with scalar/immediate/vector counts and optional mask. Role is long-width partner to `VSLA.s`. Risk is low.

## `sources/llvm-project/llvm/test/MC/VE/VSLD.s`
Vector shift-left-double `vsld` taking a vector pair `(%v22, %v23)` plus scalar/immediate count and optional mask. Dependencies are special paired-vector operand syntax and mask encoding. Role is a valuable parser test for unusual tuple-like vector operands. Study note: the parenthesized vector pair is the main feature here.

## `sources/llvm-project/llvm/test/MC/VE/VSLL.s`
Vector logical left shift with partial and mask forms. Role mirrors scalar `SLL.s` but in vector lane domain. Risk is low.

## `sources/llvm-project/llvm/test/MC/VE/VSRA.s`
Vector arithmetic right shift word family with `.sx/.zx`, partial forms, and masks. Dependencies are similar to `VSLA.s`. Role is a dense alias/variant test for vector shifts. Study note: like `VSLA.s`, several spellings collapse to one canonical form.

## `sources/llvm-project/llvm/test/MC/VE/VSRAX.s`
Vector arithmetic right shift long `vsra.l` with scalar/immediate/vector counts and optional mask. Role is long-width partner to `VSRA.s`. Risk is low.

## `sources/llvm-project/llvm/test/MC/VE/VSRD.s`
Vector shift-right-double `vsrd` with paired-vector source operand and scalar/immediate count plus masks. Role mirrors `VSLD.s` for right shifts. Study note: again, tuple vector syntax is the distinctive parser coverage.

## `sources/llvm-project/llvm/test/MC/VE/VSRL.s`
Vector logical right shift with partial and mask variants. Role is baseline vector shift-right coverage. Risk is low.

## `sources/llvm-project/llvm/test/MC/VE/VST.s`
Very broad vector store-family test: `vst`, `vstu`, `vstl`, `vst2d`, `vstu2d`, `vstl2d`, each with `.nc`, `.ot`, and optional explicit mask registers. Dependencies are vector memory opcode tables, mask defaulting, and address parser. Role is foundational vector-store coverage and one of the most ABI-relevant VE MC tests here. Risk: many sibling opcodes and modifier combinations mean this file is sensitive to table or pretty-printer churn.

## `sources/llvm-project/llvm/test/MC/VE/VSUB.s`
Vector unsigned subtract `vsubu.l/w` with partial and mask forms. Role is the unsigned counterpart to `VSBS/VSBX`. Study note: like other vector unsigned word ops, the `.w` form canonicalizes through `pvsubu.lo`.

## `sources/llvm-project/llvm/test/MC/VE/VSUMS.s`
Vector reduction sum on word elements `vsum.w.sx/zx` with masks. Dependencies are reduction opcode tables and signedness mode bits. Role is reduction-family baseline for word width. Risk is low.

## `sources/llvm-project/llvm/test/MC/VE/VSUMX.s`
Vector reduction sum on long elements `vsum.l` with masks. Role is long-width partner to `VSUMS.s`. Study note: fewer variants make this a simpler reduction anchor.

## `sources/llvm-project/llvm/test/MC/VE/VXOR.s`
Vector logical XOR and partial masked variants. Role is the vector logical-op baseline alongside `VAND/VOR/VEQV`. Risk is low.

## `sources/llvm-project/llvm/test/MC/VE/XOR.s`
Scalar `xor` across register, immediate, and parenthesized literal sources. Dependencies are scalar logical tables and literal parser. Role is core scalar bitwise-op coverage.

## `sources/llvm-project/llvm/test/MC/VE/XORM.s`
Mask-register XOR `xorm` with `%vm` operands. Role is the mask-domain logical XOR anchor. Risk is minimal.

## `sources/llvm-project/llvm/test/MC/VE/data-reloc-error.s`
Negative VE data-relocation test showing unsupported relocation widths: `.byte`, `.2byte`, and PC-relative `.8byte` against `_GLOBAL_OFFSET_TABLE_`. Dependencies are object writer relocation-size checks and GOT symbol special handling; role is guarding error diagnostics for invalid data relocation requests. Study note: the comment explains why `_GLOBAL_OFFSET_TABLE_` is chosen: it forces GOT allocation behavior without extra file context.

## `sources/llvm-project/llvm/test/MC/VE/data-reloc.s`
Positive VE data-relocation test for `.4byte` absolute/PC-relative and `.8byte` absolute relocations against `_GLOBAL_OFFSET_TABLE_`, checking emitted `R_VE_REFLONG`, `R_VE_SREL32`, and `R_VE_REFQUAD`. Role is the success-path counterpart to `data-reloc-error.s`. Risk is low and object-writer focused.

## `sources/llvm-project/llvm/test/MC/VE/data-size-error.s`
Negative literal-size test for VE data directives (`.byte/.short/.word/.int/.long/.quad/.llong`) plus malformed trailing tokens. Dependencies are assembler expression evaluation, directive width limits, and diagnostics. Role is protecting overflow checking and parser rejection in data-directive handling. Study note: `.word` has a slightly different diagnostic wording than others, which this file intentionally freezes.

## `sources/llvm-project/llvm/test/MC/VE/data.s`
Positive data-directive test for VE assembly printing and emitted object bytes across `.2byte/.4byte/.8byte/.byte/.short/.word/.int/.long/.quad/.llong`. Dependencies are directive width semantics and endianness-sensitive object emission; role is confirming target-specific directive aliases and byte layout. Study note: object dump contents show VE’s little-endian emission clearly.

## `sources/llvm-project/llvm/test/MC/VE/lit.local.cfg`
Marks VE MC tests unsupported unless `VE` is enabled in `config.root.targets`. Integration role is standard lit target gating. Risk is negligible.

## `sources/llvm-project/llvm/test/MC/VE/register.s`
Tests VE symbolic scalar register aliases like `%fp`, `%sp`, `%sl`, `%tp`, `%got`, `%plt`, `%lr`, ensuring they assemble/disassemble to concrete `%sN` registers in code and object disassembly. Dependencies are register alias tables and branch/load syntax. Role is ABI-significant because these names surface in codegen and assembly source. Study note: this is one of the few VE files exercising human-friendly register names rather than raw `%sN`.

## `sources/llvm-project/llvm/test/MC/VE/sym-br.s`
Symbolic branch relocation test for `b.l.t` and `br.l.t` with plain symbol, symbol+offset, and base-register forms. Dependencies are relocation selection (`R_VE_REFLONG` vs `R_VE_SREL32`) and symbolic expression parsing. Role is validating control-flow relocation emission. Risk is low but relocation offsets are layout-sensitive.

## `sources/llvm-project/llvm/test/MC/VE/sym-got.s`
Tests GOT-based address materialization using `@pc_lo/@pc_hi` for `_GLOBAL_OFFSET_TABLE_` and `@got_lo/@got_hi` for `dst`, plus the expected relocation types `R_VE_PC_LO32`, `R_VE_PC_HI32`, `R_VE_GOT_LO32`, `R_VE_GOT_HI32`. Role is critical VE PIC/GOT relocation coverage. Study note: `sic` + `lea.sl` sequence is the canonical VE pattern for multi-part address formation.

## `sources/llvm-project/llvm/test/MC/VE/sym-gotoff.s`
Similar to `sym-got.s`, but uses `@gotoff_lo/@gotoff_hi` for `src` and then loads via GOT base. Dependencies are GOTOFF relocation handling and the same PC-relative GOT base sequence. Role is validating non-GOT-entry symbol addressing relative to GOT. Risk is low and relocation-writer focused.

## `sources/llvm-project/llvm/test/MC/VE/sym-lea.s`
Simple symbolic `lea` test for absolute symbol and symbol-minus-current-location expression, expecting `R_VE_REFLONG` and `R_VE_SREL32`. Role is the minimal relocation smoke test for VE `lea`. Study note: the local label in printed assembly proves the assembler rewrites `tgt2-.` into label-relative form.

## `sources/llvm-project/llvm/test/MC/VE/sym-tls.s`
TLS General Dynamic relocation sequence test using `x@tls_gd_lo/hi` and `__tls_get_addr@plt_lo/hi`, followed by `bsic`. Dependencies are TLS relocation parsing, PLT relocations, and canonical call-sequence assembly. Role is important ABI/toolchain coverage for VE TLS codegen. Risk: any change in canonical PIC/TLS materialization will intentionally break this.

## `sources/llvm-project/llvm/test/MC/VE/sym-tpoff.s`
Tests local-exec-style thread-pointer offset materialization with `x@tpoff_lo/hi` into `%s34`, then adds `%s14` (thread pointer). Dependencies are TPOFF relocation emission and register alias expectations. Role is VE TLS local-offset coverage. Study note: this is the simpler TLS counterpart to `sym-tls.s`.

## `sources/llvm-project/llvm/test/MC/VE/symbols.s`
General symbol relocation test for `lea`, `@lo/@hi`, and symbol+constant addends (`var+8`). Dependencies are `R_VE_REFLONG`, `R_VE_LO32`, `R_VE_HI32` emission and addend handling. Role is a baseline symbolic-address materialization check. Risk is low and object-writer focused.

## `sources/llvm-project/llvm/test/MC/WebAssembly/alias-offset.s`
Tests WebAssembly symbol aliases created via `.set sym_b, sym_a + 4`, verifying symbol table size/address propagation and that code relocations still reference `sym_a`/`sym_b` correctly. Dependencies are wasm object writer symbol-table layout, relocation emission (`R_WASM_MEMORY_ADDR_*`), and disassembly. Role is ABI-relevant because alias-with-offset must preserve object semantics. Study note: `sym_b` becomes a data object starting mid-object, with size adjusted to the suffix.

## `sources/llvm-project/llvm/test/MC/WebAssembly/alias.s`
Simpler wasm alias test where `.set sym_b, sym_a` should create an exact data-symbol alias with the same address and size. Role is baseline symbol-alias emission coverage. Risk is low.

## `sources/llvm-project/llvm/test/MC/WebAssembly/annotations-typecheck.s`
Regression test ensuring block annotations do not trigger an “end marker mismatch” diagnostic when there is an unrelated type-checking error inside a block. Dependencies are wasm type checker and annotation printer/parser. Role is isolating diagnostic layering behavior. Study note: it is explicitly about not emitting a secondary bogus parser error.

## `sources/llvm-project/llvm/test/MC/WebAssembly/annotations.s`
Large positive annotation-printing test for wasm exception handling and block signatures: `try/catch/catch_all/rethrow/delegate/try_table`, block/loop type annotations, and branch label comments. Dependencies are wasm structured-control parser, EH feature flag, tag types, and pretty-printer annotation logic. Role is locking down human-readable assembly output, especially label-depth comments and typed block formatting. Risk: comments and label numbering are golden-text sensitive, but that is the point here.

## `sources/llvm-project/llvm/test/MC/WebAssembly/atomics-encodings.s`
Broad positive encoding suite for wasm atomics without type checking, covering notify/wait, `atomic.fence`, atomic loads/stores, all RMW ops, and cmpxchg across widths. Dependencies are atomic feature-gated opcode tables and immediate alignment/offset encoding. Role is foundational encoding coverage for the atomic opcode space. Study note: this file is essentially the opcode map for the `0xfe` prefixed atomics extension.

## `sources/llvm-project/llvm/test/MC/WebAssembly/atomics-orderings-errors.s`
Negative test for memory-ordering operands when `+relaxed-atomics` is absent: `acqrel` and `seqcst` should diagnose as feature-gated. Dependencies are feature checking and ordering-operand parsing. Role is guarding correct gating of newer ordering syntax instead of silently accepting it. Risk is low.

## `sources/llvm-project/llvm/test/MC/WebAssembly/atomics-orderings.s`
Positive relaxed-atomics ordering test with encoding and disassembly coverage for `seqcst` vs `acqrel`, plus behavior when the disassembler lacks explicit relaxed-atomics feature flags. Dependencies are wasm atomic ordering parser/printer, encoder, and tolerant disassembler logic. Integration role is important because it freezes both binary encoding and graceful pretty-print fallback. Study note: the file documents the policy that missing disassembler attrs suppress `seqcst` printing but still print `acqrel`.

## `sources/llvm-project/llvm/test/MC/WebAssembly/bad-fixup-expr.s`
Negative wasm fixup-expression test for invalid cross-section subtraction, subtraction involving undefined symbols, and unsupported relocation subtraction in code. Dependencies are wasm relocation-expression legality checks and section-aware symbol evaluation. Role is protecting object-writer constraints that differ from ELF-like assemblers. Study note: same-section subtraction is allowed and explicitly checked not to emit diagnostics.

## `sources/llvm-project/llvm/test/MC/WebAssembly/basic-assembly-errors.s`
Mixed negative wasm parser/type-check/EH diagnostics: invalid `f32.const`, object symbols in text, unmatched/end-mismatched structured control, malformed `try_table` annotations, unknown catch type, and unmatched constructs at function end. Dependencies are wasm parser, type checker, EH syntax support, and error recovery. Role is a broad regression net for structured-control diagnostics. Risk/study note: because many errors are stacked deliberately, recovery quality is part of what this file is testing.
