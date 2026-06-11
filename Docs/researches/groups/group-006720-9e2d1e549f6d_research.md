## `sources/llvm-project/llvm/test/MC/AArch64/SME2/sdot.s`
- Purpose: exhaustive MC regression for SME2 `sdot` encodings/pretty-printing on AArch64, covering matrix destinations `za.s` and `za.d`.
- Important symbols/config: `RUN:` lines exercise `llvm-mc`, `llvm-objdump`, round-trip disassembly, feature rejection, and unknown decode; main check prefixes are `CHECK-INST`, `CHECK-ENCODING`, `CHECK-ERROR`, `CHECK-UNKNOWN`.
- Dependencies/coverage: requires `-mattr=+sme2,+sme-i16i64`; visible forms span `.h` and `.b` sources, scalar/vector-pair/vector-quad operands, indexed lane forms, `vgx2` and `vgx4`, shorthand forms without explicit `vgx*`, and wraparound register groups like `{z31, z0}` / `{z31 - z2}`.
- Integration role, risks, study notes: this is a broad encoder/decoder contract for assembler aliases and canonical printing; biggest risk is brittleness from huge duplicated matrices and exact formatting expectations, but it is useful as a map of accepted SME2 `sdot` spellings and which ones canonicalize to explicit `vgx2`/`vgx4`.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/sel-diagnostics.s`
- Purpose: negative parser diagnostics for SME2 `sel`.
- Important symbols/config: single `RUN:` uses `not llvm-mc ... -mattr=+sme2` and checks exact error text with `FileCheck`.
- Dependencies/coverage: validates malformed vector lists, wrong vector counts, alignment rules on starting register for 2- and 4-vector lists, and suffix mismatches between operand lists.
- Integration role, risks, study notes: this locks down user-facing diagnostics such as “invalid number of vectors” and the stricter “expected list with 4/2 consecutive SVE vectors...”; risk is high message-string brittleness, but it documents parser constraints clearly.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/sel.s`
- Purpose: positive encoding/disassembly coverage for SME2 `sel`.
- Important symbols/config: standard MC test pipeline with encoding checks, feature-missing rejection, objdump round-trip, and unknown decoding when SME2 is disabled.
- Dependencies/coverage: requires `+sme2`; covers 2-vector and 4-vector list forms across `.h`, `.s`, `.d`, and `.b`, with predicate operands `pn8`, `pn11`, `pn13`, `pn15`.
- Integration role, risks, study notes: this is the acceptance surface for `sel` syntax and canonical pretty-printing; study it to see the operand shape `dest-list, pn, src-list, src-list` and the distinction between pair lists `{z0, z1}` and ranged quad lists `{z0 - z3}`.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/smax-diagnostics.s`
- Purpose: negative diagnostics for SME2 `smax`.
- Important symbols/config: exact `FileCheck` matching of assembler error text under `+sme2`.
- Dependencies/coverage: visible failures cover malformed vector lists, pair-list alignment for `.d`, restricted scalar source register range (`z0..z15` for `.b` case), and suffix mismatch on the scalar operand.
- Integration role, risks, study notes: this file documents operand restrictions more than opcode behavior; note that the suffix-mismatch case currently trips the same restricted-register diagnostic, which is useful when tracing parser precedence.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/smax.s`
- Purpose: positive MC coverage for SME2 `smax`.
- Important symbols/config: same four-way test structure as other MC tests; `CHECK-UNKNOWN` confirms bytes decode as `<unknown>` without SME2 support.
- Dependencies/coverage: requires `+sme2`; covers pair and quad vector lists over `.h/.s/.d/.b`, with both scalar third operands and vector-list third operands.
- Integration role, risks, study notes: this is effectively the opcode matrix for `smax`; use it to compare how the same logical form is encoded across element sizes and across scalar-vs-vector source variants.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/smin-diagnostics.s`
- Purpose: negative diagnostics for SME2 `smin`, mirroring `smax`.
- Important symbols/config: exact-error test under `+sme2`.
- Dependencies/coverage: malformed vector lists, pair alignment for `.d`, restricted scalar source register range, and suffix mismatch are all exercised.
- Integration role, risks, study notes: this verifies that `smin` shares the same operand-validation rules as `smax`; its value is mostly in preventing parser regressions and accidental diagnostic drift.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/smin.s`
- Purpose: positive MC coverage for SME2 `smin`.
- Important symbols/config: same encode/disassemble/feature-gate/unknown-decode pattern as sibling opcode tests.
- Dependencies/coverage: requires `+sme2`; spans pair and quad list forms for `.h/.s/.d/.b`, with scalar and vector-list third operands, matching the structural coverage of `smax.s`.
- Integration role, risks, study notes: this is the signed-min counterpart to `smax.s`; study it together with `smax.s` to isolate opcode-bit differences while keeping operand grammar constant.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/smlal-diagnostics.s`
- Purpose: negative diagnostics for SME2 `smlal` into `za.s`.
- Important symbols/config: assembler errors are checked exactly under `+sme2`; notable diagnostics mention matrix suffix expectations, `w8..w11` selector register range, and lane bounds.
- Dependencies/coverage: invalid vector-list sizes/shapes, invalid restricted indexed-vector registers (`z0..z15`), invalid `w` selector register, malformed `immf:imml` vector-select offsets, wrong matrix suffix (`za.b` vs expected `.s`), and lane range `[0, 7]`.
- Integration role, risks, study notes: this file is valuable for understanding the nontrivial operand grammar of ZA slice selection like `za.s[w11, 6:7, vgx4]`; risk is mostly exact diagnostic-string coupling.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/smlal.s`
- Purpose: broad positive coverage for SME2 `smlal` encodings and canonical disassembly.
- Important symbols/config: standard MC test flow, but objdump uses `--no-print-imm-hex`; checks include scalar-register forms, indexed lane forms, `vgx2`/`vgx4`, and list-vs-list multiply-accumulate forms.
- Dependencies/coverage: requires `+sme2`; visible syntax spans `za.s[wX, a:b]` selectors, explicit and implicit `vgx2/vgx4`, scalar `zN.h`, indexed `zN.h[idx]`, pair/quad lists, wraparound groups, and canonicalization from shorthand range spellings to normalized output.
- Integration role, risks, study notes: this is the main behavioral map for `smlal`; the repetition is intentional to pin down alias handling and every operand family, but it also makes the file expensive to maintain if formatting or parser rules change.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/smlall-diagnostics.s`
- Purpose: negative diagnostics for SME2 `smlall`.
- Important symbols/config: requires `-mattr=+sme2,+sme-i16i64`, so it also tests gating of the extra `sme-i16i64` feature on top of SME2.
- Dependencies/coverage: invalid list sizes for `vgx2`/`vgx4`, invalid restricted indexed-vector registers (`z0..z15` for `.b`/`.h` forms), `w8..w11` selector register enforcement, malformed vector-select offset ranges, wrong matrix suffix (`za.h` vs expected `.d`), and `.b` lane bounds `[0, 15]`.
- Integration role, risks, study notes: this is the negative-spec counterpart to widening long multiply-accumulate forms; the long offset diagnostic is especially informative because it spells out the `immf:imml` contract directly.
