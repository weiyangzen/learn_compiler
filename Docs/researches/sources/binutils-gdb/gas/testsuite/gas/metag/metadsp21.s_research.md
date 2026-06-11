# Research: sources/binutils-gdb/gas/testsuite/gas/metag/metadsp21.s

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/gas/testsuite/gas/metag/metadsp21.s`
Chunk count: 6

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/gas/testsuite/gas/metag/metadsp21.s/chunk-9b1350afa5df-00001-of-00006_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/binutils-gdb/gas/testsuite/gas/metag/metadsp21.s/chunk-9b1350afa5df-00002-of-00006_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/binutils-gdb/gas/testsuite/gas/metag/metadsp21.s/chunk-9b1350afa5df-00003-of-00006_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/binutils-gdb/gas/testsuite/gas/metag/metadsp21.s/chunk-9b1350afa5df-00004-of-00006_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/binutils-gdb/gas/testsuite/gas/metag/metadsp21.s/chunk-9b1350afa5df-00005-of-00006_research.md` |
| 6 | 1310720-1510387 | `Docs/researches/chunks/sources/binutils-gdb/gas/testsuite/gas/metag/metadsp21.s/chunk-9b1350afa5df-00006-of-00006_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-9b1350afa5df-00001-of-00006`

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

### Chunk 2: `chunk-9b1350afa5df-00002-of-00006`

## `sources/binutils-gdb/gas/testsuite/gas/metag/metadsp21.s`

This chunk is a dense operand-matrix test for the Meta DSP GAS backend. The visible content is almost entirely flat instruction instances, not executable program logic: it enumerates many legal-looking combinations of opcodes, condition/pipeline modifiers, register classes, immediates, and addressing modes so the assembler can parse and encode MetaDSP21 syntax across a very large surface area.

Important visible symbols and syntax:
- Opcode families covered heavily here: `SUBS`, `NEGS`, `SUBSNV`, `SUBSVS`, `ADDB8`, `ADDT8`, `ADDST8`, `ADDSB8`, `SUBT8`, `SUBB8`, `SUBST8`, `SUBSB8`, `AND`, `ANDQ`, `ANDS`, `ANDSQ`, `OR`, `ORQ`, `ORS`, `ORSQ`.
- Prefix/modifier space is a major focus: `D`, `DL`, `DM`, `DLO`, `DLM`, `DMO`, `DLMO`, `DMT`, `DWT`, `DLWT`, `DLMWT`, `DT`, plus conditional forms like `DHNE`, `DLLS`, `DECS`, `DLNE`, `DHCS`. The file is clearly stress-testing modifier interactions, not just base mnemonics.
- Operand classes vary systematically: data registers like `D0Re0`, `D1Re0`, lane/field forms like `D0.7`, `D1.16`, address/pointer registers like `A0FrP`, `A1LbP`, `A0.7`, `A1.8`, accumulator `AC1.0`, and special register `RD`.
- Addressing modes are the other major axis: plain indirect `[D1BR.1]`, post-increment/decrement `[A0.8++]`, indexed post-update `[D1BW.1+D1BWI.1++]`, mixed base/index forms like `[A1.7+A1.8++]`, and immediate forms such as `#0x7fff`, `#-0x8000`, `#-0x1`.
- T-slot syntax is exercised throughout: `T1`, `T2`, `T3` in both `mem,Tn` and `Tn,mem` positions, suggesting bundled/parallel-operation encoding coverage.

Dependencies and integration role:
- From the path and syntax, this source is consumed by the `gas` testsuite for the Meta target; its direct dependency is the Meta assembler parser/encoder, especially operand validation and instruction encoding tables.
- This chunk likely pairs with expected-output/diagnostic artifacts elsewhere in the testsuite, but none are visible here, so only the input-side role is certain.
- The chunk is ABI/binary-tooling relevant because it exercises exact assembly syntax that maps to target encodings; breakage here would indicate parser, constraint, or opcode-table regressions rather than runtime semantic bugs.

