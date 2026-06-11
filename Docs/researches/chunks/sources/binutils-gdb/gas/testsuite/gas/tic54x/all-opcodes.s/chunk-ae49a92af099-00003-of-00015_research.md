## `sources/binutils-gdb/gas/testsuite/gas/tic54x/all-opcodes.s` (chunk)

This chunk is an exhaustive opcode-enumeration slice for the TIC54X GAS testsuite. It systematically emits `ADD` instruction forms over many operand/addressing combinations, indicating the file’s purpose is coverage of assembler parsing and encoding acceptance rather than algorithmic behavior.

Important visible symbols and operand families:
- Registers/accumulators: `AR5`, `AR6`, `AR7`, `A`, `B`.
- Addressing forms exercised here:
  - Absolute/direct memory: `*(0117Ch)`, `*(0140Fh)`, etc.
  - Register indirect: `*ARn`
  - Auto update: `*ARn-`, `*ARn+`
  - Short indexed variants: `*ARn-0B`, `*ARn-0`, `*ARn+0`, `*ARn+0B`
  - Modulo/circular variants: `*ARn-%`, `*ARn-0%`, `*ARn+%`, `*ARn+0%`
  - Displacement forms: `*ARn(imm16)`, `*+ARn(imm16)`, `*+ARn(imm16)%`
- Immediate range coverage: every signed literal from `-16` through `15`.
- Destination/source accumulator permutations: forms like `ADD ..., A, A`, `ADD ..., A, B`, `ADD ..., B, A`, `ADD ..., B, B`, plus shorter forms omitting the final accumulator.

Dependencies and integration role:
- The file depends on the TIC54X-specific GAS parser and encoder understanding this assembly syntax.
- By location under `gas/testsuite/gas/tic54x/`, this source is test input for the assembler testsuite, likely intended to detect missing opcode table entries, operand-class mismatches, or encoding regressions across addressing modes.

Risks and maintenance concerns:
- The file is intentionally repetitive and hand-expanded; that is good for coverage but makes review and manual edits error-prone.
- A silent typo in one operand form or address literal could create false negatives/positives in tests while being hard to spot.
- Because the chunk is dense and pattern-driven, any backend syntax change for one addressing family may require synchronized updates across many lines.

Study notes:
- Read this as a coverage matrix, not executable logic.
- The main thing to track is which operand dimensions are being crossed: addressing mode × immediate range × accumulator combination.
- This chunk especially stresses `ADD` acceptance for `AR5`-`AR7` indirect forms and modulo/indexed addressing, which are likely areas where assembler operand decoding is easy to regress.
