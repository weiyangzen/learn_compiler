## `sources/llvm-project/llvm/test/MC/RISCV/compress-rv64i.s`
Purpose: MC regression for RV64-only compressed `C` forms, checking assembler aliases, canonical no-alias spellings, emitted bytes, and round-trip disassembly.

Important symbols/configuration: uses `llvm-mc -triple riscv64 -mattr=+c`, with both default alias printing and `-M no-aliases`; exercises `c.ld`, `c.sd`, `c.addiw`, `c.subw`, `c.addw`, `c.ldsp`, `c.sdsp` via ordinary mnemonics like `ld`, `sd`, `addiw`, `subw`, `addw`.

Dependencies/integration: depends on `llvm-mc`, `llvm-objdump`, and `FileCheck`; sits in the RISCV MC test suite to validate encoding selection and disassembler rendering for compressed RV64I-only instructions.

Risks: two alias checks are effectively missing because `CHEACK-ALIAS` is misspelled on the `addiw` and `subw` cases, so those alias expectations are not enforced. The duplicated `addw` coverage also implicitly tests operand canonicalization (`addw s0, a5, s0` compressing to `c.addw s0, a5`).

Study notes: useful for seeing which uncompressed spellings the assembler is expected to fold into compressed encodings, and how stack-pointer forms (`ld/sp`, `sd/sp`) are distinguished from generic base-register forms.

## `sources/llvm-project/llvm/test/MC/RISCV/compressed-relocations.s`
Purpose: verifies relocation behavior for compressed control-flow instructions targeting unresolved symbols.

Important symbols/configuration: uses `riscv32` with `+c`, and a second object test with `+c,+relax`; instructions under test are `c.jal foo` and `c.bnez a0, foo`.

Dependencies/integration: depends on `llvm-mc`, `llvm-readobj`, and `FileCheck`; this is an assembler/object-format test rather than a pure encoding test, validating relocation selection and relaxability metadata.

Risks: coverage is narrow by design: it checks relocation classes (`R_RISCV_JAL`, optionally followed by `R_RISCV_RELAX`) and printed instruction spelling, not final relaxed code generation.

Study notes: the comments document the intended relaxation pipeline clearly: compressed jump/branch relocates as a JAL-class relocation, and branch-to-unresolved-symbol cases may later expand further.

## `sources/llvm-project/llvm/test/MC/RISCV/compressed-zicfiss.s`
Purpose: tests compressed shadow-stack related instructions associated with Zicfiss/Zcmop/Zimop feature gating and encodings.

Important symbols/configuration: runs on both `riscv32` and `riscv64`; positive paths use `+experimental-zicfiss,+zcmop` and separately `+zcmop,+zimop`; negative path omits required extensions. Instructions covered are `sspopchk`/`c.sspopchk` and `sspush`/`c.sspush`.

Dependencies/integration: depends on `llvm-mc`, `llvm-objdump`, and `FileCheck`; validates both assembly-time encoding and objdump rendering under multiple feature combinations.

Risks: the file intentionally encodes policy nuance from the spec discussion in comments: compressed forms require `Zcmop`, while uncompressed spellings require `Zimop`. If backend feature requirements change, this file will need coordinated updates.

Study notes: strong example of extension-gating tests that separate mnemonic aliasing from actual feature predicates; both register-name aliases (`x1`/`ra`, `x5`/`t0`) and prefixed compressed mnemonics are exercised.

## `sources/llvm-project/llvm/test/MC/RISCV/corev/XCValu-invalid.s`
Purpose: negative parser/validator coverage for CORE-V ALU (`+xcvalu`) instructions.

Important symbols/configuration: assembled with `llvm-mc -triple=riscv32 --mattr=+xcvalu`; checks operand-count failures, invalid register operands such as literal `0` in register positions, and immediate range enforcement for the saturating/rounding forms (`[0, 31]`).

Dependencies/integration: pure assembler diagnostics test using `FileCheck --check-prefixes=CHECK-ERROR`; complements the valid XCValu encoding file.

Risks: this file is exhaustive but repetitive, so it is easy for instruction additions/renames to leave gaps or stale diagnostics. It also reveals alias policy indirectly: `cv.slet`/`cv.sletu` appear here as accepted instruction families for error testing, while the valid file shows canonical output may normalize to `cv.sle`/`cv.sleu`.