Risks and maintenance concerns:
- The test is extremely high-volume and low-structure. A small backend syntax change can invalidate many lines, and pinpointing the intended coverage of any single line is difficult.
- Because there are no comments, labels, or grouping markers in the visible region, reviewer intent is implicit. That makes pruning duplicates or extending coverage error-prone.
- Many cases differ by one modifier or addressing suffix; accidental duplication, silent gaps, or near-miss invalid combinations are hard to audit manually.
- As a partial chunk, it is not possible to tell whether this region is meant to assemble cleanly, intentionally mix valid/invalid cases, or align with generated expectations.

Study notes:
- Read this as a Cartesian-product coverage table, not hand-written algorithmic assembly.
- The visible progression clusters around opcode families while sweeping operand classes and memory forms; that pattern is the key to understanding why the file is so large.
- If investigating a Meta GAS bug, search this file for the exact mnemonic plus the relevant modifier/addressing suffix first; chances are a close variant already exists here.

### Chunk 3: `chunk-9b1350afa5df-00003-of-00006`

## `sources/binutils-gdb/gas/testsuite/gas/metag/metadsp21.s`

This chunk is a large operand-coverage matrix for the Meta DSP assembler tests. It is not algorithmic code; it is a flat list of assembly forms intended to exercise `gas` parsing/encoding for many Meta DSP instruction families and modifier combinations.

Important visible symbol families:
- Instruction classes: `SUBSB8`, `SUBST8`, `ORS`, `ORSQ`, `MULB8`, `MULT8`, `XOR`, `XORQ`, `XORS`, `XORSQ`, `MULSB8`, `MULST8`, `LSL`, `LSR`, `ASL`, `ASR`.
- Prefix/modifier forms: `D`, `DL`, `DM`, `DT`, `DLT`, `DMT`, `DLMT`, `DLQ`, `DLQT`, `DWT`, `DLWT`, `DMWT`, `DLMWT`, `DRT`, `DLRT`, `DRWT`, `DLRWT`, `DB`, `DLB`, `DG`, `DLG`, `DR`, `DLR`, `DBT`, `DLBT`, `DGT`, `DLGT`, `DGWT`, `DLGWT`, etc. The chunk suggests the test is validating prefix legality and encoding interactions, not just base mnemonics.
- Register and operand namespaces: data registers like `D0Re0`, `D1Re0`, `D0.7`, `D1.16`; accumulator/control operand `AC0.0`; address-like registers `A0FrP`, `A1LbP`, `A0.2`, `A0.7`, `A0.8`, `A1.3`, `A1.7`, `A1.8`; memory refs like `[D0AR.0]`, `[D0AW.0]`, `[D1BR.1]`, `[D1BW.1]`.
- Addressing modes under test: direct, post-increment/post-decrement (`++`, `--`), indexed update (`[D0AR.0+D0ARI.0++]`, `[D1BW.1+D1BWI.1++]`), compound A-register addressing (`[A0.7+A0.8++]`, `[A1LbP+A1.7++]`), and immediate literals like `#0x7fff`, `#-0x8000`, `#-0x1`.
- Predicate/condition encodings appear in mnemonics such as `ORSQNV`, `ORSQLE`, `ORSQPL`, `XORQNV`, `XORSQLE`, implying the assembler must distinguish condition-coded op variants.

Dependencies visible in the chunk are purely target-assembly-facing: it depends on GNU `gas` supporting the Meta architecture grammar, operand classes, and encoding rules for these DSP opcodes. As a testsuite source file, its integration role is to feed the Meta backend assembler/parser; expected outputs or pass/fail annotations are not visible here, so this chunk alone only shows input coverage, not validation strategy.

Risks and study notes:
- The file is extremely repetitive and likely generated or maintained as a manual cross-product; review risk is typo-level errors rather than logic bugs.
- Because this chunk lacks comments, labels, or `.word`/expected-encoding markers, it is hard to tell which cases are meant to be legal boundary cases versus ordinary regressions.
- Coverage emphasis in this slice is broad operand-form legality: arithmetic, logical, multiply, saturating/signed variants, conditional execution, and shift families across many memory/update modes.
- For study, treat it as a grammar inventory: map each prefix family, operand class, and addressing mode, then compare which combinations recur across `OR*`, `XOR*`, `MUL*`, and shift instructions. That pattern is the main signal in this chunk.

