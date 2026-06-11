## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/bitrev.s`
Purpose: MC encoding/disassembly coverage for LSX vector bit-reverse ops, both register forms (`vbitrev.{b,h,w,d}`) and immediate forms (`vbitrevi.{b,h,w,d}`). It depends on `llvm-mc`, `llvm-objdump`, and `FileCheck`; integration-wise it proves mnemonic parsing plus exact opcode bytes, with study value in the element-width-specific immediate ranges that are validated more exhaustively in `invalid-imm.s`.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/bitsel.s`
Single-instruction smoke test for `vbitsel.v`, verifying both textual round-trip and one concrete encoding. Risk: this is minimal coverage for a 4-operand instruction, so operand-order regressions outside this exact sample would need broader tests elsewhere.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/bitseli.s`
Checks `vbitseli.b` immediate-form assembly/disassembly and byte encoding. It complements `bitsel.s` by pinning the immediate variant; boundary behavior is intentionally delegated to `invalid-imm.s`.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/bitset.s`
Covers LSX bit-set instructions across element widths and immediate/register forms: `vbitset{,i}.{b,h,w,d}`. Important symbols are the per-width immediates and expected encodings; study note: this file is useful for spotting opcode-family layout differences between register and immediate encodings.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/bsll.s`
Verifies one `vbsll.v` byte encoding and disassembly. Its integration role is narrow but important because byte-shift-left-by-immediate uses a dedicated encoding family with range checking validated elsewhere.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/bsrl.s`
Mirror of `bsll.s` for `vbsrl.v`. The main risk is sparse operand coverage; the file’s value is pinning the opcode and immediate placement for right shifts.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/clo.s`
Tests vector count-leading-ones instructions `vclo.{b,h,w,d}`. It ensures width-specific mnemonics map to distinct encodings and disassemble canonically.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/clz.s`
Equivalent coverage for `vclz.{b,h,w,d}`. Study note: together with `clo.s`, this helps distinguish unary lane-wise count ops that share similar opcode neighborhoods.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/div.s`
Validates signed and unsigned LSX vector divide instructions across widths: `vdiv.*` and `vdiv.*u`. Integration role: backend opcode tables and disassembler aliases for signed/unsigned families; risk is no divide-by-zero semantic testing since this is MC-only.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/exth.s`
Covers lane-extension-high instructions for signed and unsigned families (`vexth.*`, `vexth.*u.*u`). Important symbols are the widening path names (`h.b`, `w.h`, `d.w`, `q.d`) that encode type-flow directly in the mnemonic.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/extl.s`
Minimal coverage for low-half extension ops `vextl.q.d` and `vextl.qu.du`. It integrates with the same widening instruction tables as `exth.s` but only exercises the `q.d` forms.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/extrins.s`
Tests `vextrins.{b,h,w,d}` with 8-bit immediates, checking one sample per width. Study note: the file is especially useful for instruction formats where one immediate encodes sub-lane insert/extract control rather than a simple shift count.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/fadd.s`
MC coverage for floating vector add `vfadd.{s,d}`. It confirms scalar-width suffix selection and exact opcode bytes for LSX FP arithmetic.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/fclass.s`
Verifies FP classification ops `vfclass.{s,d}`. Integration role: unary FP vector decoding and suffix-specific opcode selection; no semantic class-mask behavior is tested here.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/fcmp.s`
Broad comparison-matrix test for LSX FP compares, covering ordered/unordered, signaling/quiet, equality/ordering predicates across `.s` and `.d`. This is one of the denser opcode-table tests in the subset; risk is that it validates encoding selection, not result-mask semantics or NaN behavior.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/fcvt.s`
Checks two 3-operand FP convert forms: `vfcvt.h.s` and `vfcvt.s.d`. Study note: unlike many unary convert files, this one exercises paired-source packing/conversion encodings.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/fcvth.s`
Covers high-half FP widening convert ops `vfcvth.s.h` and `vfcvth.d.s`. It integrates with the disassembler’s half/high naming, which is easy to regress because low/high families are split across files.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/fcvtl.s`
Low-half companion to `fcvth.s`, testing `vfcvtl.s.h` and `vfcvtl.d.s`. Purpose is to pin separate opcodes for low-half extraction during widening.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/fdiv.s`
Tests `vfdiv.{s,d}`. It is a straightforward arithmetic encoding check, useful mainly as a regression guard for FP opcode numbering.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/ffint.s`
Covers integer-to-float conversions and split-lane variants: `vffint.*`, `vffintl.d.w`, `vffinth.d.w`, plus one 3-operand `vffint.s.l`. Important because this mixes unary and ternary encodings inside one instruction family.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/flogb.s`
Verifies `vflogb.{s,d}` encoding/disassembly. Risk is intentionally narrow coverage, but it anchors a less-common unary FP opcode.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/fmadd.s`
Tests fused multiply-add `vfmadd.{s,d}` with 4 operands. Integration role: operand ordering and opcode-family selection for ternary FP MAC operations.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/fmax.s`
Checks `vfmax.{s,d}`. It is a simple MC regression test for width-specific max encodings.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/fmaxa.s`
Verifies absolute-max variants `vfmaxa.{s,d}`. Study note: useful to separate plain max from abs-max opcode tables.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/fmin.s`
MC coverage for `vfmin.{s,d}`. Same pattern as `fmax.s`, focused on encoding stability.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/fmina.s`
Checks absolute-min forms `vfmina.{s,d}`. Like `fmaxa.s`, it guards a nearby but distinct opcode family.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/fmsub.s`
Tests fused multiply-subtract `vfmsub.{s,d}`. Important symbols are the 4-register operand order and expected bytes; no arithmetic semantics are in scope.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/fmul.s`
Verifies `vfmul.{s,d}` encodings. Integration role is basic FP binary-op coverage.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/fnmadd.s`
Covers negated fused multiply-add `vfnmadd.{s,d}`. Study note: this is primarily useful because negated FMA mnemonics are easy to alias incorrectly in assemblers/disassemblers.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/fnmsub.s`
Companion test for `vfnmsub.{s,d}`. It guards both mnemonic spelling and the separate negated-subtract opcode encodings.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/frecip.s`
Checks reciprocal and reciprocal-estimate ops: `vfrecip.{s,d}` and `vfrecipe.{s,d}`. Integration role: distinguish exact vs estimate mnemonic families in unary FP decode tables.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/frint.s`
Covers FP rounding instructions across multiple rounding modes: nearest-even, toward-zero, plus/minus infinity, and default `vfrint`, for `.s` and `.d`. This is a good study file for how LSX encodes many mode variants as nearby unary opcodes rather than immediates.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/frsqrt.s`
Verifies reciprocal square-root and estimate forms: `vfrsqrt.*` and `vfrsqrte.*`. Risk is limited sample count, but the file fixes the spelling and opcode split between precise and estimate variants.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/frstp.s`
Tests `vfrstp.{b,h}` and immediate forms `vfrstpi.{b,h}`. Important because this family mixes register and immediate encodings with width-dependent immediate ranges.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/fsqrt.s`
Covers `vfsqrt.{s,d}` unary FP operations. It is a basic opcode/disassembly guard.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/fsub.s`
Verifies `vfsub.{s,d}`. Integration role is routine FP binary arithmetic coverage.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/ftint.s`
Large conversion test for FP-to-int instructions, including rounding modes, signed/unsigned targets, width changes, and split low/high lane forms (`vftintl`, `vftinth`, `vftintrnel`, etc.). This is one of the most valuable LSX MC files here because it exercises many closely related mnemonics and encoding families that can drift independently.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/haddw.s`
Covers widening half-add instructions for signed and unsigned paths (`vhaddw.*` / `vhaddw.*u.*u`). It validates mnemonic type-flow and opcode selection for widening arithmetic.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/hsubw.s`
Companion widening half-subtract coverage (`vhsubw.*`). Study note: pairs naturally with `haddw.s` to understand signed/unsigned widening subtraction naming.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/ilv.s`
Tests interleave-low/high families `vilvl.*` and `vilvh.*` across widths. Integration role: pin operand order and high-vs-low opcode split for data-shuffle instructions.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/insgr2vr.s`
Validates scalar GPR-to-vector insertion with indexed element selection: `vinsgr2vr.{b,h,w,d}`. Important detail: disassembly canonicalizes GPR numbers to ABI names (`$t8`, `$a1`, etc.), so this file checks both encoding and register-name presentation.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/invalid-imm.s`
Diagnostic test for out-of-range LSX immediates over many instruction families and width-specific encodings. Its purpose is backend operand validation, error-text stability, and exact range messages; study note: this is the best reference in the subset for how LSX immediate classes (`uimm1..uimm8`, `simm*`, scaled offsets) map to instruction groups.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/ld.s`
Checks vector load forms `vld` and indexed `vldx`, including ABI-name disassembly for GPRs and a signed offset example. Integration role: memory-format encoding and operand pretty-printing.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/ldi.s`
Tests `vldi` plus `vrepli.{b,h,w,d}` canonicalization, with object disassembly expected to print some `vrepli` encodings back as `vldi` immediates. That makes this file important for alias/canonical-disassembly behavior, not just raw encoding.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/ldrepl.s`
Verifies replicate-load instructions `vldrepl.{b,h,w,d}` with scaled immediate offsets and ABI GPR names. Study value: the offset scaling differs by element width, matching the diagnostics in `invalid-imm.s`.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/madd.s`
Simple signed multiply-add coverage for `vmadd.{b,h,w,d}`. It anchors one concrete encoding per width.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/maddw.s`
Extensive widening multiply-add matrix, covering even/odd lane selection, signed/unsigned inputs, and mixed signedness suffixes like `vmaddwev.h.bu.b`. This file is dense but high-value because the mnemonic encodes lane parity, widening destination, and signedness, all of which must map correctly in the assembler tables.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/max.s`
Tests signed and unsigned vector max, plus immediate forms `vmaxi.*` and `vmaxi.*u`. Integration role: confirm split between signed immediate ranges and unsigned immediate ranges in instruction parsing.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/min.s`
Companion coverage for signed/unsigned min and immediate min instructions. Study note: together with `max.s`, it helps trace where signed immediates become unsigned-only forms.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/mod.s`
Validates signed/unsigned vector modulo instructions across widths (`vmod.*`, `vmod.*u`). It is MC-only, so arithmetic edge cases are outside scope.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/mskgez.s`
Single check for `vmskgez.b`. Risk is obvious narrowness, but it still pins the unary mask-generation opcode family.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/mskltz.s`
Covers `vmskltz.{b,h,w,d}`. Integration role: width-specific encodings for negative-mask extraction.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/msknz.s`
One-instruction smoke test for `vmsknz.b`. It mainly ensures the mnemonic is recognized and encoded.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/msub.s`
Signed multiply-subtract coverage for `vmsub.{b,h,w,d}`. It complements `madd.s` and guards opcode-family separation.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/muh.s`
Checks high-half multiply results for signed and unsigned families (`vmuh.*`, `vmuh.*u`). Study note: useful to distinguish full multiply vs high-half multiply opcodes.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/mul.s`
Basic `vmul.{b,h,w,d}` coverage. It serves as a reference baseline for non-widening multiply encodings.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/mulw.s`
Large widening multiply matrix, mirroring `maddw.s` but for pure multiply (`vmulwev`, `vmulwod`, signed/unsigned/mixed). Important for backend table coverage because parity, width growth, and signedness are all encoded in the mnemonic.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/neg.s`
Tests unary negation `vneg.{b,h,w,d}`. Straightforward opcode/disassembly regression coverage.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/nor.s`
Single test for `vnor.v`. It anchors one logical 3-operand vector opcode.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/nori.s`
Immediate logical-NOR byte test `vnori.b`. Boundary validation is intentionally externalized to `invalid-imm.s`.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/or.s`
Single encoding/disassembly check for `vor.v`. Minimal but useful as a baseline logical op.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/ori.s`
Immediate OR coverage via `vori.b`. Study note: these byte-immediate logical tests collectively verify the 8-bit immediate encoding class.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/orn.s`
Checks `vorn.v`, the OR-with-not vector logical form. It protects mnemonic distinction from `vor.v` and `vnor.v`.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/pack.s`
Covers even/odd packing instructions `vpackev.*` and `vpackod.*` across widths. Integration role: shuffle/data-reformat opcode coverage with width-specific variants.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/pcnt.s`
Verifies population-count instructions `vpcnt.{b,h,w,d}`. It is a unary arithmetic/bit-manipulation opcode guard.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/permi.s`
Single test for immediate word permutation `vpermi.w`. Important mainly because the 8-bit control immediate has its own encoding class.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/pick.s`
Tests even/odd lane pick instructions `vpickev.*` and `vpickod.*`. Study note: this complements `pack.s`; both are shuffle families but with different source-lane selection semantics.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/pickve2gr.s`
Validates extracting vector elements into scalar GPRs for signed and unsigned element types. Important symbols are ABI-name canonicalization and width-dependent immediate element index ranges.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/replgr2vr.s`
Checks scalar-to-vector broadcast from GPRs: `vreplgr2vr.{b,h,w,d}`. Integration role: GPR ABI-name pretty-printing plus opcode-family selection.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/replve.s`
Tests variable-index vector element replication using a GPR selector: `vreplve.{b,h,w,d}`. The file helps separate GPR-indexed selection from immediate-index selection in `replvei.s`.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/replvei.s`
Immediate-index replication coverage `vreplvei.{b,h,w,d}`. Important because index ranges differ by width and are linked to `invalid-imm.s` diagnostics.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/rotr.s`
Covers rotate-right register and immediate forms across widths (`vrotr.*`, `vrotri.*`). Study note: this is the main LSX rotate-family reference in the subset for width-specific immediate limits.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/sadd.s`
Tests signed and unsigned saturating add instructions `vsadd.*` / `vsadd.*u`. Integration role: opcode coverage for saturation arithmetic families.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/sat.s`
Validates saturation-by-immediate instructions `vsat.*` and `vsat.*u` over multiple widths. Useful for immediate-range parsing because the allowed max depends on destination width.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/seq.s`
Covers equality compares and immediate-equality forms: `vseq.*` and `vseqi.*`. Important distinction: immediate variants use signed immediates for signed types, with range errors covered elsewhere.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/set.s`
Checks vector-to-FCC set instructions `vseteqz.v` and `vsetnez.v`. Integration role: interaction between vector operands and floating-condition-code register operands.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/setallnez.s`
Tests `vsetallnez.{b,h,w,d}` producing FCC results. Study note: this family checks “all lanes nonzero,” which is distinct from the any/eqz family below and therefore needs separate decode coverage.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/setanyeqz.s`
Companion FCC-producing tests for `vsetanyeqz.{b,h,w,d}`. It ensures “any equals zero” mnemonics map to distinct opcodes.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/shuf.s`
Covers vector shuffle instructions: 4-operand byte shuffle and 3-operand half/word/dword shuffles. Important because this file exercises two different operand-form classes inside one shuffle family.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/shuf4i.s`
Immediate shuffle control tests `vshuf4i.{b,h,w,d}`. Integration role: 8-bit control-immediate parsing and width-specific opcode selection.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/signcov.s`
Tests `vsigncov.{b,h,w,d}`. It is a narrow opcode-family regression guard for a less common sign-related transform.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/sle.s`
Covers signed/unsigned less-or-equal compare and immediate compare forms: `vsle.*`, `vslei.*`, `vsle.*u`, `vslei.*u`. This is a useful reference for signed-vs-unsigned immediate parsing split and width-specific encoding differences.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/sll.s`
Tests logical left shifts by vector and by immediate: `vsll.*`, `vslli.*`. Integration role: shift-family opcode coverage plus width-dependent immediate placement.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/sllwil.s`
Covers widening left-shift-by-immediate instructions, signed and unsigned (`vsllwil.*`, `vsllwil.*u.*u`). Study note: the mnemonic simultaneously encodes sign extension, widening destination, and shift amount class.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/slt.s`
Tests signed/unsigned less-than compares and immediate forms: `vslt.*`, `vslti.*`, `vslt.*u`, `vslti.*u`. This is one of the clearest files for comparing signed immediate ranges (`[-16,15]`) with unsigned `[0,31]` ranges in LSX compare-immediate instructions.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/sra.s`
Arithmetic right shift coverage for register and immediate forms (`vsra.*`, `vsrai.*`). It anchors width-specific shift-immediate encoding.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/sran.s`
Tests narrowing arithmetic shifts with variable counts: `vsran.b.h`, `vsran.h.w`, `vsran.w.d`. Integration role: narrowing-shift family coverage.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/srani.s`
Immediate narrowing arithmetic shifts `vsrani.{b.h,h.w,w.d,d.q}`. Study note: this family introduces the widest immediate class in the LSX subset because `d.q` uses 7-bit ranges.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/srar.s`
Covers arithmetic right shift with rounding, register and immediate forms (`vsrar.*`, `vsrari.*`). Important because rounding vs non-rounding shift families live in neighboring opcode regions.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/srarn.s`
Tests narrowing arithmetic-right-shift-with-rounding using register counts (`vsrarn.*`). It complements `sran.s` and `srar.s` by combining narrowing and rounding.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/srarni.s`
Immediate narrowing arithmetic-right-shift-with-rounding coverage (`vsrarni.*`). Useful for checking the interaction of narrowing destination width and immediate range class.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/srl.s`
Logical right shift by vector and immediate (`vsrl.*`, `vsrli.*`) across widths. It is the unsigned counterpart baseline to `sra.s`.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/srln.s`
Tests narrowing logical right shifts with variable counts (`vsrln.*`). Integration role: narrowing logical shift family coverage.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/srlni.s`
Immediate narrowing logical right shifts (`vsrlni.*`). Study note: compare with `srani.s` to understand arithmetic vs logical narrowing encodings.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/srlr.s`
Covers logical right shifts with rounding, register and immediate forms (`vsrlr.*`, `vsrlri.*`). It is the logical counterpart to `srar.s`.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/srlrn.s`
Tests narrowing logical-right-shift-with-rounding using register counts (`vsrlrn.*`). It extends the shift-family matrix by combining narrowing and rounding in the logical case.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/srlrni.s`
Immediate narrowing logical-right-shift-with-rounding coverage (`vsrlrni.*`). Important mainly for immediate range validation and mnemonic-table stability.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/ssran.s`
Covers saturating narrowing arithmetic shifts with variable counts (`vssran.*`, `vssran.*u.*`). Integration role: saturation + narrowing + arithmetic shift opcode coverage.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/ssrani.s`
Immediate saturating narrowing arithmetic shift coverage for signed and unsigned destination families (`vssrani.*`). This is one of the more mnemonic-dense files because it mixes saturation mode, signedness, and immediate class.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/ssrarn.s`
Tests saturating narrowing arithmetic-right-shift-with-rounding using register counts (`vssrarn.*`). Study note: combine with `ssran.s` and `srar*` files to see the full saturation/rounding matrix.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/ssrarni.s`
Immediate saturating narrowing arithmetic-right-shift-with-rounding coverage (`vssrarni.*`). It is primarily a backend table regression test for a very dense instruction naming space.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/ssrln.s`
Tests saturating narrowing logical shifts with variable counts (`vssrln.*`, `vssrln.*u.*`). Integration role: logical counterpart to `ssran.s`.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/ssrlni.s`
Immediate saturating narrowing logical-shift coverage (`vssrlni.*`). Important symbols are the mixed signed/unsigned destination mnemonics and 4-element immediate width classes.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/ssrlrn.s`
Tests saturating narrowing logical-right-shift-with-rounding using register counts (`vssrlrn.*`). It completes the register-count saturating logical narrowing family.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/ssrlrni.s`
Immediate saturating narrowing logical-right-shift-with-rounding coverage (`vssrlrni.*`). Risk is limited operand sampling, but the family is large enough that any coverage is valuable.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/ssub.s`
Tests signed and unsigned saturating subtraction (`vssub.*`, `vssub.*u`). This is a straightforward arithmetic-family encoding guard.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/st.s`
Checks vector store forms `vst` and indexed `vstx`, including ABI-name canonicalization for base/index GPRs. Integration role: memory-format encoding and disassembler register naming.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/stelm.s`
Validates element stores `vstelm.{b,h,w,d}` with scaled offsets and lane indices. Study note: the lane-index immediate class and the scaled address immediate class are both visible here and diagnosed in `invalid-imm.s`.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/sub.s`
Covers standard subtract across widths, plus `vsub.q`. It provides baseline arithmetic opcode coverage including the quad-width variant that is not present for every family.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/subi.s`
Tests unsigned subtract-immediate forms `vsubi.{bu,hu,wu,du}`. Important because these use the unsigned immediate class, unlike signed immediate arithmetic families.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/subw.s`
Covers widening subtract instructions for even/odd lanes and signed/unsigned families (`vsubwev`, `vsubwod`, plus unsigned/mixed forms). Integration role: broad widening-subtract opcode-table coverage similar to `mulw.s` and `maddw.s`.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/xor.s`
Single encoding/disassembly check for `vxor.v`. It is a minimal logical-op anchor.

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/xori.s`
Immediate XOR byte test `vxori.b`. Study note: pairs with `ori.s`, `nori.s`, and `bitseli.s` as users of the 8-bit LSX immediate encoding class.

