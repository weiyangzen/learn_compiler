## `sources/llvm-project/llvm/test/MC/ARM/neon-vld-vst-align.s`

**Purpose:** This is an LLVM MC regression test for ARM/Thumb NEON `vld*` and `vst*` alignment operands. It verifies both successful encodings and assembler diagnostics for invalid explicit alignments such as `[r4:16]`, `[r4:32]`, `[r4:128]`, or `[r4:256]` depending on instruction form.

**Test configuration:** The visible `RUN` lines invoke:

```sh
not llvm-mc -triple=thumbv7-apple-darwin -show-encoding < %s > %t 2> %t.err
FileCheck < %t %s
FileCheck --check-prefix=CHECK-ERRORS < %t.err %s
```

The `not` wrapper is intentional: the file contains invalid assembly cases, so `llvm-mc` is expected to fail while still emitting encodings for valid cases to stdout and diagnostics to stderr.

**Important symbols and patterns:** There are no functions or labels; the important “symbols” are test directives and instruction forms. The chunk covers many NEON load/store variants: `vld1`, `vld2`, `vld3`, `vld4`, and the beginning of `vst1`. It tests element widths `.8`, `.16`, `.32`, `.64`, register-list shapes like `{d0}`, `{d0, d1}`, `{d0, d1, d2}`, `{d0, d1, d2, d3}`, deinterleaved/even register lists like `{d0, d2}`, `{d0, d2, d4}`, `{d0, d2, d4, d6}`, lane forms like `{d0[2]}`, `{d0[1], d1[1]}`, and replicate forms like `{d0[]}`.

**Alignment behavior under test:** The file systematically checks that permitted alignments vary by instruction family, element width, and register grouping. Examples visible in the chunk include “alignment must be 64 or omitted”, “64, 128 or omitted”, “64, 128, 256 or omitted”, “16 or omitted”, “32 or omitted”, and “alignment must be omitted”. Valid encodings are checked with exact byte sequences, so the test covers both parser validation and binary encoding bits.

**Dependencies and integration role:** This test depends on LLVM’s lit test runner conventions, `llvm-mc`, and `FileCheck`. It belongs to the MC ARM test suite and protects the ARM assembler/parser plus encoder behavior for Thumbv7 NEON memory alignment syntax. The `CHECK-ERRORS` stream validates diagnostic text and caret positions, tying the test to user-facing error reporting as well as ABI/binary-tooling behavior.

**Risks:** The test is large and repetitive, so copy/paste drift is a real maintenance risk. Some visible `CHECK` lines intentionally or accidentally canonicalize register lists differently from input, such as checks for `{d0[2], d1[2]}` after input using `{d0[2], d2[2]}` in a writeback case, and similar `vld3`/`vld4` replicated-list checks. Those may reflect assembler canonicalization, but they are worth treating carefully when editing. Diagnostic wording and caret spacing are brittle: parser changes can fail the test even if semantic validation remains correct.

**Study notes:** Read this as a matrix test. The key dimensions are load/store count (`1`-`4`), element size, register list shape, addressing mode (`[r4]`, `[r4]!`, `[r4], r6`), and explicit alignment. Valid alignments are encoded in the third byte nibble patterns, while invalid alignments are expected to produce precise diagnostics. The provided chunk is partial and ends mid-`vst1.16` diagnostics, so no conclusions should be drawn about later store variants beyond the visible portion.