### Chunk 4: `chunk-9b1350afa5df-00004-of-00006`

## `sources/binutils-gdb/gas/testsuite/gas/metag/metadsp21.s`

This chunk is a dense assembler test matrix for MetaG DSP/dual-issue shift instructions. It is not algorithmic code; its purpose is to enumerate legal-looking instruction spellings and operand combinations so `gas` can parse, encode, and later compare output for a large cross-product of MetaDSP21 forms.

Important visible symbols and configuration:
- Shift op families dominate: `LSL`, `LSR`, `ASL`, `ASR`, plus suffixed forms such as `LSLS`, `LSRS`, `ASLS`, `ASRS`.
- Opcode prefixes/scheduling variants are heavily exercised: `D`, `DB`, `DL`, `DR`, `DG`, `DLB`, `DLR`, `DLG`, `DT`, `DLT`, `DWT`, `DLWT`, `DGT`, `DLGT`, `DGWT`, `DLGWT`, `DBT`, `DLBT`, `DBWT`, `DLBWT`, `DRT`, `DLRT`.
- Operand classes visible in the matrix:
  - Data regs: `D0Re0`, `D1Re0`, `D0.7`, `D1.7`, `D0.16`, `D1.16`
  - Accumulators: `AC0.0`, `AC1.0`
  - Address/pointer regs and frame/local-base aliases: `A0FrP`, `A1LbP`, `A0.7`, `A0.8`, `A1.7`, `A1.8`
  - Special/system names: `TTEXEC`, `TXENABLE`, `TXSTAT`, `TXMASKI`, `TXGPIOO`, `TXIDLECYC`, `PC`, `PCX`, `RA`, `RAM8X32`, `RAM8X`, `RABZ`, `RAWX`, `RAMX`
  - Literal shift counts: `#0xf`, `#0x10`, `#0x1f`
  - Memory forms: `[D0AR.0]`, `[D0AR.0++]`, `[D0AR.0+D0ARI.0++]`, `[D1BR.1]`, `[D1BR.1++]`, `[D1BR.1+D1BRI.1++]`, `[D0AW.0]`, `[D0AW.0++]`, `[D0AW.0+D0AWI.0++]`, `[D1BW.1]`, `[D1BW.1++]`, `[D1BW.1+D1BWI.1++]`
  - Trailing paired operands/testing resources: `T5`, bracketed `A0FrP`/`A1LbP` address expressions.
- Condition/predicate spellings are also under test: `NE`, `NV`, `LE`, `PL`, `LS` embedded in mnemonics like `DLNE ASLNE`, `DECS LSRLE`, `DLLS LSLLS`, `DHNE ASRPL`.

Dependencies and integration role:
- This file depends on MetaG target support in GNU `gas`: register tables, operand classifiers, parser grammar, condition-code parsing, and instruction encoder logic.
- The test likely integrates with the GAS testsuite harness by assembling this source and checking that all listed instruction variants are accepted and encoded consistently.
- The chunk specifically stresses operand-decoding boundaries across register, accumulator, immediate, memory, and special-register operands, as well as combined transfer/shift forms with `T5` and complex address-update syntax.

Risks visible from the chunk:
- Coverage is broad but brittle: because the file is essentially a giant cartesian product, small ISA grammar changes can cause large cascades of failures.
- Readability is very low; maintaining or auditing exact intended legality of each line is difficult without target documentation or expected-output files.
- The mix of ordinary registers and special names like `PC`, `RA`, `TX*`, `RAM*` suggests edge-case coverage where parser ambiguities are likely; these are precisely the places encoder regressions can hide.
- Immediate edge values `0xf`, `0x10`, and `0x1f` look intentional boundary tests for shift-width encoding and should be preserved carefully.