## `sources/llvm-project/llvm/test/MC/LoongArch/lvz/lvz-err.s`
Negative tests for LoongArch LVZ hypervisor/guest CSR instructions: `gcsrrd`, `gcsrwr`, `gcsrxchg`, and `hvcl`. Purpose is operand validation and exact error text, including the special prohibition on `$r0/$r1` for `gcsrxchg`.

## `sources/llvm-project/llvm/test/MC/LoongArch/lvz/lvz.s`
Positive MC coverage for LVZ instructions and their encodings: guest CSR read/write/exchange, `gtlbflush`, and `hvcl`. Integration role: prove the MC layer recognizes the LVZ extension mnemonics and operand formats.

## `sources/llvm-project/llvm/test/MC/M68k/Arith/Classes/MxBiArOp_FMI.s`
Tests immediate-to-memory `add` encodings across indexed, displacement, and indirect addressing forms for byte/word/long sizes. It exercises M68k effective-address encoding composition more than arithmetic semantics.

## `sources/llvm-project/llvm/test/MC/M68k/Arith/Classes/MxBiArOp_FMR.s`
Covers register-to-memory `add` encodings, again across indexed, displaced, and indirect address modes. Important symbols are the EA forms; study note: this file is a good reference for how source data-register selection changes only the opcode high bits while EA bytes stay structured.

