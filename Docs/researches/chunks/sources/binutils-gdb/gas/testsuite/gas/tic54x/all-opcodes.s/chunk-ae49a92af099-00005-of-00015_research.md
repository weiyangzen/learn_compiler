## `sources/binutils-gdb/gas/testsuite/gas/tic54x/all-opcodes.s`

This chunk is an exhaustive assembler test matrix for TI C54x `LD`-family encodings and parallel forms. It is not algorithmic code; it is a data-like conformance corpus whose purpose is to force `gas` to accept and encode many operand/register/addressing combinations, especially for parallel execution syntax like `LD ... || MAC/MACR/MAS/MASR ...`.

Important visible structure and symbols:
- Section labels are comment-only descriptors with expected cardinalities, e.g. `LDandMACR`, `LDandMAS`, `LDandMASR`, `LDarp`, `LDasm`, `LDdp`, `LDdpk9`, `LDk8`, `LDlkShift`, `LDsdShift`, `LDsmemShift_I`.
- The numbered trailing comments (`; 1`, `; 1024`, etc.) act as a human audit trail to confirm full coverage of each operand Cartesian product.
- Registers and operands under test include accumulators `A`/`B`, auxiliary registers `AR0`..`AR7`, special registers `ARP`, `ASM`, `DP`, and addressing forms such as `*ARn`, post/pre increment-decrement variants, circular/banked `%` modes, indexed forms like `*AR0(02260h)`, `*+AR0(...)`, and absolute indirect `*(...)`.
- Immediate-width/range coverage is explicit: `K3` for `ARP`, `K5` for `ASM`, `K8` for `A/B`, `K9` for `DP`, and shift operands from `-16` to `15`.

Dependencies and integration role:
- This file depends on the TIC54x GAS parser/opcode table understanding the exact assembler syntax and operand legality for these mnemonics.
- In the testsuite, it likely pairs with expected assembly/disassembly or pass/fail harness files elsewhere, but those are not visible in this chunk.
- The chunk specifically stresses binary-tooling-relevant behavior: operand decoding, addressing-mode parsing, parallel-instruction formatting, and immediate-field width handling.

Risks and maintenance concerns:
- Coverage is intentionally huge and repetitive, which is good for backend validation but hard to review or edit safely by hand.
- A single typo in an operand form, count comment, or register permutation can silently reduce coverage unless another harness file checks emitted encodings.
- Because this is a partial view, some sections begin or end mid-matrix, so local numbering alone cannot prove whole-file completeness.
- The test is syntax-heavy rather than semantic; it verifies acceptance/encoding breadth more than runtime correctness.

Study notes:
- Treat this as a generated or generation-style matrix, even if stored as plain assembly.
- The most important concepts to extract are C54x parallel issue syntax `||`, the dense indirect addressing vocabulary, and how `LD` combines with MAC-family operations and shift/immediate variants.
- The comment headers give the intended operand model; reading one header plus a few dozen examples is more useful than line-by-line reading of the full matrix.

