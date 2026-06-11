## `sources/llvm-project/llvm/test/MC/SystemZ/insn-good-z13.s`

Partial view of an LLVM MC assembler/disassembler regression test for SystemZ z13 vector and vector-floating-point instructions. The visible code is assembly plus `#CHECK:` expectations that pin each accepted instruction spelling to exact 6-byte encodings.

**Purpose:** verifies “good” z13 instruction forms for many `v*` and `w*` mnemonics, especially operand encoding boundaries: vector registers `%v0`, `%v15`, `%v31`; FP register aliases `%f0`, `%f15`; GPR address registers `%r1`, `%r15`; immediates at min/max or representative values; and memory displacements up to `4095`.

**Important symbols/configuration:** there are no functions or data symbols in this chunk. The important test artifacts are the instruction mnemonics and their `#CHECK` encodings. Covered families include vector pack/popcount/replicate, subtract/shift/sum/select/string-range, load/store, unpack, zero, and vector floating-point convert/compare/arithmetic forms such as `wcdgb`, `wfadb`, `wfcdb`, `wfmadb`, `wfsqdb`, and `wftcidb`.

**Dependencies:** visible dependencies are LLVM’s MC test conventions and FileCheck-style comments. The file depends on the SystemZ assembler accepting z13 vector syntax, operand aliases, optional operands, and canonical printed register names. Some `w*` checks deliberately show `%f` output while source lines use both `%v` and `%f`, testing alias normalization.

**Integration role:** this file is part of the `llvm/test/MC/SystemZ` suite and protects the SystemZ backend’s instruction definitions, parser aliases, operand classes, immediate constraints, and encoder bit placement. The repeated boundary cases exercise high vector-register extension bits, element-size selector fields, mask/immediate fields, and D(X,B)-style memory operands.

**Risks:** the chunk starts mid-file, so the `RUN:` lines, target feature flags, and full test scope are not visible. The expected byte arrays are brittle by design: small TableGen or printer changes can cause widespread diffs. Duplicate source/check pairs appear intentional for alias coverage, but they make accidental copy-paste errors harder to spot. Several lines vary whitespace and register aliases, so cleanup tools could accidentally reduce coverage.

**Study notes:** read each block as “one mnemonic family plus edge operands.” The suffixes generally encode element width or mode, for example `b/h/f/g/q` variants, while optional immediates often default to `0` in the checked output. Memory tests validate accepted shorthand forms like bare displacement, base-only, index/base, and vector-indexed forms where applicable.