## `sources/llvm-project/llvm/test/MC/M68k/Arith/Classes/MxBiArOp_RFRI.s`
Verifies immediate-to-register `eori` on data registers for `.b/.w/.l`, including sign-relevant literal encodings. Integration role: pin literal extension word layout for register destinations.

## `sources/llvm-project/llvm/test/MC/M68k/Arith/Classes/MxBiArOp_RFRI_xEA.s`
Covers immediate-to-register `add`/`adda` forms that use the “xEA” instruction class. It is useful for studying when M68k uses short immediate encodings versus a more general EA-class opcode format.

## `sources/llvm-project/llvm/test/MC/M68k/Arith/Classes/MxBiArOp_RFRM.s`
Tests memory-to-register `add`/`adda` across PC-relative, indexed, displaced, indirect, and absolute-symbol forms. Integration-wise this is a broad EA decoding/encoding test, with risk only that it samples one arithmetic opcode family.

## `sources/llvm-project/llvm/test/MC/M68k/Arith/Classes/MxBiArOp_RFRRF.s`
Checks register-to-register `addx` encodings for byte/word/long. It pins the distinct extend-flag arithmetic opcode family, not generic `add`.

## `sources/llvm-project/llvm/test/MC/M68k/Arith/Classes/MxBiArOp_RFRR_EAd.s`
Verifies register-to-register `eor` encodings. It is effectively the RR counterpart to the immediate `eori` file, focused on EA-class register destination forms.