Study notes: good map of operand classes in this extension:
- 2-register unary ops like `cv.abs`, `cv.extbz`, `cv.extbs`, `cv.exths`, `cv.exthz`
- 3-register ops like `cv.max`, `cv.min`, `cv.addnr`
- 3-register-plus-immediate ops with 5-bit immediates like `cv.addrn`, `cv.subun`

## `sources/llvm-project/llvm/test/MC/RISCV/corev/XCValu-valid.s`
Purpose: positive encoding/disassembly coverage for the CORE-V ALU extension.

Important symbols/configuration: uses `riscv32`, `--mattr=+xcvalu`, `-M no-aliases`, object round-trip with `llvm-objdump`, plus a no-extension rejection path. It covers a broad matrix of unary, ternary, and ternary-plus-immediate instructions with representative register choices and immediates `0`, `16`, `31`.

Dependencies/integration: validates assembler encoding bytes, objdump canonical mnemonics, and extension gating for XCValu.

Risks: alias/canonicalization behavior is part of the contract here. `cv.slet`/`cv.sletu` assemble, but the checked disassembly output is `cv.sle`/`cv.sleu`; that means mnemonic normalization is intentional and must stay stable if tests are to remain meaningful.

Study notes: this file is the clearest visible inventory of XCValu instruction families and opcode differentiation. The immediate-bearing instructions show a consistent 5-bit immediate field pattern, while register-only variants differ mainly in the high opcode byte.

## `sources/llvm-project/llvm/test/MC/RISCV/corev/XCVbi-invalid.s`
Purpose: negative tests for CORE-V immediate branching (`+xcvbi`).

Important symbols/configuration: covers `cv.beqimm` and `cv.bneimm`; checks invalid register operands, comparison-immediate range `[-16, 15]`, and branch-target immediate alignment/range constraints requiring 2-byte multiples in `[-4096, 4094]`.

Dependencies/integration: assembler diagnostics only, using `FileCheck` on stderr.

Risks: only immediate-form diagnostics are covered here; symbolic branch targets are handled in the positive file. If fixup kinds or symbolic parsing change, this file will not catch that.

Study notes: the file makes the operand model explicit: `(reg, small signed compare-immediate, branch displacement)`.

## `sources/llvm-project/llvm/test/MC/RISCV/corev/XCVbi.s`
Purpose: positive encoding, disassembly, and fixup coverage for CORE-V immediate-branch instructions.

Important symbols/configuration: tests `cv.beqimm` and `cv.bneimm` with numeric targets and label targets; labels `label1` and `label2` anchor branch disassembly and relocation/fixup checks. Uses `llvm-mc -show-encoding`, `llvm-objdump -M no-aliases`, and a no-extension rejection path.

Dependencies/integration: validates MC parsing, encoding bytes, symbolic fixup generation (`fixup_riscv_branch`), and objdump rendering for XCVbi.

Risks: the label-target checks rely on exact displayed offsets and fixup naming, so formatting changes in MC output could break the test without semantic regressions.

Study notes: the quoted-byte syntax with `'A'` markers is the usual LLVM convention for bytes participating in a relocation/fixup. This file is a compact example of that style.

## `sources/llvm-project/llvm/test/MC/RISCV/corev/XCVbitmanip-invalid.s`
Purpose: negative operand validation for CORE-V bit-manipulation instructions.

Important symbols/configuration: assembled under `+xcvbitmanip`; exercises:
- immediate width/range checks for insert/extract/bit set-clear operations, mostly `[0, 31]`
- narrower selector range for `cv.bitrev`’s mode operand `[0, 3]`
- register-only forms such as `cv.extractr`, `cv.bclrr`, `cv.ror`, `cv.ff1`, `cv.fl1`, `cv.clb`, `cv.cnt`

Dependencies/integration: assembler diagnostics test only.

Risks: diagnostics are highly shape-sensitive, so any change to operand parsing order may alter which error message appears first. There is also minor trailing-space inconsistency in a few expected messages, which can make maintenance brittle.

Study notes: this file exposes two instruction families: immediate-field bit slicing (`extract`, `insert`, `bclr`, `bset`, `bitrev`) and register-driven variants (`extractr`, `insertr`, `bclrr`, `bsetr`, `ror`) plus bit-scan/count unary ops.

## `sources/llvm-project/llvm/test/MC/RISCV/corev/XCVbitmanip.s`
Purpose: positive encoding/disassembly coverage for CORE-V bit-manipulation instructions.

