# Research: sources/binutils-gdb/gas/testsuite/gas/metag/metacore12.s

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/gas/testsuite/gas/metag/metacore12.s`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/gas/testsuite/gas/metag/metacore12.s/chunk-49685bb2a100-00001-of-00002_research.md` |
| 2 | 262144-316000 | `Docs/researches/chunks/sources/binutils-gdb/gas/testsuite/gas/metag/metacore12.s/chunk-49685bb2a100-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-49685bb2a100-00001-of-00002`

## `sources/binutils-gdb/gas/testsuite/gas/metag/metacore12.s`

This is a large GAS testsuite input for the Meta/MetaCore 1.2 target. In the visible chunk it serves as an assembler acceptance matrix: a flat `.text` section packed with legal instruction spellings, operand classes, condition-code suffixes, immediate forms, and addressing modes, with no control-flow structure or runtime logic beyond what is needed to exercise parsing and encoding.

Important visible symbol patterns are architectural register names and special destinations/sources rather than labels or macros. General/data-like operands include `D0Re0`, `D1Re0`, `D0.7`, `D1.7`; address/control-style operands include `A0FrP`, `A1LbP`, `A0.7`, `A1.7`, `CPC0`, `CPC1`, `PC`, `PCX`, `RA`, `RD`; special-purpose or memory-window-like names include `TXENABLE`, `TXSTAT`, `TXMASKI`, `TXPOLLI`, `TXIDLECYC`, `RAM8X32`, `RAM8X`, `RABZ`, `RAWX`, `RAMX`. The file systematically covers instruction families: moves and branches (`MOV*`, `CALLR`, `JUMP`, `BNV`, `SWITCH`), arithmetic (`ADD*`, `SUB*`, `NEG*`, `CMP*`, `MIN/MAX/NMIN`, `ABS`, `NORM`), logic (`AND*`, `OR*`, `XOR*`, `TST*`), shifts (`LSL/LSR/ASR` and `*S` flag-setting forms), multiply (`MULD`, `MULW`, `MULDT`), cache/control (`DCACHE`), byte/word/dword/long memory ops (`SETB/SETW/SETD/SETL`, `GETB/GETW`, `MOVB/MOVW`, `MSETD/MSETL`), and special data transforms (`XSDB`, `XSDSW`, `RTDW`). Condition suffixes such as `LE`, `NV`, `PL`, `LS`, `NE`, `VS` are heavily cross-producted with those instructions, as are immediate ranges like `#0x7f`, `#0x80`, `#0xff`, `#0x7fff`, `#0x8000`, `#+262143`, `#-262144`, and signed displacement boundaries like `#-0x800`.

Dependencies are entirely on the Meta GAS frontend: parser, operand classifier, condition-suffix handling, relocation/immediate-range checks, and encoder for MetaCore 1.2-specific forms. The test also depends on the testsuite harness knowing how to assemble this file and compare success/failure or emitted opcodes elsewhere, but that harness is not visible here. There are no includes, macros, symbols, or external references in this chunk.

Its integration role is as ABI/binary-tooling coverage rather than executable program logic. The file is probing whether assembler support accepts the full legal operand surface for MetaCore 1.2, especially mixed register classes, special registers, flag-setting mnemonics, and dense memory addressing syntax such as `[base+offset]`, `[base+index]`, `[base++index]`, `[reg++#imm]`, and predecrement ` [--reg] `. The exhaustive style suggests it is meant to catch regressions in opcode tables or operand constraints when GAS changes.

Main risks are maintenance and diagnostic precision. Because the file is a long unstructured enumeration, a single assembler/parser regression can produce a noisy failure far from the conceptual category being tested. Duplication also makes it hard to see coverage gaps or accidental omissions, and the chunk ends mid-instruction (`MOVW RAM8X32,[A1LbP++A1LbP]` sequence truncates), so any conclusions here must be limited to the visible portion only. Study-wise, the fastest way to read it is by instruction family and operand pattern, not linearly: note boundary immediates, condition-code variants, special registers, and the progression from ALU ops to loads/stores/cache ops, since that reveals what the assembler backend is expected to recognize.

### Chunk 2: `chunk-49685bb2a100-00002-of-00002`

## `sources/binutils-gdb/gas/testsuite/gas/metag/metacore12.s`

This chunk is a dense assembler test corpus for the Meta/MetaCore GAS backend, not algorithmic program logic. The visible portion systematically enumerates legal instruction/addressing combinations for load/store and transfer families across operand widths: `GETB/GETW/GETD/GETL`, `MOVB/MOVW/MOVD/MOVL`, `MGETD/MGETL`, `MMOVD/MMOVL`, `XFRD/XFRL`, plus `MDRD`. The structure strongly suggests coverage-driven syntax/encoding validation: many lines differ only by register class, width, increment mode, or displacement boundary.

Important symbols and operand spaces visible here are the Meta register families and special destinations/sources: data/address registers such as `D0Re0`, `D1Re0`, `A0FrP`, `A1LbP`, lane-style forms like `D0.7`, `A1.7`, control or special registers like `PC`, `PCX`, `TXENABLE`, `TXSTAT`, `TXMASKI`, `TXIDLECYC`, and memory-space aliases such as `RA`, `RAM8X32`, `RAM8X`, `RABZ`, `RAWX`, `RAMX`, `RD`. The chunk emphasizes binary-tooling-sensitive edge cases: mixed base+index forms (`[D0Re0+D0.7]`, `[A1.7+A1LbP]`), predecrement (`[--A0.7]`), postincrement on either side (`[A1LbP++A1LbP]`, `[A1LbP+A1LbP++]`), double-postincrement combinations (`[D1Re0++D1.7]`, `[D1Re0+D1.7++]`), and immediate boundaries that appear width-scaled: byte-like `#0x1f/-0x20/-0x1`, word-like `#0x3e/-0x40/-0x2`, dword-like `#0x7c/-0x80/-0x4`, long-like `#0xf8/-0x100/-0x8`.

Integration-wise, this file serves as assembler conformance input for the `gas` Meta target: if parsing or opcode emission changes, these lines should catch regressions in accepted operand classes, increment semantics, and immediate-range handling. The multi-register forms (`MGET*`, `MMOV*`, `XFR*`) are especially important because they stress operand-count rules and complex address encoding rules that are easy to regress in an assembler backend.

Risks in this test style are maintainability and diagnosability. The file is intentionally exhaustive but almost uncommented, so failures may be hard to localize to a specific ISA rule. Because the chunk is mostly repetition with small token changes, accidental omissions or duplicated cases are easy to miss in review. Study it by grouping lines by instruction family and then by addressing mode pattern rather than reading sequentially; the immediate constants and placement of `++`/`--` appear to be the main coverage axes.