## `sources/llvm-project/llvm/test/MC/M68k/Arith/Classes/MxBiArOp_RFRR_xEA.s`
Tests register-to-register `add`/`adda`, including address-register sources as legal long operands. Study note: this is one of the clearer places to see data-register vs address-register participation in `add`/`adda`.

## `sources/llvm-project/llvm/test/MC/M68k/Arith/Classes/MxCMP_BI.s`
Covers `cmpi` against absolute immediate addresses in Motorola integer syntax. Integration role: validate absolute-long EA encoding together with immediate-extension sizing.

## `sources/llvm-project/llvm/test/MC/M68k/Arith/Classes/MxCMP_MI.s`
Broad `cmpi` coverage against PC-relative, indexed, displaced, indirect, and memory EAs. This file is a strong study aid for M68k effective-address forms because the compare opcode is stable while only EA encodings vary.

## `sources/llvm-project/llvm/test/MC/M68k/Arith/Classes/MxCMP_RI.s`
Checks immediate compare against data registers (`cmpi`). It is a compact literal/register encoding regression test.

## `sources/llvm-project/llvm/test/MC/M68k/Arith/Classes/MxCMP_RM.s`
Tests memory-to-register `cmp` over many EA forms, including PC-relative and indexed modes. Integration role: compare instruction EA parsing plus destination register selection.

