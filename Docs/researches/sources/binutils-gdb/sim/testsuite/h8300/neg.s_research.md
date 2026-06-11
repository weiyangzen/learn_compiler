# Research: sources/binutils-gdb/sim/testsuite/h8300/neg.s

Source group: `group-000662-dbbe3d1d868d`
Grouped report: `Docs/researches/groups/group-000662-dbbe3d1d868d_research.md`

## `sources/binutils-gdb/sim/testsuite/h8300/neg.s`
This is the negation test matrix for `neg.b`, `neg.w`, and `neg.l`, with full register coverage and H8SX-only memory/addressing forms from indirect through displacement and absolute modes. The data fixtures `byte_dest`, `word_dest`, and `long_dest` start at `0xa5...`, and the opening comment captures an important behavioral assumption: carry should be set for negating any nonzero value. It integrates through `testutils.inc` and doubles as an encoding map via the commented opcode sketches; main study risks are missing true overflow-edge inputs like `0x80/0x8000/0x80000000` and the manual mutation/reset of shared fixtures across many cases.
