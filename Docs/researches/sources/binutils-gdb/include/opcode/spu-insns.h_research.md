# Research: sources/binutils-gdb/include/opcode/spu-insns.h

Source group: `group-000489-8fac3c289394`
Grouped report: `Docs/researches/groups/group-000489-8fac3c289394_research.md`

## `sources/binutils-gdb/include/opcode/spu-insns.h`
- Purpose: X-macro style SPU instruction catalog. It does not define storage itself; instead it expands `APUOP` / `APUOPFB` entries into enums or tables depending on the including context.
- Important symbols: helper macros `_A0`..`_A4` build operand descriptor arrays; each `APUOP` line encodes tag, format, opcode, mnemonic, assembly-argument layout, dependency signature, and execution pipe. The file also documents instruction formats, operand ordering conventions, dependency-digit encoding, and pipeline classes.
- Dependencies/integration/risks: requires prior definition of `APUOP`/`APUOPFB` and the operand-format constants from `spu.h`, so inclusion order matters. It is highly maintainable for shared data generation, but fragile: duplicate mnemonic variants, synonym entries, and heavy macro use mean a small edit can affect enums, assembler parsing, and disassembler tables simultaneously.