## `sources/llvm-project/llvm/test/MC/M68k/Arith/Classes/MxCMP_RR.s`
Simple register-to-register `cmp` coverage. It provides a baseline for the compare family without EA complexity.

## `sources/llvm-project/llvm/test/MC/M68k/Arith/Classes/MxDiMu.s`
Covers signed/unsigned divide and multiply, 16-bit and long forms (`divs`, `divu`, `muls`, `mulu`, plus `.l`). Important because these instructions use special extension-word formats beyond ordinary binary arithmetic.

## `sources/llvm-project/llvm/test/MC/M68k/Arith/Classes/MxExt.s`
Tests `ext.w` and `ext.l` register sign-extension instructions. It is a small unary arithmetic encoding guard.

## `sources/llvm-project/llvm/test/MC/M68k/Arith/Classes/MxFBinary_FF.s`
Verifies M68040 FP register-to-register binary ops: `fadd`, `fsadd`, `fdadd`, `fsub`, `fmul`, `fdiv` variants. Integration role: M68k FPU opcode-table coverage conditioned on `-mcpu=M68040`.

## `sources/llvm-project/llvm/test/MC/M68k/Arith/Classes/MxFUnary_FF.s`
Companion FPU unary register-to-register coverage for `fabs`, `fneg`, and single/double-precision variants. Risk: narrow operand coverage, but it pins the FPU extension word encodings.

## `sources/llvm-project/llvm/test/MC/M68k/Arith/Classes/MxNEG.s`
Checks `neg` and `negx` over byte/word/long register forms. It is basic unary arithmetic regression coverage.

## `sources/llvm-project/llvm/test/MC/M68k/Arith/Classes/MxNOT.s`
Verifies `not` register encodings across sizes. Minimal but foundational.

## `sources/llvm-project/llvm/test/MC/M68k/Atomics/cas.s`
Tests `cas.{b,w,l}` across indirect, displaced, indexed, and absolute-long addressing on M68020. Integration role: atomic instruction support plus complex EA encoding with extra compare/update register extension words.

## `sources/llvm-project/llvm/test/MC/M68k/Bits/Classes/MxBTST_MI.s`
Large immediate-bit-operation matrix for `bchg`, `bclr`, `bset`, `btst` against memory EAs, including PC-relative `btst`. This is a strong EA-coverage file and also checks that only `btst` is allowed on PC-relative forms here.

## `sources/llvm-project/llvm/test/MC/M68k/Bits/Classes/MxBTST_MR.s`
Register-controlled bit operations against memory EAs, mirroring the EA matrix from `MxBTST_MI.s`. Purpose: verify the register-bit-number encoding path rather than immediate extension-word path.

## `sources/llvm-project/llvm/test/MC/M68k/Bits/Classes/MxBTST_RI.s`
Immediate `btst` against data registers. Very small baseline coverage for the register-target immediate form.

## `sources/llvm-project/llvm/test/MC/M68k/Bits/Classes/MxBTST_RR.s`
Register-bit-number forms of `bchg/bclr/bset/btst` on data registers. It complements `MxBTST_RI.s` by covering the RR encoding family.

## `sources/llvm-project/llvm/test/MC/M68k/Control/Classes/MxBRA.s`
Checks `bra` short and word displacement encodings in Motorola integer syntax. Study note: this is direct branch encoding coverage, not relaxation coverage.