Important symbols/configuration: uses `riscv32`, `+xcvbitmanip`, encoding checks, object round-trip, and no-extension rejection. It samples low/mid/high immediates and multiple register classes across:
- immediate-field ops: `cv.extract`, `cv.extractu`, `cv.insert`, `cv.bclr`, `cv.bset`, `cv.bitrev`
- register-driven ops: `cv.extractr`, `cv.extractur`, `cv.insertr`, `cv.bclrr`, `cv.bsetr`, `cv.ror`
- unary ops: `cv.ff1`, `cv.fl1`, `cv.clb`, `cv.cnt`

Dependencies/integration: standard MC/objdump/FileCheck pipeline for extension-backed custom opcodes.

Risks: no symbolic or alias behavior is covered here; the emphasis is exact byte stability. If the extension gains aliases later, this file will not assert them.

Study notes: the three-register forms visibly share opcode families, while unary forms collapse the third source and change the low opcode bits; this is useful when correlating to backend tablegen encodings.

## `sources/llvm-project/llvm/test/MC/RISCV/corev/XCVelw-invalid.s`
Purpose: negative tests for CORE-V event load word (`cv.elw`) syntax and immediate range handling.

Important symbols/configuration: assembled with `+xcvelw`; checks invalid destination/base registers, out-of-range immediates beyond `[-2048, 2047]`, malformed addressing syntax, and missing operands.

Dependencies/integration: assembler diagnostics only.

Risks: coverage is narrow to one mnemonic because the extension surface shown here is effectively a single instruction/pseudo pair. Parser wording changes around address syntax could make this brittle.

Study notes: this clarifies that the base instruction expects classic load syntax `cv.elw rd, imm(rs1)` and rejects the post-increment forms used by `XCVmem`.

## `sources/llvm-project/llvm/test/MC/RISCV/corev/XCVelw-pseudo.s`
Purpose: tests pseudo-instruction expansion for symbol-addressed `cv.elw`.

Important symbols/configuration: `cv.elw a2, a_symbol` and `cv.elw a3, a_symbol` are expected to expand into local `.Lpcrel_hi*` labels, `auipc`, and `%pcrel_lo(...)` forms.

Dependencies/integration: this is a textual asm-printer expansion test using `llvm-mc` output, not object/disassembly checks. It exercises the pseudo-lowering path for symbol operands.

Risks: depends on exact temporary label numbering and printed expansion format, so even benign pretty-print changes can break it.

Study notes: useful for understanding how non-immediate symbol operands are lowered to PC-relative materialization around a custom load instruction.

## `sources/llvm-project/llvm/test/MC/RISCV/corev/XCVelw-valid.s`
Purpose: positive encoding/disassembly tests for direct `cv.elw` instruction forms.

Important symbols/configuration: uses `+xcvelw`; covers positive, small, and negative immediates (`1024`, `1`, `-1024`) and checks exact encoding bytes plus no-extension rejection.

Dependencies/integration: standard assembler, object, and objdump round-trip.

Risks: only integer-offset addressing is covered here; symbol-based lowering is separated into the pseudo test. Whitespace in one expected disassembly line (`cv.elw  a2`) is slightly inconsistent and may be formatter-sensitive.

Study notes: together with the pseudo file, this gives both raw instruction and convenience syntax coverage for the extension.

## `sources/llvm-project/llvm/test/MC/RISCV/corev/XCVmac-invalid.s`
Purpose: negative coverage for CORE-V multiply-accumulate instructions.

Important symbols/configuration: assembled with `+xcvmac`; checks register placement errors, missing/extra operands, and 5-bit immediate range enforcement `[0, 31]` across many MAC/MUL/MSU families, including signed/unsigned and rounded/non-rounded variants.

Dependencies/integration: diagnostics-only companion to the valid XCVmac encoding test.

Risks: the file is long and repetitive; maintenance risk is omission or copy/paste drift when mnemonics evolve. It also encodes alias expectations indirectly because some base mnemonics in the valid file canonicalize to `...n` forms.

Study notes: visible instruction taxonomy:
- pure 3-register ops: `cv.mac`, `cv.msu`, `cv.mulhhs`, `cv.mulhhu`, `cv.muls`, `cv.mulu`
- 3-register-plus-shift/round-immediate ops: `...n`, `...rn`, `...un`, `...urn`, etc.

