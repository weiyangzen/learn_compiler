## `sources/binutils-gdb/gas/testsuite/gas/tic54x/all-opcodes.s` (partial chunk)

Purpose: this chunk is an exhaustive assembler input matrix for the TI C54x GAS testsuite. It enumerates legal spellings of many instruction families, mainly `LD`, `LMS`, `LTD`, `MAC`, `MACA`, `MACAR`, `MACD`, `MACP`, `MACR`, and `MACSU`, across large combinations of addressing modes, destination registers, shift/immediate fields, and accumulator selections.

Important symbols/configuration:
- Address registers: `AR0` through `AR7`.
- Accumulators/registers: `A`, `B`, `T`, `TS`.
- Addressing forms repeatedly exercised: `*ARn`, `*ARn-`, `*ARn+`, `*ARn-0B`, `*ARn-0`, `*ARn+0`, `*ARn+0B`, `*ARn-%`, `*ARn-0%`, `*ARn+%`, `*ARn+0%`, `*ARn(offset)`, `*+ARn(offset)`, `*+ARn(offset)%`, and absolute `*(addr)`.
- Immediate/shift domains visible here:
  - signed shift/immediate ranges like `-16..15` for many `LD` forms,
  - shift counts `0..15` for `LD Xmem, SHFT, AB`,
  - program-memory addresses like `004D0h`,
  - sequential synthetic data addresses like `02AA0h`, `02B40h`, `02C60h`.
- Comment banners such as `; LDsmem_I : LD Smem_I, AB : 240` and `; MACRxmym : MACR Xmem, Ymem, AB, AB2 : 1536` document the intended opcode family and the number of enumerated cases.

Dependencies:
- Depends on the TIC54X GAS parser and opcode encoder accepting all of these operand forms and aliases.
- Depends on testsuite machinery treating this assembly file as a golden input corpus, though that harness is not shown in the chunk.
- Uses no macros or symbols in the visible region; all coverage is spelled out literally.

Integration role:
- This file acts as a backend coverage vector, not application logic.
- The chunk stresses operand decoding more than control flow: it validates that the assembler can parse and encode the full cross-product of memory modes, auxiliary register updates, signed small immediates, and accumulator-routing variants.
- The repeated family/count structure suggests the file is organized as a conformance catalog for opcode/addressing-mode coverage.

Risks:
- The file is highly repetitive and likely difficult to audit manually; omissions or duplicates are easy to miss.
- Because failures would appear as one bad line among thousands, debugging regressions from this file alone can be slow.
- Sequential hard-coded addresses may unintentionally encode assumptions about operand width/boundaries; changes in parser rules could create broad, noisy breakage.
- Since this is a partial chunk, local completeness of a family cannot be assumed even when the visible section looks exhaustive.

Study notes:
- The chunk starts midstream inside a dense `LD` matrix, then resets into named subfamilies with explicit case counts.
- `LD` coverage is especially broad: memory-to-accumulator, memory-to-`T`, memory-to-`TS` plus accumulator, and shifted `Xmem` loads.
- `LMS` and later `MACR`/`MACSU` sections test two-memory-operand forms and accumulator-routing variants, which are usually where backend operand-class bugs show up.
- The comments are valuable: they reveal the author’s intended combinatorial size, useful for spotting missing rows if the file is regenerated or edited.