Study notes:
- Treat this as a specification-by-examples corpus for MetaG shift/transfer syntax rather than functional assembly.
- The visible organization is by operand mode families: pure register shifts, memory-source/destination shifts, accumulator-based forms, transfer-with-`T5` forms, then immediate-shift boundary cases.
- When researching failures, cluster by mnemonic prefix and addressing mode rather than by line number; adjacent lines usually vary only one operand dimension.
- If a parser or encoder bug appears, use these repeated matrices to isolate whether the break is tied to:
  - a specific shift op (`LSL` vs `ASR`)
  - an addressing update form (`[reg]` vs `[reg++]` vs indexed-postinc)
  - accumulator vs data-register operand class
  - conditional/suffixed opcode spellings
  - paired transfer syntax involving `T5` and bracketed address operands.

### Chunk 5: `chunk-9b1350afa5df-00005-of-00006`

## `sources/binutils-gdb/gas/testsuite/gas/metag/metadsp21.s` (chunk)

This chunk is an operand-coverage block for Meta DSP shift instructions in the GAS testsuite. It systematically enumerates `LSLS`, `LSRS`, `ASLS`, and `ASRS` across many encoding prefixes (`D`, `DL`, `DR`, `DG`, `DB`, `DLR`, `DLG`, `DLB`, `DT`, `DBT`, `DGT`, `DRT`, `DLRT`, `DGWT`, etc.), operand classes, addressing modes, and some condition-code forms. The apparent purpose is assembler acceptance and encoding regression coverage rather than algorithmic behavior.

Important visible symbols/configuration:
- Shift mnemonics: `LSLS`, `LSRS`, `ASLS`, `ASRS`.
- Immediate shift ranges explicitly exercised: `#0xf`, `#0x10`, `#0x1f`.
- Register/accumulator operands: `D0Re0`, `D0.7`, `D1Re0`, `D1.7`, `AC0.0`, `AC1.0`.
- Memory/addressing forms: `[D0AR.0]`, `[D0AR.0++]`, `[D0AR.0+D0ARI.0++]`, `[D1BR.1]`, `[D1BR.1++]`, `[D1BR.1+D1BRI.1++]`, `[D0AW.0]`, `[D0AW.0++]`, `[D0AW.0+D0AWI.0++]`, `[D1BW.1]`, `[D1BW.1++]`, `[D1BW.1+D1BWI.1++]`.
- Other address expressions used to probe parser/ABI naming: `[A1LbP+A1LbP++]`, `[A1LbP+A1.7++]`, `[A1LbP+A1.8++]`, `[A0FrP+A0FrP++]`, `[A0FrP+A0.7++]`, `[A0FrP+A0.8++]`.
- Transfer/test operands and specials: `T5`, `PC`, `PCX`, `RA`, `TXSTAT`, `TXENABLE`, `TXMASKI`, `TXGPIOO`, `TXIDLECYC`, `RAM8X32`, `RAM8X`, `RABZ`, `RAWX`, `RAMX`.
- Conditional/qualified spellings appear inline: `ASRSNV`, `LSLSNV`, `DLNE ASLSNE`, `DHNE ASLSPL`, `DHCS ASLSVS`, `DECS LSRSLE`, `DLLS ASLSLS`.

Dependencies and integration role:
- Depends on Meta/MetaDSP GAS parser support for all shown register names, accumulator names, special registers, prefix qualifiers, and post-increment/indexed addressing syntaxes.
- Integrates with binutils GAS tests by acting as a “can this source assemble correctly?” corpus for dense encoding-space coverage.
- The chunk likely works with expected object/disassembly baselines elsewhere in the testsuite, but those files are not visible here.

Risks and maintenance concerns:
- Extremely repetitive; accidental duplication or omission is hard to spot manually.
- Coverage is syntax-heavy and not self-describing, so future ISA/parser changes could silently invalidate subsets without easy diagnosis.
- Because many cases differ by one token only, formatter/editor mistakes or whitespace drift could introduce misleading failures.
- The chunk mixes plain, conditional, and special-register forms in one stream, which increases the chance of parser ambiguity regressions but also makes targeted debugging harder.

