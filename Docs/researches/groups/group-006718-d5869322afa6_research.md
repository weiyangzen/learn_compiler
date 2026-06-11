## `sources/llvm-project/llvm/test/MC/AArch64/SME2/fmls.s`
This is the main positive MC test matrix for SME2 `fmls`, verifying assembly, disassembly, object round-trip, and unknown-instruction fallback under `-mattr=+sme2,+sme-f64f64`. It covers `za.d` and `za.s` forms across scalar/vector operands, indexed lanes, source vector lists, and `vgx2`/`vgx4` groupings, while also checking canonicalization from shorthand list syntax like `{z0.d-z1.d}` to normalized printed forms. The file integrates directly with AArch64 SME2 encoder/parser tables and is high-risk for drift because the encodings and expected pretty-print strings are manually enumerated at very large scale.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/fmlsl-diagnostics.s`
This file is negative coverage for `fmlsl`, focused on parser and semantic validation rather than encoding. It locks down exact diagnostics for malformed vector lists, bad restricted source registers (`z0.h..z15.h`), invalid `w8..w11` tile selectors, malformed `immf:imml` slice ranges, wrong matrix suffixes, and lane bounds. Its integration role is to prevent silent relaxation in the assembler grammar; the main brittleness is that even wording changes in diagnostics will fail the test.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/fmlsl.s`
This is the positive encoding suite for widening `fmlsl` into `za.s`, gated only by `+sme2`. It exercises plain register forms, indexed halfword lanes, `vgx2` and `vgx4` list operands, vector-vs-vector-list variants, and shorthand/canonical spellings like `za.s[w8,0:1]` and `{z0.h-z1.h}`. It is the functional companion to the diagnostics file, and its main study value is showing how slice notation (`0:1`, `2:3`, etc.) maps onto encodings and normalized disassembly.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/frinta-diagnostics.s`
This negative test constrains `frinta` vector-list syntax. It asserts that both operand lists must be consecutive, aligned SVE `.s` lists of the expected size, and that mixed element suffixes like destination `.s` with source `.d` are rejected. The file is small but important because these exact list-shape diagnostics are shared parser behavior for the SME2 pair/quad vector rounding family.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/frinta.s`
This positive test covers SME2 `frinta` over two-list vector operands, checking both 2-register and 4-register group forms. The RUN lines validate encode/decode, missing-feature rejection, and disassembly canonicalization for `.s` lists only. The file’s integration role is narrow but useful: it isolates the opcode identity for `frinta` from the otherwise shared vector-list machinery used by the neighboring `frint*` instructions.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/frintm-diagnostics.s`
This is the negative parser suite for `frintm`, structurally matching `frinta-diagnostics.s`. It verifies rejection of malformed list lengths, misaligned starting registers, and suffix mismatches between source and destination list operands. The risk is mostly duplication drift: these files intentionally pin identical parser rules across separate opcodes.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/frintm.s`
This file positively tests the SME2 `frintm` opcode over 2-lane and 4-lane `.s` vector lists. It uses the standard MC/objdump/FileCheck pipeline to prove encoding bytes, feature gating, and stable disassembly spelling. Study-wise, it is best read as “same operand grammar as `frinta`, different opcode field.”

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/frintn-diagnostics.s`
This diagnostics file does for `frintn` what the previous diagnostics files do for `frinta` and `frintm`: it fixes the invalid-list and invalid-suffix behavior. The useful detail is that the expected error text explicitly requires the first register to be a multiple-of-2 for 2-register lists. Integration risk is again string brittleness rather than semantic complexity.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/frintn.s`
This positive suite verifies SME2 `frintn` encodings and disassembly for 2-register and 4-register `.s` vector lists. The dependency surface is minimal: `llvm-mc`, `llvm-objdump`, `FileCheck`, and `+sme2`. It complements the other `frint*` files by proving that opcode selection, not operand parsing, is what differs.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/frintp-diagnostics.s`
This is the `frintp` negative counterpart, again constraining vector-list shape and suffix matching. It is intentionally repetitive because LLVM’s MC tests prefer one mnemonic per file when locking opcode-specific diagnostics. The main maintenance risk is keeping identical parser expectations synchronized across the `frint*` family.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/frintp.s`
This file positively covers `frintp` encodings for pair and quad `.s` vector lists. The test matrix is small but complete enough to validate canonical list printing, missing-feature rejection, and the opcode bytes themselves. It fits into the SME2 rounding-instruction family as another opcode-isolation test sharing common operand grammar.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/fsub-diagnostics.s`
This diagnostics file targets `fsub` tile-vector forms and checks immediate range `[0,7]`, valid selector register range `[w8,w11]`, and vector-list size/alignment rules for `vgx2`/`vgx4`. It explicitly distinguishes “invalid number of vectors” from the more descriptive alignment/type errors. Its integration role is to protect the operand decoder for floating subtract tile operations, including `.d` forms that depend on `sme-f64f64`.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/fsub.s`
This positive suite covers SME2 `fsub` for both `za.d` and `za.s`, with `vgx2` and `vgx4` lists, shorthand syntax without explicit grouping, and the full encode/disassemble round-trip. `.d` cases require `+sme-f64f64` while `.s` cases require only `+sme2`, so the file doubles as feature-gating coverage. One visible risk is expectation drift in duplicated `CHECK-ERROR` lines; the file is otherwise a straightforward tile-list opcode matrix.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/fvdot-diagnostics.s`
This is negative coverage for `fvdot`, checking selector register bounds, selector offset bounds, strict `vgx2` grouping, vector-list validity, mandatory `za.s` matrix suffix, and lane bounds `[0,3]` for halfword indexed sources. The file shows that `fvdot` accepts fewer group shapes than many other SME2 instructions. It is important for preventing the parser from accidentally reusing more permissive list rules from nearby tile-vector instructions.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/fvdot.s`
This positive file tests `fvdot` into `za.s` with `vgx2` source lists and indexed halfword lanes. It validates the normalized print form, explicit versus omitted `vgx2`, lane encodings, and selector offsets. Study-wise, this is a compact example of an SME2 instruction whose legal operand space is intentionally narrower than the broader `fmls`/`fmlsl` families.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/ld1b.s`
This is a positive encoding matrix for SME2 `ld1b` multi-vector loads, covering 2-register and 4-register destinations, predicate operands `pn8..pn15`, register-offset addressing, and base-plus-`mul vl` immediates. Important visible details are the destination register spacing patterns (`z0,z8` and `z0,z4,z8,z12`) and the absence of explicit negative tests in this file. Integration-wise it exercises the specialized SME2 gather-style load syntax and is brittle because addressing and register-group encodings are hand-expanded.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/ld1d.s`
This is the `ld1d` analogue of `ld1b.s`, with register offsets scaled by `lsl #3` and the same pair/quad destination grouping patterns. It proves both register-offset and `mul vl` immediate forms, plus canonical disassembly and unknown decoding. The study note here is that element width affects only the addressing scale and opcode fields, while the SME2 multi-vector grouping grammar stays the same.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/ld1h.s`
This file positively tests `ld1h` with the same shape as the other `ld1*` files, using `lsl #1` for register-offset addressing and `mul vl` for scaled immediate addressing. It covers two- and four-register grouped loads predicated by `pnN/z`. The risk is mostly copy-heavy maintenance across element sizes, but that duplication is intentional to catch size-specific encoder regressions.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/ld1w.s`
This is the `ld1w` positive suite, identical in structure to the other load files but using `lsl #2` addressing scale for `.s` elements. It validates grouped destination syntax, predication, base/index registers, and base-plus-VL immediates. In the larger test set it acts as the 32-bit midpoint between `ld1h` and `ld1d`, so it is useful for spotting scale-field patterns.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/ldnt1b.s`
This file tests non-temporal byte loads `ldnt1b` with the same destination grouping and addressing modes as `ld1b`. The visible difference is the opcode family, not the operand grammar, so it serves as an opcode-isolation companion to `ld1b.s`. Because there is no diagnostics companion here, the file’s value is almost entirely in encoder/disassembler regression coverage.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/ldnt1d.s`
This is the non-temporal `.d` grouped-load test, using `lsl #3` register offsets and `mul vl` immediates. It mirrors `ld1d.s` closely, so the main symbols worth noting are the non-temporal mnemonic and the preserved 2-register/4-register destination grouping rules. The duplication is deliberate and helps keep opcode selection separate from generic load parsing.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/ldnt1h.s`
This positive suite covers `ldnt1h`, again mirroring the temporal load tests but with the non-temporal opcode. It proves `pnN/z` predication, grouped destinations, `lsl #1` register offsets, and `mul vl` immediates. Study-wise, it confirms that the SME2 assembler treats temporal versus non-temporal grouped loads as mostly identical except for opcode bits.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/ldnt1w.s`
This file does the same for `ldnt1w`, with 32-bit element scaling (`lsl #2`) and both pair/quad grouped destinations. It is a pure positive MC test with the standard encode/disassemble/unknown-feature pipeline. The main risk is repetitive expectations that are easy to desynchronize when opcode tables change.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/ldr-diagnostics.s`
This tiny diagnostics file enforces that the SME2 lookup-table load mnemonic only accepts `zt0`, not arbitrary `ztN`. It is narrowly scoped but important because it pins a semantic restriction that cannot be inferred from generic register-class parsing alone. The exact diagnostic text is part of the contract here.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/ldr.s`
This positive file verifies `ldr zt0, [base]` for several bases, including `sp`, under `+sme2`. It checks encoding bytes, feature rejection, and disassembly stability for the special lookup-table register `zt0`. Integration-wise, it is the positive companion to `ldr-diagnostics.s` and documents that the instruction surface is intentionally minimal.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/luti2-diagnostics.s`
This diagnostics suite locks down `luti2` lane bounds, vector-list size/alignment, and valid element suffixes for both scalar destinations (`zN.{b,h,s}`) and grouped destinations (`{z..}` of size 2 or 4). The lane range changes with operand shape, which is the key semantic constraint this file preserves. It integrates with the special `zt0` lookup-table operand class and is sensitive to both parser wording and operand-class factoring.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/luti2.s`
This positive matrix covers `luti2` for scalar and grouped destinations across `.b`, `.h`, and `.s`, using `zt0` plus indexed source lanes. It explicitly demonstrates the legal 1-register, 2-register, and 4-register destination forms and the canonical list printing used by disassembly. The file is valuable as a compact map of how lane width and destination grouping influence encoding fields in the lookup-table instruction family.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/luti4-diagnostics.s`
This file is the `luti4` negative counterpart, mirroring `luti2-diagnostics.s` but with narrower lane ranges because each lookup consumes more source data per step. It verifies malformed list sizes, misaligned list starts, and invalid `.d` suffixes in addition to lane bounds. The important study point is that `luti2` and `luti4` share most grammar but differ materially in allowed lane ranges.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/luti4.s`
This positive suite verifies `luti4` encodings over scalar and grouped destinations with `.b/.h/.s` outputs and `zt0` lookup-table input. Like `luti2.s`, it uses the standard MC round-trip harness and normalized printing, but the lane-space and opcode fields differ. Its integration role is to pin the second lookup-table instruction family separately so parser reuse does not mask encoder or constraint regressions.
