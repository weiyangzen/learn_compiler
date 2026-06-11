# Research: sources/binutils-gdb/gas/config/tc-tic30.h

Source group: `group-000201-f2768fed6b28`
Grouped report: `Docs/researches/groups/group-000201-f2768fed6b28_research.md`

## `sources/binutils-gdb/gas/config/tc-tic30.h`
- Purpose: target configuration header for the TIC30 assembler.
- Important symbols/configuration: defines big-endian target, `INSN_SIZE` = 4, operand count limit, operand markers (`@`, `*`, `|`), and `END_OF_INSN = '\0'`. `WORKING_DOT_WORD` is enabled.
- Dependencies: exposes `tic30_unrecognized_line` hook used by GAS to ignore leading `|` on the second half of a parallel instruction.
- Integration role: provides parsing constants consumed throughout `tc-tic30.c` and installs the custom unrecognized-line hook with `#define tc_unrecognized_line tic30_unrecognized_line`.
- Risks: behavior is tightly coupled to parser assumptions in `tc-tic30.c`; changing marker characters or operand limits would require synchronized parser updates.
- Study notes: this is a compact contract file. The most meaningful part is the syntax vocabulary that the C parser hardcodes.
