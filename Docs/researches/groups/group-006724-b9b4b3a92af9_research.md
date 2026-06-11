## `sources/llvm-project/llvm/test/MC/AArch64/SME2/umlal.s`
- Purpose: exhaustive MC-layer encoding and disassembly test for SME2 `umlal`, covering unsigned multiply-accumulate long into `za.s`.
- Configuration: `RUN:` lines exercise assembly, object emission, disassembly, feature-gating failure, unknown-instruction fallback, and encode→disassemble round-trip. All positive paths require `-mattr=+sme2`.
- Important checks: `CHECK-INST` validates canonical printed syntax, `CHECK-ENCODING` validates exact bytes, `CHECK-ERROR` ensures the instruction is rejected without SME2, and `CHECK-UNKNOWN` ensures objdump prints `<unknown>` when SME2 decoding is disabled.
- Coverage shape: the file spans plain vector-vector forms, indexed-lane forms, `vgx2` and `vgx4` grouped operands, grouped source pairs on either side, and alias spellings such as `{z0.h - z1.h}` being canonicalized to `{ z0.h, z1.h }`.
- Dependencies/integration: depends on `llvm-mc`, `llvm-objdump`, `FileCheck`, and shell `sed`; it is an assembler/disassembler regression suite rather than semantic execution coverage.
- Risks: very table-driven and repetitive, so it is easy for future encoding changes or canonical-print tweaks to require many synchronized edits; it also validates only accepted encodings, not malformed operands.
- Study notes: the printed form normalizes list syntax and explicitly prints `vgx2`/`vgx4`; the test also documents that SME2-disabled disassembly intentionally loses mnemonic knowledge even for valid encodings.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/umlall-diagnostics.s`
- Purpose: negative assembler test for SME2 `umlall`, focused on operand validation and exact diagnostic text.
- Configuration: single `RUN:` uses `not llvm-mc ... -mattr=+sme2,+sme-i16i64` and checks stderr with `FileCheck`; `+sme-i16i64` is required because `umlall` reaches `.d` destinations here.
- Important checks: covers invalid vector-list widths, non-consecutive or wrongly typed list members, restricted indexed registers (`z0..z15` only in indexed forms), invalid `w` select register range (`w8..w11`), bad slice offsets, wrong matrix suffix, and lane index overflow.
- Dependencies/integration: exercises parser/operand matcher diagnostics in the AArch64 SME2 assembler, complementing the positive encoding suite.
- Risks: exact-message tests are intentionally brittle; wording changes in diagnostics can fail the test even if validation logic is still correct.
- Study notes: the file makes operand rules explicit, especially the slice syntax contract (`<immf>:<imml>` with fixed width), grouped-vector cardinality rules, and destination suffix expectations (`za.s` vs `za.d`).

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/umlall.s`
- Purpose: positive encoding/disassembly coverage for `umlall`, the wider unsigned multiply-accumulate-long family producing `za.s` from byte inputs and `za.d` from halfword inputs.
- Configuration: same multi-stage harness as `umlal.s`, but all positive paths require both `+sme2` and `+sme-i16i64`.
- Important symbols/checks: `CHECK-INST`, `CHECK-ENCODING`, `CHECK-ERROR`, `CHECK-UNKNOWN`; the file validates exact encodings for scalar vector operands, indexed-lane operands, `vgx2`/`vgx4` grouped lists, and grouped-list-on-both-sides forms.
- Coverage shape: split naturally into `.s` destination tests using `.b` sources and `.d` destination tests using `.h` sources, with alias spellings like `{z0.b-z1.b}` canonicalized in output.
- Dependencies/integration: this is assembler/disassembler ABI-facing coverage for emitted instruction bytes and canonical pretty-printing, not runtime SME behavior.
- Risks: large enumerations can hide missing edge cases because the structure favors representative combinations over rule-oriented minimal cases; maintenance cost is high when syntax normalization changes.
- Study notes: the file is useful as a compact map of accepted operand classes for `umlall`, especially the distinction between plain, indexed, grouped, and dual-grouped forms under SME2 plus `sme-i16i64`.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/umlsl-diagnostics.s`
- Purpose: negative operand-validation test for SME2 `umlsl`.
- Configuration: `RUN:` invokes `not llvm-mc ... -mattr=+sme2`; no `sme-i16i64` is needed because visible forms target `za.s`.
- Important checks: invalid vector-list lengths, wrong grouped forms, restricted indexed source register failures, invalid `w8..w11` selector enforcement, bad tile-slice ranges, wrong destination suffix, and out-of-range halfword lane indices.
- Dependencies/integration: guards the assembler matcher and diagnostic layer for `umlsl`, complementing the acceptance tests in `umlsl.s`.
- Risks: diagnostic-text coupling is strong; parser refactors that preserve behavior can still require test updates.
- Study notes: compared with `umlall-diagnostics.s`, this file exposes the narrower halfword-based operand rules for `umlsl`, including the `[0,7]` lane bound for `.h` indexed sources.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/umlsl.s`
- Purpose: exhaustive positive MC test for SME2 `umlsl`, the unsigned multiply-subtract long forms accumulating into `za.s`.
- Configuration: same harness pattern as `umlal.s`: assembly, feature-gating failure, objdump round-trip, unknown decoding without SME2, and encode→disassemble verification.
- Important checks: exact bytes plus canonical mnemonics for plain vector-vector, indexed-lane, `vgx2`, `vgx4`, grouped-list, and dual-grouped-list forms; aliases using range syntax are normalized in output.
- Dependencies/integration: depends on `llvm-mc`, `llvm-objdump`, `FileCheck`, and `sed`; it validates encoding tables and printer/parser agreement for the subtract variant.
- Integration role: mirrors `umlal.s` closely, so together they assert that add/subtract opcode differences survive assembly and disassembly while sharing operand-shape coverage.
- Risks: because the file is mostly a mnemonic/opcode variant of `umlal.s`, copy/paste drift is a real maintenance hazard; failures may be noisy because many cases exercise the same matcher path.
- Study notes: the key value is differential coverage versus `umlal`: same operand families, different opcode bits and printed mnemonic, making it useful for spotting accidental aliasing between accumulate and subtract encodings.

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/umlsll-diagnostics.s`
- Purpose: negative assembler test for `umlsll`, the wider subtract-long family that requires both SME2 and `sme-i16i64`.
- Configuration: single `RUN:` with `not llvm-mc ... -mattr=+sme2,+sme-i16i64`; diagnostics are matched exactly.
- Important checks: rejects malformed vector lists, wrong grouped-vector counts, restricted indexed register violations, invalid selector register range, invalid slice offsets, wrong matrix suffix, and oversized lane indices.
- Dependencies/integration: covers operand matcher and diagnostic paths for the `.s`/`.d` widening subtract-long family, analogous to `umlall-diagnostics.s`.
- Risks: as with the other diagnostics files, exact wording checks are fragile; additionally, overlap with `umlall` rules means future matcher-sharing changes can break multiple files at once.
- Study notes: this file is a concise specification of operand constraints shared by widening SME2 instructions, especially the requirement that `.d` forms and certain grouped encodings live behind `+sme-i16i64` as well as `+sme2`.
