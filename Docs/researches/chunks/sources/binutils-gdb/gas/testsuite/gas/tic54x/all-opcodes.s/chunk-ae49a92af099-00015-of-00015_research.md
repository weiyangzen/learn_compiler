## `sources/binutils-gdb/gas/testsuite/gas/tic54x/all-opcodes.s` (chunk)

This chunk is the tail of an exhaustive TIC54x assembler test source. Its purpose is coverage, not algorithmic behavior: it enumerates legal operand forms for several instruction families so the assembler can accept, encode, and distinguish many syntax variants.

Important visible symbols and syntax:
- `testend:` is the terminal label; `B testend` creates a self-loop so the assembled program has a stable end point.
- `.end` terminates the assembly source.
- Comment banners such as `; SUBsmem_I : SUB Smem_I, AB : 240` act like in-file coverage metadata: they name a form and state the expected variant count.
- Operand vocabulary is broad and systematic:
  - accumulators `A`, `B`
  - auxiliary registers `AR0`..`AR7`
  - indirect modes like `*ARn`, `*ARn-`, `*ARn+`, `*ARn-0B`, `*ARn+0%`, `*+ARn(offset)%`, `*(addr)`
  - immediates `#...h`
  - shifts ranging from negative values through `15`
  - condition tokens for `XC`, including `UNC`, `ALT`, `BLT`, `ANOV`, `BIO`, `NBIO`, and multi-condition permutations

Instruction families covered here:
- `SUB` variants over shifted immediates, indirect source memory, `TS`, X-memory shift forms, and X/Y dual-memory forms.
- `TRAP 0..31`, showing full interrupt-vector/immediate range coverage.
- `WRITA` over direct and indirect memory forms.
- `XC` with `N1` values `1` and `2`, plus many condition orderings; this suggests the parser must accept equivalent multi-condition spellings, not just one canonical order.
- `XOR` and `XORM` families across immediate, shifted, accumulator, direct-memory, and indirect-memory forms.

Dependencies and integration role:
- The chunk depends on TIC54x GAS syntax and instruction semantics being implemented in the assembler backend.
- Numeric comments (`; 1`, `; 2`, etc.) and monotonically changing placeholder addresses/immediates look designed for deterministic coverage accounting and easier diffing of generated expected outputs.
- As part of a testsuite source, this file likely integrates with assembler-based regression checks rather than runtime validation; the visible code itself does not assert results, it asserts encodability and syntax acceptance.

Risks:
- The file is highly repetitive, so manual maintenance is error-prone: easy to skip a case, duplicate one, or break count comments.
- Because this is only a source enumerator, semantic correctness of emitted opcodes is not visible in the chunk; any oracle must live elsewhere.
- Multi-condition `XC` permutations are especially fragile if parser rules or canonicalization change.
- Placeholder addresses like `064xxh` are systematic but opaque; they help uniqueness, not readability.

Study notes:
- Read the file as a grammar coverage matrix: each banner defines a production family, and the following block expands all operand combinations.
- The last visible lines confirm this is the end of the full-opcode sweep: `testend:` plus self-branch and `.end`.
- For understanding TIC54x addressing syntax, the `SUB ..._I`, `WRITA_I`, and `XOR ..._I` blocks are the densest reference material in this chunk.
