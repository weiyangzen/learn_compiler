## `sources/binutils-gdb/gas/testsuite/gas/tic54x/all-opcodes.s` (chunk)

This chunk is a large opcode-coverage test matrix for the TI C54x GAS backend. It is not algorithmic code; it is declarative test input that enumerates legal instruction forms so the assembler can accept, parse, and encode them correctly across operand classes, addressing modes, delay slots, and optional ISA features.

Important visible structure and symbols:
- Family headers in comments document the operand schema and expected variant count, for example `; MVDP_I : MVDP Smem_I, Pmad : 120`.
- Addressing coverage is systematic across `AR0`..`AR7`, with forms like `*ARn`, post/pre increment-decrement forms, `%` variants, displacement forms like `*ARn(....h)`, `*+ARn(...)`, and absolute indirect `*(....h)`.
- Register and operand namespaces exercised here include accumulators `A`/`B`, stack pointer `SP`, memory-mapped registers `MMR`, auxiliary registers `AR0`..`AR7`, `ASM`, port addresses `PA`, and immediate literals with C54x-style hex syntax like `033F0h`.
- Delay-slot instructions are explicitly followed by `NOP` padding in-source: `RCD`, `RETD`, `RETED`, `RETFD`, `RPTBD`, `RPTZ`, and all `RPT` variants shown here.
- Optional ISA handling is visible via `.if $isdefed("__allow_lp") ... .endif`, which gates `RND`.
- Test-generation policy is partly encoded in comments, e.g. “Skipped Indirect Addressing Modes 12-15 due to MMR access” and “Included Indirect Addressing Mode 3 due to Write Operation.”

Instruction groups visible in this partial view:
- Move/data-transfer coverage: `MVDK`, `MVDM`, `MVDP`, `MVKD`, `MVMD`, `MVMM`, `MVPD`.
- ALU/bit/normalize ops: `NEG`, `NOP`, `NORM`, many `OR` forms, `ORM`, `RSBX`, `SSBX`.
- Stack, memory, and port I/O ops: `POPD`, `POPM`, `PSHD`, `PSHM`, `PORTR`, `PORTW`, `READA`.
- Control-flow and repeat ops: `RC`, `RCD`, `RET*`, `RPTB`, `RPTBD`, `RPTZ`, `RPT` with immediate and memory operands.
- DSP/math-heavy forms: `POLY`, `SQDST`, `SQURA`, `SQURS`, `SQUR`, `SACCD`, `SRCCD`, `SAT`, `SFTA`, `SFTC`, `SFTL`.
- A very large `STH` matrix dominates the end of the chunk, combining source accumulator, shift values from negative through positive ranges, and the full indirect addressing set, including write-only forms marked as intentionally included.

Dependencies and integration role:
- The file depends on GAS’s C54x target parser and encoder understanding this assembly syntax; the surrounding testsuite path indicates it is intended for automated assembler regression tests.
- Its integration role is binary-tooling validation: it stress-tests operand decoding, encoding selection, immediate-range handling, special-register syntax, condition-code parsing, and delay-slot rules for the target backend.

Risks and maintenance notes:
- This is highly brittle, manually enumerated coverage data. A typo in one operand, count comment, or immediate literal can silently reduce coverage or misdiagnose a backend regression.
- Commented counts are part of the maintainability contract; if edited, they can drift from the actual number of emitted variants.
- The “skip/include due to MMR access/write operation” comments are important semantic exceptions; changing backend legality rules without updating these matrices will create false failures or missed cases.
- Because this is a partial chunk, it starts mid-sequence and ends mid-`STH` matrix (`S` at the end), so local completeness cannot be assessed from the prompt alone.

Study notes:
- Read this as a generated or generation-like exhaustiveness table, not hand-written control flow.
- The most valuable patterns are the operand taxonomies: condition combinations for `RC`/`RCD`, shift ranges for `OR`/`SFTA`/`SFTL`, and the repeated indirect-addressing template reused across memory instructions.
- If researching backend behavior, these sections tell you which operand combinations the testsuite considers valid and which special cases require explicit exclusion.
