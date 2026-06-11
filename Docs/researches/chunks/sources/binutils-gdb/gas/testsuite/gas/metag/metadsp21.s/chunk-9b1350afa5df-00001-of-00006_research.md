## `sources/binutils-gdb/gas/testsuite/gas/metag/metadsp21.s`

This chunk is a hand-written GNU `gas` testcase for the Meta DSP21 assembler syntax. It is not algorithmic code; it is a dense corpus of instruction forms placed in `.text` so the assembler backend must parse and encode a very large cross-product of DSP operations, operand classes, condition codes, and parallel transfer/addressing modes.

Important visible symbols and syntax:
- Instruction families covered heavily in this chunk: `ADD`, `ADDS`, `SUB`, `SUBS`, `NEG`, `NEGS`, `MOV`, `MOVS`, plus condition-suffixed forms like `ADDPL`, `ADDLS`, `ADDLE`, `ADDNV`, `ADDSNV`, `SUBNV`.
- Prefix/modifier space is broad: `D`, `DO`, `DM`, `DL`, `DLO`, `DMO`, `DLM`, `DLMO`, `DT`, `DOT`, `DWT`, `DOWT`, `DLMT`, `DLMOT`, etc. The test is clearly probing legal combinations of DSP mode bits rather than program behavior.
- Operand classes span register lanes (`D0Re0`, `D1Re0`, `D0.7`, `D1.7`, `D0.16`, `D1.16`), accumulators (`AC0.0`, `AC1.0`), address/pointer registers (`A0FrP`, `A1LbP`, `A0.7`, `A1.7`, `A1.8`), memory forms (`[D0AR.0]`, `[D0AR.0++]`, `[D0AR.0+D0ARI.0++]`, `[D1BR.1++]`, `[D0AW.0+D0AWI.0++]`, `[D1BW.1+D1BWI.1++]`), special registers like `RD`, and immediates such as `#0x7fff`, `#-0x8000`, `#-0x1`.
- Parallel transfer / dual-issue syntax is a major focus: forms like `ADD ... [A0FrP+A0FrP++],T0` and `ADD ... T1,[A1LbP++]` exercise the grammar around arithmetic plus transfer slot operands.

Dependencies and integration role:
- The file depends on the Meta-target `gas` parser, operand classifier, and opcode/encoding tables recognizing all of these spellings exactly.
- No macros, includes, labels, or control flow are visible; the file is essentially pure assembler syntax coverage.
- Within the testsuite, this chunk serves as an encoding/acceptance matrix for the Meta DSP ISA, especially for operand legality and modifier interactions that would be easy to break in parser or opcode-table changes.

Risks and likely failure surfaces:
- Because coverage is expressed as a huge flat enumeration, maintenance is brittle: one backend syntax change can invalidate many lines with little locality.
- The same density makes omissions hard to notice; it is strong for regression detection but weak for human audit.
- The test appears focused on positive assembly cases. In this chunk there are no explicit `.err`-style negative cases, so illegal-form rejection is not covered here.
- Parallel-transfer and auto-increment/decrement forms are especially error-prone because small parser ambiguities (`T0,[...]` vs `[...] ,T0`, mixed address classes, immediate limits) can silently misencode if backend tables drift.

Study notes:
- Read this as an operand-compatibility matrix, not as executable logic.
- The chunk is structured in clusters: first `D0`-side arithmetic/move coverage, then memory-destination forms, then analogous `D1`/`B` register-bank coverage, then immediate and condition-code variants, then saturated (`*S`) and subtract/negate families.
- For backend research, useful anchors are the recurring operand templates: base register, lane register, accumulator, read-memory, write-memory, indexed-memory, and parallel `T0`/`T1` transfer forms. These likely map directly to opcode table dimensions in the Meta assembler implementation.