## `sources/llvm-project/llvm/test/MC/RISCV/corev/XCVmac-valid.s`
Purpose: positive encoding/disassembly coverage for CORE-V multiply-accumulate instructions and their canonical printed forms.

Important symbols/configuration: uses `+xcvmac`, `-M no-aliases`, object round-trip, and no-extension rejection. Tests plain MAC/MSU, multiply-high/low signed and unsigned families, and immediate-shift variants at `0`, `16`, and `31`.

Dependencies/integration: validates opcode bytes and canonical disassembly spelling for XCVmac.

Risks: alias normalization is significant here. Several user spellings (`cv.mulhhs`, `cv.mulhhu`, `cv.muls`, `cv.mulu`) are expected to disassemble as `cv.*n ..., 0`, so backend mnemonic aliasing is part of the tested contract.

Study notes: this file is a strong reference for how the extension collapses “base” multiply operations into the same encodings as the zero-immediate `...n` forms.

## `sources/llvm-project/llvm/test/MC/RISCV/corev/XCVmem-invalid.s`
Purpose: negative syntax/operand validation for CORE-V post-increment load/store instructions.

Important symbols/configuration: assembled with `+xcvmem`; covers load/store families `cv.lb/lbu/lh/lhu/lw/sb/sh/sw`, checking:
- invalid register operands
- immediate range `[-2048, 2047]`
- malformed parenthesized address syntax
- wrong register class in base position (`f0`, `f1`)
- missing and extra operands

Dependencies/integration: diagnostics test only.

Risks: this file depends on very specific parser error locations (`:[[@LINE-1]]:col:`), making it more fragile than message-only tests. It also exercises two related syntaxes, `(rs1), imm/reg` and `reg(rs1)`, so parser refactors may shift which branch emits the error.

Study notes: the valid companion shows these instructions support both explicit post-increment and indexed-address spellings; this invalid file is the best source for boundary conditions and parse failures.

## `sources/llvm-project/llvm/test/MC/RISCV/corev/XCVmem-valid.s`
Purpose: positive encoding/disassembly coverage for CORE-V post-incrementing memory ops.

Important symbols/configuration: uses `+xcvmem`; for each load/store width, it tests:
- immediate post-increment form `cv.op rd/rs2, (rs1), imm`
- register post-increment form `cv.op ..., (rs1), rsX`
- indexed form `cv.op ..., rsX(rs1)`
with representative immediates `0` and `2047`.

Dependencies/integration: standard encoding + objdump round-trip + extension gating.

Risks: this file asserts exact opcode distinctions among many similar mnemonics, so it is valuable but dense. It does not cover negative immediates in positive paths, even though invalid tests show the signed range.

Study notes: the opcode pattern is systematic across widths and signedness, making this a useful visible map of the extension’s memory sub-encoding scheme.

## `sources/llvm-project/llvm/test/MC/RISCV/corev/XCVsimd-invalid.s`
Purpose: exhaustive negative test coverage for CORE-V SIMD-style instruction parsing and immediate validation.

Important symbols/configuration: assembled with `+xcvsimd`; covers a very large surface including arithmetic, averages, min/max, shifts, logical ops, absolute value, dot products, extraction/insertion/shuffle/pack, comparisons, complex multiply/conjugate/subrotate, and scaled divide variants. Common checks are:
- invalid register operands (`0` in register slots)
- too few/too many operands
- immediate range enforcement, varying by mnemonic family:
  - signed small immediates `[-32, 31]`
  - unsigned lane/control immediates `[0, 63]`
  - shift bounds `[0, 15]` for halfword lanes and `[0, 7]` for byte lanes

Dependencies/integration: assembler diagnostics only; there is no visible valid counterpart in this prompt subset, so this file mainly documents operand contracts and diagnostic expectations.

Risks: extremely high maintenance burden because of repetition and breadth. Any mnemonic rename, operand-shape change, or diagnostic wording update will cause large churn. Since only invalid cases are visible here, positive encoding/disassembly coverage must exist elsewhere to balance confidence.

Study notes: despite its size, this file is useful as a taxonomy of the XCVsimd ISA surface and its immediate classes. The suffixes encode semantics consistently:
- `.h` vs `.b` for halfword/byte lane width
- `.sc` / `.sci` for scalar and scalar-immediate variants
- `.div2/.div4/.div8` for scaled complex/arithmetic forms