## `sources/llvm-project/llvm/test/MC/M68k/Control/Classes/MxBcc.s`
Matrix test for all standard conditional branches, short and word-displacement forms. Integration role: condition-code opcode selection plus displacement-size handling.

## `sources/llvm-project/llvm/test/MC/M68k/Control/Classes/MxCALL.s`
Covers `jsr` across PC-relative indexed/displaced, absolute, indirect, displaced indirect, and indexed indirect forms. This is one of the main call/jump EA encoding references in the subset.

## `sources/llvm-project/llvm/test/MC/M68k/Control/Classes/MxJMP.s`
Single test for `jmp (%a0)`. Minimal smoke coverage for jump indirect.

## `sources/llvm-project/llvm/test/MC/M68k/Control/Classes/MxNOP.s`
Verifies the canonical `nop` encoding `0x4e71`. Pure opcode smoke test.

## `sources/llvm-project/llvm/test/MC/M68k/Control/Classes/MxRTS.s`
Verifies the canonical `rts` encoding. Minimal but essential control-flow baseline.

## `sources/llvm-project/llvm/test/MC/M68k/Control/Classes/MxScc.s`
Broad test for condition-code set instructions (`st`, `sf`, `shi`, … `sle`) targeting data registers and memory with displacement. Integration role: condition-code opcode matrix plus EA acceptance for the `Scc` family.

## `sources/llvm-project/llvm/test/MC/M68k/Control/branch-pc-rel.s`
PC-relative label-resolution test for `beq` and `bra` against local labels inside one function-like block. It checks fixup emission/encoding size rather than explicit relocation records.

## `sources/llvm-project/llvm/test/MC/M68k/Control/bsr.s`
Tests byte and word `bsr` to local labels. Purpose: assembler fixup sizing for branch-to-subroutine before relaxation complexity is introduced.

## `sources/llvm-project/llvm/test/MC/M68k/Control/bsr32.s`
Extends `bsr.s` for M68020 with long `bsr.l`. Important because 32-bit branch-subroutine offsets only exist on newer CPUs.

## `sources/llvm-project/llvm/test/MC/M68k/Control/call-pc-rel.s`
Tests `jsr` with label-based PC-relative indexed and displaced addressing, and verifies object-time resolved disassembly via `CHECK-OBJ`. Integration role: fixup calculation for PC-relative call EAs.

## `sources/llvm-project/llvm/test/MC/M68k/Control/trap-break.s`
Covers control/trap opcodes `trap`, `bkpt`, `trapv`, and `illegal`. It is a concise smoke test for exception-generation instructions.

## `sources/llvm-project/llvm/test/MC/M68k/Data/Classes/MxFMove_FF.s`
Verifies M68040 FP register-to-register moves: `fmove`, `fsmove`, `fdmove`. Important symbols are the precision-specific opcodes in the FPU extension word.

## `sources/llvm-project/llvm/test/MC/M68k/Data/Classes/MxFMove_FSYS.s`
Tests moves between integer/address registers and FP system registers (`fpcr`, `fpsr`, `fpiar`) using accepted aliases like `%fpc`, `%fps`, `%fpi`. Integration role: alias parsing and special-register encoding.

## `sources/llvm-project/llvm/test/MC/M68k/Data/Classes/MxLEA.s`
Covers `lea` with PC-relative, indexed, and displacement EAs. It is a compact reference for address-calculation operands that produce address-register destinations only.

## `sources/llvm-project/llvm/test/MC/M68k/Data/Classes/MxLink.s`
Tests `link.w`, `link.l`, and `unlk`. Important because `link.l` is an extended form with a 32-bit immediate frame size.

## `sources/llvm-project/llvm/test/MC/M68k/Data/Classes/MxMOVEM_MR.s`
Verifies register-mask-to-memory `movem.l`, including register ranges and predecrement stack form. Study note: the mask layout and predecrement semantics are ABI-relevant even though this is only encoding coverage.

## `sources/llvm-project/llvm/test/MC/M68k/Data/Classes/MxMOVEM_RM.s`
Companion memory-to-register `movem.l` coverage. It ensures the reverse transfer direction uses the correct opcode family while reusing the same mask encoding.

## `sources/llvm-project/llvm/test/MC/M68k/Data/Classes/MxMoveCCR.s`
Tests moves to/from `%ccr` on M68010. Integration role: privileged/special-register move opcode support gated by CPU level.

## `sources/llvm-project/llvm/test/MC/M68k/Data/Classes/MxMoveSR.s`
Equivalent coverage for `%sr` moves on M68010. It distinguishes SR from CCR opcodes.

## `sources/llvm-project/llvm/test/MC/M68k/Data/Classes/MxMove_MI.s`
Immediate-to-memory `move` encodings across indexed, displaced, and indirect EAs. It is mostly an effective-address and literal-extension test for the `move` family.

## `sources/llvm-project/llvm/test/MC/M68k/Data/Classes/MxMove_MM.s`
Large memory-to-memory `move` matrix, including PC-relative, indexed, predecrement, postincrement, indirect, and absolute-long forms. This is one of the best study files here for how M68k `move` composes source and destination EAs into one instruction stream.

## `sources/llvm-project/llvm/test/MC/M68k/Data/Classes/MxMove_MR.s`
Register-to-memory `move` coverage for data and address register sources across indexed/displaced/indirect destinations. Integration role: distinguish data vs address source-register encodings.

## `sources/llvm-project/llvm/test/MC/M68k/Data/Classes/MxMove_RI.s`
Immediate-to-register `move` plus `moveq` coverage. Important because `moveq` is an alias/alternate encoding path for small signed immediates.

