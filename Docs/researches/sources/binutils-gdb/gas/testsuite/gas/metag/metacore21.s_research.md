# Research: sources/binutils-gdb/gas/testsuite/gas/metag/metacore21.s

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/gas/testsuite/gas/metag/metacore21.s`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/gas/testsuite/gas/metag/metacore21.s/chunk-3cbfcf64fa77-00001-of-00002_research.md` |
| 2 | 262144-377321 | `Docs/researches/chunks/sources/binutils-gdb/gas/testsuite/gas/metag/metacore21.s/chunk-3cbfcf64fa77-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-3cbfcf64fa77-00001-of-00002`

## `sources/binutils-gdb/gas/testsuite/gas/metag/metacore21.s`

Purpose: this chunk is a large hand-written MetaG assembly corpus under `.text` that enumerates valid instruction forms for the `metacore21` GAS target. It behaves like an assembler acceptance/encoding test rather than an executable program: there are no labels, control-flow structure, or comments, just dense opcode coverage.

Important symbols/configuration:
- Uses only the `.text` directive in this chunk; no macros or includes are visible.
- Exercises many register classes and special-register names directly in source syntax: `D0Re0`, `D0.7`, `D1Re0`, `D1.7`, `A0FrP`, `A0.7`, `A1LbP`, `A1.7`, `RD`, `PC`, `PCX`, `RA`, `CPC0`, `CPC1`, plus control/status-like names such as `TXENABLE`, `TXSTAT`, `TTEXEC`, `TTCTRL`, `TTMARK`, `TTREC`, `GTEXEC`, `TXMASKI`, `TXGPIOO`, `TXGPIOI`, `TXPOLLI`, `TXIDLECYC`, `RAM8X32`, `RAM8X`, `RABZ`, `RAWX`, `RAMX`.
- Covers condition suffixes and flag-setting variants extensively: `EQ/NE/GT/GE/LT/LE/MI/PL/VS/VC/CS/CC/HI/NV`, plus `S` forms like `ADDS`, `SUBS`, `ANDS`, `ORS`, `XORS`, `ASRS`, `LSRS`, `LSLS`.
- Immediate boundary values are stressed repeatedly: `#0x7f`, `#0x80`, `#0xff`, `#0x7fff`, `#0x8000`, `#0xffff`, `#-0x1`, `#+262143`, `#-262144`, and displacement bounds like `#+0x7ff`, `#-0x800`.
- Instruction families visible in this chunk include ALU/logical ops, shifts, multiply, compare/test, register moves/swaps, byte get/set, branches/calls/jumps, lock/barrier-ish ops (`LOCK0`), and a very large cache-operation matrix (`CACHEWL`, `CACHERL`, `CACHEWD`, `DCACHE`).

Dependencies:
- This source depends on the MetaG GAS backend recognizing all of these mnemonics, suffixes, register aliases, addressing modes, and immediate ranges.
- It implicitly exercises instruction encoder logic for multiple operand classes: data regs, address regs, special regs, immediate forms, conditional forms, and memory operands with signed displacements.
- No external symbols or other source files are referenced in the visible chunk.

Integration role:
- The file is part of `gas/testsuite`, so its integration role is to feed the assembler target with a broad legal-syntax matrix for `metacore21`.
- The chunk is especially valuable for ABI/binary-tooling coverage because it stresses encoding boundaries and unusual architectural names that disassemblers, assemblers, and potentially objdump-based checks must agree on.
- The cache-op blocks are systematic enough to look like deliberate coverage of aligned offsets and positive/negative displacement encodings across several base/index register classes.

Risks:
- The file is highly manual and repetitive, so maintenance is brittle; changing operand legality or register naming rules could require many synchronized edits.
- Because the test oracle is implicit in the source text, failures may be hard to localize unless the testsuite has matching expected output elsewhere.
- Architectural intent is undocumented in the file itself; special-register semantics are not explained, so readers must already know MetaG syntax.
- As a partial chunk, this view cannot confirm whether the file also contains negative tests, directives, or expected diagnostics later.