Study notes:
- Read this as a Cartesian-product test matrix: prefix family × shift op × operand shape × addressing mode × immediate/special-register variant.
- The `D0*` and `D1*` sections mirror each other, suggesting parallel coverage for two register banks or operand namespaces.
- The later portion broadens from normal data/address operands into special-register aliases and conditional encodings, which is useful for understanding which non-general-purpose symbols GAS accepts in shift positions.
- If researching failures, cluster lines by prefix (`DB*`, `DG*`, `DLR*`, `DT*`) and by addressing mode rather than reading sequentially.

### Chunk 6: `chunk-9b1350afa5df-00006-of-00006`

## `sources/binutils-gdb/gas/testsuite/gas/metag/metadsp21.s` (chunk)

This chunk is a dense assembler test corpus for Meta DSP/Meta-specific GAS parsing and encoding. It is almost entirely a matrix of instruction forms rather than program logic: the file enumerates valid spellings for many opcode families, operand classes, modifier prefixes, addressing modes, and immediate edge values so the assembler backend can be regression-tested against broad ISA coverage.

Important visible symbol families are architectural operand names and opcode modifiers, not labels or control flow. The chunk heavily exercises:
- Shift/bit ops: `LSLS`, `ASLS`, `LSRS`, `ASRS`, `FFB`, `ABS`, `NORM`, `CMP`, `MIN`, `MAX`, `NMIN`, `TST`.
- Multiply variants: a very large `MUL` matrix with prefixes such as `D`, `DL`, `DU`, `DM`, `DUM`, `DLUM`, plus suffixed forms like `...WT`, `...ZT`, `...NT`, `...PT`.
- Data movement and special ops: `MOV`, `GETD`, `SETD`, `GETL`, `SETL`, `RTDW`, `RTDSW`, `XSDW`, `XSDB`, `XSDSB`, `XSDSW`, `MMOVD`, `MMOVL`.
- Special immediate/config-style forms: `T0`, `TF`, `T7` with packed immediate fields.
- Boundary immediates: `#0xf`, `#0x10`, `#0x1f`, `#0x7fff`, `#-0x8000`, `#-0x1`, suggesting explicit coverage of encoding limits and sign handling.

The operand space is intentionally systematic. Visible register/address classes include data registers like `D0Re0`, `D0.7`, `D1Re0`, `D1.7`; accumulators like `AC0.0`, `AC1.0`; address/pointer registers like `A0FrP`, `A1LbP`, `A0.7`, `A1.8`; and memory/address forms such as `[D0AR.0]`, `[D0AR.0++]`, `[D0AR.0+D0ARI.0++]`, `[D1BR.1]`, `[D1BR.1++]`, `[D1BR.1+D1BRI.1++]`, plus mixed address expressions like `[A0FrP+A0.7++]`. The recurring prefixes (`D`, `DL`, `DH`, `DB`, `DW`, etc.) appear to encode execution width, lane, or mode distinctions, and the test matrix varies them aggressively across the same base opcode.

Dependencies are implicit: this source depends on the Meta GAS frontend/parser, the Meta opcode table/encoder, and the testsuite harness that assembles this file. No macros, includes, labels, or inline directives are visible in this chunk; its value comes from raw source-form coverage. Integration-wise, this is a backend conformance asset: changes in operand grammar, register-class validation, immediate-range checks, or encoding tables would show up here as assembly accept/reject regressions.

Main risks are maintainability and blind spots. The chunk is extremely repetitive and manually enumerated, so omissions, accidental duplicates, or near-duplicate typos would be hard to detect by inspection. Coverage is wide but mostly positive; this slice does not show explicit negative tests for illegal forms. Because semantics are not exercised here, only source acceptance/encoding paths are visible; runtime correctness is outside the scope of this file.

Study notes:
- Read it as an encoding matrix, not executable code.
- Group lines by opcode family first, then by operand pattern, then by modifier prefix.
- The most informative patterns are the boundary immediates and the repeated addressing-mode sweeps; those likely correspond to assembler edge cases.
- `GETD`/`SETD`/`GETL`/`SETL` and `MMOVD`/`MMOVL` near the end look like specialized ABI/toolchain-relevant moves because they stress packed registers, tuple operands, and structured memory forms.
- If researching assembler behavior, this chunk is most useful for discovering accepted surface syntax and operand-class combinations for the Meta DSP ISA.
