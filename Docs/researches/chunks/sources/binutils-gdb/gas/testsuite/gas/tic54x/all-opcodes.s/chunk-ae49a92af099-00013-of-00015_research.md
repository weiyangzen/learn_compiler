## `sources/binutils-gdb/gas/testsuite/gas/tic54x/all-opcodes.s`

This chunk is a large operand-matrix for the `SUB` instruction in the TI C54x GAS testsuite. It enumerates many legal-looking assembly spellings rather than implementing program logic, covering combinations of indirect/register-relative/absolute memory operands, optional displacement-like values from `-16` through `15`, and accumulator selections involving `A` and `B`.

Important visible symbols and syntax:
- `SUB` is the only opcode in this chunk.
- Addressing forms vary heavily: `*ARn`, `*ARn-`, `*ARn+`, `*ARn-0B`, `*ARn+0B`, `*ARn-%`, `*ARn+%`, `*ARn(offset)`, `*+ARn(offset)`, `*(addr)`, and `%` suffixed variants.
- Registers covered here progress through `AR2`, `AR3`, `AR4`, and into `AR5`.
- Accumulator operands are exhaustively permuted: `A, A`, `A, B`, bare `A`, `B, A`, `B, B`, bare `B`.
- A signed small immediate-like field is swept across `-16..15` for most addressing forms.
- Trailing comments like `; 7305` appear to be monotonically increasing case IDs, useful for locating a failing encoding or parse case.

Dependencies and integration role:
- As a `.s` file under `gas/testsuite/gas/tic54x/`, this is assembler input for target-specific regression coverage.
- Its role is to stress parsing and encoding of `SUB` across C54x operand/addressing variants, especially edge-value immediates and punctuation-heavy address syntaxes.
- The value is breadth: a backend/parser change that mishandles one addressing spelling or operand ordering should fail on a narrow, identifiable case number.

Risks:
- The file is highly repetitive and likely generated or mechanically maintained; manual edits are likely to introduce omissions, duplicate cases, or misordered variants.
- Because many forms differ only by a character (`+`, `-`, `0`, `B`, `%`, parentheses), parser regressions can be subtle and easy to miss without this exhaustive matrix.
- If case numbers are referenced by external expectations or debugging workflow, renumbering or inserting rows can reduce traceability.

Study notes:
- Read this as a coverage table, not as algorithmic code.
- The key structure is the Cartesian product: addressing mode × immediate range × accumulator form.
- For backend work, these rows are useful exemplars of the accepted surface syntax for C54x `SUB`, especially uncommon variants like `%` suffixed indirect forms and parenthesized offsets.
