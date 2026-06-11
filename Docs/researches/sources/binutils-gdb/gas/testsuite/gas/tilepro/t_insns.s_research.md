# Research: sources/binutils-gdb/gas/testsuite/gas/tilepro/t_insns.s

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/gas/testsuite/gas/tilepro/t_insns.s`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/gas/testsuite/gas/tilepro/t_insns.s/chunk-824ad0090737-00001-of-00002_research.md` |
| 2 | 262144-399011 | `Docs/researches/chunks/sources/binutils-gdb/gas/testsuite/gas/tilepro/t_insns.s/chunk-824ad0090737-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-824ad0090737-00001-of-00002`

This chunk is a large TilePro assembly test input, not application logic. Its visible purpose is broad operand/packetization coverage: it enumerates many single instructions plus hundreds of bundled forms like `{ insn ; branch }`, `{ branch ; insn }`, and 3-instruction packets such as `{ alu ; alu ; load/store }`. The file starts with a local label `target:` followed by many `nop`s, then repeatedly branches/jumps back to `target`, so the assembler must resolve local control-flow references while also validating TilePro bundle syntax.

Important visible symbols and structure:
- `target`: the only visible label, used as the branch/jump destination for `b*`, `j`, and `jal` forms.
- Packet syntax: `{ ... ; ... }` and `{ ... ; ... ; ... }` is central; ordering varies intentionally, which suggests slot/issue-rule testing rather than semantic execution.
- Register patterns are systematic: `r5/r6/r7` for ALU-style operands, `r15/r16/r17` for alternate bundles, and `r25/r26` around load/store/prefetch forms.
- Immediate-bearing instructions appear in many forms: `addi`, `addli`, `addlis`, `auli`, `movei`, `moveli`, `movelis`, `ori`, shifts, compare-immediates, etc.
- Instruction classes visible include control flow (`bbnst`, `bz`, `jal`, `jr`, `jrp`), arithmetic/compare, vector-ish byte/halfword ops (`addbs_u`, `packhb`, `sadb_u`), memory (`lb/lh/lw`, signed and unsigned, `sb/sh/sw`, `prefetch`), CRC/bit ops (`crc32_*`, `clz`, `ctz`, `pcnt`, `bitx`, `bytex`), and privileged/system-ish ops (`mfspr`, `mtspr`, `iret`, `raise`, `flush`, `inv`, `dtlbpr`).

Dependencies and integration role:
- Depends on the TilePro GAS parser accepting this ISA’s mnemonics, operand forms, register names, immediates, label references, and packet delimiters.
- Depends on backend bundle legality/encoding logic, because many cases differ only by instruction order or by swapping branch/memory/system instructions into the packet.
- Within the visible repository path, this is clearly a `gas` testsuite source file; its integration role is to feed the assembler a dense legality/encoding matrix for TilePro instruction forms.

Risks and study notes:
- The file is extremely dense and repetitive, so manual maintenance is error-prone; accidental duplicate/omitted combinations would be hard to notice.
- There are no comments or directives in the visible chunk, so intent must be reconstructed from patterns rather than documentation.
- The visible chunk alone does not show expected output or pass/fail criteria, so this source by itself only proves input coverage, not what encoding is asserted.
- The leading `nop` block likely exists to give branch/jump tests a stable backward target and some displacement/alignment space; that is an inference from the source layout, not an explicit comment.
- The chunk is partial and ends mid-entry, so any conclusions should be limited to “broad syntax/bundle coverage” rather than complete-file guarantees.

### Chunk 2: `chunk-824ad0090737-00002-of-00002`

**File:** `sources/binutils-gdb/gas/testsuite/gas/tilepro/t_insns.s`  
**Chunk:** partial late-file view

This chunk is assembler test input for the TILEPro GAS backend. It is almost entirely a dense matrix of bundled instruction forms using TILEPro packet syntax like `{ ... ; ... }` and `{ ... ; ... ; ... }`, exercising many opcode pairings/triples rather than implementing runtime logic.

Purpose:
- Stress the assembler’s TILEPro instruction parser, operand validation, and bundle/issue-slot encoding rules.
- Cover a wide spread of opcode families and suffixed variants: scalar ALU ops, compares (`seq*`, `slt*`, `sne*`), shifts (`shl*`, `shr*`, `sra*`), loads/stores (`lb/lh/lw`, `sb/sh/sw`, `prefetch`), multiply variants (`mulhh*`, `mulhl*`, `mulll*`, `mullla*`, `mulhha*`, `mulhlsa*`), byte/halfword SIMD-like ops, and privileged/special ops (`ill`, `iret`, `inv`, `jalr`, `jrp`, `mtspr`, `dtlbpr`, `mf`, `finv`, `wh64`, `tns`).
- Verify both register and immediate encodings, especially repeated immediates `5`, `0x1234`, and special operands like `info 19` and `mtspr 0x5, r16`.

Important visible structure and symbols:
- No labels, macros, or control flow are visible in this chunk; it is pure enumerated test data.
- Bundles use braces with semicolon-separated instructions, indicating explicit multi-op packet formation.
- Operand patterns are highly regular:
  - ALU/test registers: mostly `r5`, `r6`, `r7`, `r15`, `r16`, `r17`
  - Memory forms frequently use `r25`, `r26`
  - Immediate-bearing forms repeatedly use `5` and `0x1234`
- The chunk appears organized by leading opcode families, e.g. long runs for `seqi`, `sh*`, `slt*`, `sne*`, `sra*`, `sub*`, `sw*`, `tblidxb*`, `xor*`, `xori`.

Dependencies and integration role:
- Depends on GAS support for TILEPro instruction names, operand classes, and packetization syntax.
- Because this is under `gas/testsuite`, its role is as source input for automated assembler regression tests, especially ABI/binary-tooling-relevant instruction encoding and legality checks.
- The repeated cross-product style strongly suggests this file is meant to catch regressions in opcode table definitions, bundling restrictions, and special-case encoders rather than semantic execution behavior.

Risks and maintenance concerns:
- Extremely low readability: failures are hard to localize because many lines differ only by one opcode or operand form.
- High brittleness if TILEPro opcode tables or bundle legality rules change; many expected results may need synchronized updates elsewhere.
- Manual edits are risky because the file’s value comes from systematic coverage; accidental duplication/omission is hard to detect by inspection.
- This chunk alone does not show comments or generation metadata, so it is unclear whether the file is hand-maintained or machine-generated.

Study notes:
- Read it as a coverage matrix, not as a program.
- Focus on recurring test dimensions:
  - opcode family variants (`b/h/u/i` suffixes)
  - register vs immediate forms
  - single, dual, and triple instruction bundles
  - interaction of memory ops, arithmetic ops, and special/privileged ops inside one packet
- If researching a specific mnemonic, search for all its neighboring bundle combinations in this file; that is where backend legality/encoding coverage is concentrated.