## `sources/llvm-project/llvm/test/MC/M68k/Data/Classes/MxMove_RM.s`
Memory-to-register `move` across PC-relative, indexed, displaced, indirect, pre/post inc/dec, and absolute-long forms. It is a broad EA decoding test and also distinguishes destination data vs address register encodings.

## `sources/llvm-project/llvm/test/MC/M68k/Data/Classes/MxMove_RR.s`
Register-to-register `move` coverage, including address register cases. Simple but foundational baseline for data transfer encodings.

## `sources/llvm-project/llvm/test/MC/M68k/Relaxations/PIC/branch.s`
Tests PIC object-layout branch relaxation for `bra`, showing tight, relaxed, and zero-distance cases under `--position-independent`. Important study point: `-show-encoding` still shows the initial short form while final object layout may relax it.

## `sources/llvm-project/llvm/test/MC/M68k/Relaxations/PIC/branch32.s`
Extends PIC branch relaxation on M68020 to 32-bit branch distances. Integration role: assembler/object writer cooperation for choosing 8/16/32-bit displacement forms during layout.

## `sources/llvm-project/llvm/test/MC/M68k/Relaxations/PIC/bsr.s`
PIC relaxation coverage for `bsr`, checking that object layout can choose short or word forms depending on final span. It is the call/subroutine analogue of the branch relaxation tests.

## `sources/llvm-project/llvm/test/MC/M68k/Relaxations/branch.s`
Non-PIC version of branch relaxation coverage. It validates the same displacement growth behavior without PIC-specific relocation context.

## `sources/llvm-project/llvm/test/MC/M68k/Relaxations/branch32.s`
Non-PIC M68020 branch relaxation including 32-bit spans. Study note: compare with PIC version to confirm that final relaxed encodings are target/CPU driven, not PIC driven.

## `sources/llvm-project/llvm/test/MC/M68k/Relaxations/bsr.s`
Non-PIC `bsr` relaxation coverage. It ensures subroutine branches follow the same span-based growth rules as unconditional branches.

## `sources/llvm-project/llvm/test/MC/M68k/Relocations/PIC/data-abs.s`
PIC relocation test for absolute data references and immediate symbol literals, checking `R_68K_8/16/32` and `R_68K_32`. Integration role: object relocation emission under `--position-independent`.

## `sources/llvm-project/llvm/test/MC/M68k/Relocations/PIC/data-gotoff.s`
Tests PIC GOT/GOTOFF-style relocations: `R_68K_GOTOFF8`, `R_68K_GOTOFF16`, and `R_68K_GOTPCREL16`. Study note: the source syntax uses `@GOTOFF` and `@GOTPCREL` modifiers directly in M68k EA syntax.

## `sources/llvm-project/llvm/test/MC/M68k/Relocations/PIC/data-gotpcrel.s`
Verifies `R_68K_GOTPCREL8` and `R_68K_GOTPCREL16` emission for PC-relative GOT references. It checks both assembler syntax and relocation-kind selection.

## `sources/llvm-project/llvm/test/MC/M68k/Relocations/PIC/data-pc-rel.s`
PIC test for ordinary PC-relative relocations `R_68K_PC8` and `R_68K_PC16`, plus a no-relocation literal `(0,%pc)` case. Important because it distinguishes symbolic PC-relative from already-resolved zero displacement.

## `sources/llvm-project/llvm/test/MC/M68k/Relocations/PIC/text-plt.s`
PIC text relocation test for PLT references: `R_68K_PLT16` on `jsr` and `R_68K_PLT32` on `bsr.l`. Integration role: linkage-related relocation support for calls.

## `sources/llvm-project/llvm/test/MC/M68k/Relocations/data-abs.s`
Non-PIC counterpart to PIC absolute relocation tests. It verifies the same relocation kinds without position-independent mode.

## `sources/llvm-project/llvm/test/MC/M68k/Relocations/data-gotoff.s`
Non-PIC coverage for `@GOTOFF` and `@GOTPCREL` relocations. Even without PIC mode, the assembler still needs to emit the correct relocation records for these modifiers.

## `sources/llvm-project/llvm/test/MC/M68k/Relocations/data-gotpcrel.s`
Non-PIC GOTPCREL relocation coverage. It is effectively the base relocation test for these modifiers without PIC flag effects.

## `sources/llvm-project/llvm/test/MC/M68k/Relocations/data-pc-rel.s`
Non-PIC PC-relative relocation test, including the no-relocation resolved `(0,%pc)` case. Useful for confirming symbolic-vs-constant PC-relative handling is mode-independent.

## `sources/llvm-project/llvm/test/MC/M68k/Relocations/text-plt.s`
Non-PIC PLT relocation coverage for `jsr` and `bsr.l`. Integration role: linker-facing relocation emission for call sites.

## `sources/llvm-project/llvm/test/MC/M68k/Relocations/tls.s`
Tests TLS relocation syntax and symbol-table output for `@TPOFF`, `@GOTTPOFF`, `@TLSGD`, `@TLSLD`, and `@TLSLDM`. This is the key M68k TLS MC file in the subset, since it checks both textual disassembly and the exact relocation names visible in `llvm-readelf`.

## `sources/llvm-project/llvm/test/MC/M68k/ShiftRotate/Classes/MxSR_DD.s`
Covers register-count shift/rotate instructions (`lsl/lsr/asr/rol/ror`) on data registers. Integration role: RR shift-rotate opcode coverage.

## `sources/llvm-project/llvm/test/MC/M68k/ShiftRotate/Classes/MxSR_DI.s`
Immediate-count shift/rotate coverage, including the special encoding of count `8`. Study note: this file is useful for the compact 3-bit count field behavior in M68k shift encodings.

## `sources/llvm-project/llvm/test/MC/M68k/instructions.s`
General parser/disassembly smoke test for assorted M68k instructions and aliases, explicitly noting that many encoding tests still live elsewhere. Its role is broader sanity coverage rather than exhaustive byte-level verification.

