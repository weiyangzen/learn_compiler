# Research: sources/binutils-gdb/gas/config/tc-tic4x.h

Source group: `group-000201-f2768fed6b28`
Grouped report: `Docs/researches/groups/group-000201-f2768fed6b28_research.md`

## `sources/binutils-gdb/gas/config/tc-tic4x.h`
- Purpose: target header connecting TIC4X/TIC3X behavior to GAS.
- Important symbols/configuration: sets little-endian output, `OCTETS_PER_BYTE_POWER 2` (word-addressed semantics), `TIC_NOP_OPCODE`, `DOUBLEBAR_PARALLEL`, `LABELS_WITHOUT_COLONS`, `DOLLAR_DOT`, and `NUMBERS_WITH_SUFFIX`.
- Dependencies: installs target hooks implemented in `tc-tic4x.c`: `tic4x_unrecognized_line`, `tic4x_do_align`, `tic4x_start_line`, `tic4x_cleanup`, and `tic4x_md_finish`.
- Integration role: declares local-label policy (`LOCAL_LABEL(name)` treats `$`/`L` specially), switches byte emission to `number_to_chars_littleendian`, and routes alignment/start-line/cleanup/finish processing through TIC4X-specific code.
- Risks: several parser/assembler behaviors are controlled only by macros here, especially local-label handling and parallel-instruction support; understanding observed frontend behavior requires reading this header first.
- Study notes: this file explains why the implementation can accept TI-style `$n` labels, `||` parallel syntax, suffix-number literals, and word-addressed relocation math.
