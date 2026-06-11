## `sources/binutils-gdb/gas/testsuite/gas/tic54x/all-opcodes.s`

This chunk is a large operand-matrix test for the TI C54x GAS backend. It enumerates legal spellings of store-family and parallel instructions, with line comments used as case indices and block comments naming the semantic bucket being covered, such as `STLsmem_I`, `STLxmShift`, `STM`, `STM_I`, `STRCD`, `STandADD`, `STandLD`, and `STandLDT`.

Important visible symbols and syntax:
- Registers and operands: accumulators `A`/`B`, `T`, auxiliary registers `AR0`..`AR7`, direct hex addresses like `*(0481Bh)`, and MMR targets like `0Ch`.
- Indirect-addressing forms are heavily exercised: `*ARn`, `*ARn-`, `*ARn+`, `*+ARn`, `*ARn-0B`, `*ARn+0B`, `*ARn-%`, `*ARn+0%`, `*ARn(offset)`.
- Instruction families covered here:
  - `STL` with shift/immediate operands and memory classes, including signed shifts `-16` through positive values and both accumulator sources.
  - `STM #imm, ...` for direct MMR and indirect MMR writes.
  - `STRCD Xmem, cond4` using condition mnemonics like `ALT`, `BLT`, `AEQ`, `BNEQ`.
  - Parallel issue forms like `ST ... || ADD ...`, `ST ... || LD ...`, and `ST ... || LD ..., T`.
- Comments encode configuration constraints visible in-source:
  - “Included Indirect Addressing Mode 3 due to Write Operation.”
  - “Skipped Indirect Addressing Modes 12-15 due to MMR access.”

Dependencies and integration role:
- Depends on the C54x assembler’s parser, operand classifier, addressing-mode validator, condition-code table, and encoder for parallel instructions.
- Serves as regression input for the GAS testsuite rather than executable program logic; its role is to prove the assembler accepts and encodes the full opcode/addressing cross-product for this target.

Risks in this chunk:
- The file is highly repetitive and likely machine-generated or mechanically expanded; accidental omissions/duplicates are hard to spot manually.
- Coverage comments like `: 256`, `: 512`, `: 1024` can drift from the actual enumerated cases if edits are made by hand.
- Special syntactic forms such as `%`, `+0%`, parallel `||`, and signed shift/immediate operands are parser-sensitive; small grammar regressions would likely surface here.
- MMR-specific exclusions are documented in comments only; if backend rules change, the matrix may become stale without obvious structural failure.

Study notes:
- The chunk shows a systematic pattern: vary source register/set, then sweep addressing forms, then sweep shift/immediate or paired opcodes.
- `STLsmem_I` and `STLxmShift` illustrate that write-capable operands permit a different subset of indirect modes than read-only categories.
- The parallel instruction blocks are especially useful for understanding operand-coupling rules on C54x: one store-side `Ymem` operand paired with one `Xmem` arithmetic/load operand, with accumulator destination alternatives (`A`, `B`, or `T`) expanded exhaustively.
- Because this is only a partial view, no test harness directives, expected diagnostics, or comparison files are visible here.