## `sources/llvm-project/llvm/test/MC/M68k/lit.local.cfg`
lit configuration gate that marks the directory unsupported unless `M68k` is built into `config.root.targets`. This is integration plumbing for test-suite target availability.

## `sources/llvm-project/llvm/test/MC/M68k/operand.s`
Parser test using `-show-inst-operands` to confirm `move.l #123, %d0` is tokenized as mnemonic, immediate, and register operand. It targets operand parsing internals rather than encoding.

## `sources/llvm-project/llvm/test/MC/M68k/pc-rel.s`
Checks PC-relative fixups embedded in larger encodings: a word-sized PC displacement and a smaller indexed-PC fixup. Study note: this complements the branch/call PC-relative tests by stressing fixups not located in the first word.

## `sources/llvm-project/llvm/test/MC/MSP430/addrmode.s`
Comprehensive MSP430 addressing-mode matrix covering source/destination modes for `mov`, `add`, `call`, unary ops, `cmp`, and `bit`. This is the main MSP430 MC reference in the subset for how immediate, symbolic, absolute, indexed, indirect, autoincrement, and constant-generator modes encode.

## `sources/llvm-project/llvm/test/MC/MSP430/altreg.s`
Tests alternate MSP430 register names (`pc`, `sp`, `sr`, `cg`, `fp`) and the `dint` alias from `bic #8, SR`. Purpose: parser aliases and canonical disassembly naming.

## `sources/llvm-project/llvm/test/MC/MSP430/const.s`
Checks constant-generator encodings and some canonical instruction aliases (`clr`). Important because MSP430 has several special immediate encodings that do not consume extra literal words.

## `sources/llvm-project/llvm/test/MC/MSP430/directive-byte-word-long-invalid.s`
Negative parser test for malformed `.byte/.word/.long` directives: leading commas, trailing commas, and missing separators. Integration role: assembler expression parsing and directive diagnostics.

## `sources/llvm-project/llvm/test/MC/MSP430/invalid.s`
Negative instruction test for operand-count errors, illegal destination modes, invalid byte-suffixed mnemonics, and out-of-range jump offsets. It is the core MSP430 diagnostic coverage file in this subset.

## `sources/llvm-project/llvm/test/MC/MSP430/lit.local.cfg`
lit config gate enabling the directory only when `MSP430` is in `config.root.targets`. Pure test-infrastructure plumbing.

## `sources/llvm-project/llvm/test/MC/MSP430/msp430-separator.s`
Parser test for MSP430’s `{` statement separator allowing multiple instructions on one line. Important because this is syntax-specific and not shared with most other backends.

## `sources/llvm-project/llvm/test/MC/MSP430/opcode.s`
Large opcode smoke test for core MSP430 instruction classes, conditional jumps, and many emulated aliases (`adc`, `ret`, `nop`, `clr`, etc.), checking both MC encoding and objdump disassembly. This is the main instruction-table regression file for MSP430 in the prompt.

## `sources/llvm-project/llvm/test/MC/MSP430/refsym-invalid.s`
Negative tests for malformed `.refsym` directives. It verifies directive argument parsing and newline/comma handling.

## `sources/llvm-project/llvm/test/MC/MSP430/refsym.s`
Object-symbol test showing `.refsym __hook` creates an undefined global symbol entry. Integration role: assembler directive to symbol-table emission.

## `sources/llvm-project/llvm/test/MC/MSP430/reloc.s`
Checks MSP430 fixup kinds in `-show-encoding` output and one ELF relocation kind (`R_MSP430_16_BYTE`) in object output. Study note: this is the key visible file for mapping MSP430 syntax to internal fixup kinds like `fixup_16_pcrel_byte` and `fixup_10_pcrel`.

## `sources/llvm-project/llvm/test/MC/MachO/AArch64/arm-darwin-version-min-load-command.s`
Mach-O header test for Darwin AArch64 triples, validating when `LC_BUILD_VERSION` is emitted and what `platform`/`minos` values are derived from the target triple for macOS, iOS, simulators, Mac Catalyst, DriverKit, and xros. Integration-wise this is object-header policy coverage, not instruction encoding.

## `sources/llvm-project/llvm/test/MC/MachO/AArch64/classrefs.s`
Relocation test ensuring a reference in `__objc_classrefs` can produce an external `ARM64_RELOC_UNSIGNED` against a local label symbol (`Lbar`). Important for Mach-O symbol/relocation handling in ObjC data sections.

## `sources/llvm-project/llvm/test/MC/MachO/AArch64/darwin-ARM64-local-label-diff.s`
Section-data test for local-label subtraction materialized into `.quad` values after `.fill` and alignment. Purpose: ensure local label differences are resolved correctly in emitted data, visible through section bytes.

## `sources/llvm-project/llvm/test/MC/MachO/AArch64/darwin-ARM64-no-personality.s`
Compact unwind test for functions with no personality routine on macOS arm64, using `.cfi_*` directives and checking resulting `__compact_unwind` encodings. This integrates AArch64 CFI parsing, Mach-O unwind emission, and objdump unwind decoding.

## `sources/llvm-project/llvm/test/MC/MachO/AArch64/darwin-ARM64-reloc.s`
Dense Mach-O relocation coverage for AArch64 branches, `adrp`/`page`/`pageoff`, GOT loads, addends, subtractors, and pointer-to-GOT relocations in text and data. This is the strongest relocation-mechanics file in the subset: it tests not just kinds but also pairing/order of addend relocations and section-vs-symbol selection.

## `sources/llvm-project/llvm/test/MC/MachO/AArch64/data-in-code.s`
Tests Mach-O data-in-code table emission from `.data_region` / `.end_data_region` markers, including `jt32/jt16/jt8` region kinds. Integration role: assembly directives to Mach-O `DataInCode` metadata rather than codegen itself.