Study notes:
- Read it as a coverage table, not as program logic.
- The opening regions focus on arithmetic/logical instruction-form explosion: plain, conditional, immediate, and flag-setting variants.
- Mid-file sections transition into shift/multiply/compare/test coverage, then register move/swap forms, byte memory operations, control-transfer range checks, and finally very dense cache-operation address-range sweeps.
- The most important thing to extract is operand legality and encoding boundaries for the MetaG assembler, not runtime behavior.

### Chunk 2: `chunk-3cbfcf64fa77-00002-of-00002`

## `sources/binutils-gdb/gas/testsuite/gas/metag/metacore21.s`

This chunk is a large assembler acceptance matrix for Meta core 2.1 memory/cache instructions. It does not define routines or control flow; instead it enumerates many legal-looking instruction forms so GAS can parse and encode a broad cross-product of mnemonics, register classes, special registers, and addressing modes.

Visible instruction families:
- Cache/control ops: `DCACHE`, `CACHERL`, `CACHEWL`, `CACHEWD`.
- Scalar memory writes/reads: `SETB/SETW/SETD/SETL`, `GETB/GETW/GETD/GETL`, `MOVB/MOVW/MOVD/MOVL`.
- Multi-element ops: `MSETD`, `MSETL`, `MGETD`, `MGETL`, `MMOVD`, `MMOVL`, `MMOV*`, `MDRD`.
- Memory-to-memory transfer forms: `XFRD`, `XFRL`.

Important symbols and operand classes visible in the chunk:
- General/address-like registers and aliases: `D0Re0`, `D1Re0`, `A0FrP`, `A1LbP`, `A0.7`, `A1.7`, `D0.7`, `D1.7`, plus array-like forms such as `D1Ar5`, `D1Ar3`, `A1.2`, `A1.3`.
- Special/system destinations or sources: `PC`, `PCX`, `RD`, `RA`, `RABZ`, `RAWX`, `RAMX`, `RAM8X`, `RAM8X32`, `CPC0`, `CPC1`, `TXENABLE`, `TXSTAT`, `TTEXEC`, `TTCTRL`, `TTMARK`, `TTREC`, `TXMASKI`, `GTEXEC`, `TXGPIOI`, `TXGPIOO`, `TXPOLLI`, `TXIDLECYC`.
- Addressing forms covered extensively: base+base, base++index, post-increment, pre-decrement (`[--reg]`), base+small-immediate, base++small-immediate, and cache-specific larger offsets.
- Immediate boundary values are clearly intentional test points: byte-scale `#0x1f` / `#-0x20`, word-scale `#0x3e` / `#-0x40`, dword-scale `#0x7c` / `#-0x80`, long-scale `#0xf8` / `#-0x100`, plus cache offsets up to `#0x7c0` and `#-0x800`.

Dependencies and integration role:
- Depends on GAS Meta architecture support understanding these mnemonics, register names, aliases, and addressing modes.
- As a testsuite source file, its role is likely parser/encoder coverage rather than execution semantics. The dense operand variation suggests regression protection for instruction decoding tables, operand constraint logic, and immediate-range handling in the assembler backend.

Risks visible from the chunk:
- The file is highly repetitive and likely hand-maintained or generator-produced; omissions and accidental duplicates would be hard to detect by inspection.
- Because this chunk is just raw instruction lists with no visible expected-output annotations here, failures may be hard to localize without the surrounding harness.
- Operand aliases like `RA`/`RD`/`PCX` and special registers such as `TX*`/`TT*` increase backend fragility: renaming or constraint changes in the assembler could break many cases at once.
- Boundary immediates are especially sensitive; off-by-one mistakes in operand validation would show up here.

Study notes:
- Treat the file as an ISA operand coverage map, not algorithmic code.
- The chunk is organized by mnemonic family, then by operand width and addressing mode permutations.
- The immediate values reveal the encoded displacement granularity for each width class.
- `XFRD`/`XFRL` sections are useful for studying allowed memory-to-memory transfer combinations, especially interactions between plain, post-increment, and mixed source/destination addressing forms.
