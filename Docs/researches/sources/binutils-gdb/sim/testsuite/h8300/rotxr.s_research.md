# Research: sources/binutils-gdb/sim/testsuite/h8300/rotxr.s

Source group: `group-000662-dbbe3d1d868d`
Grouped report: `Docs/researches/groups/group-000662-dbbe3d1d868d_research.md`

## `sources/binutils-gdb/sim/testsuite/h8300/rotxr.s`
This is the rotate-through-carry-right companion, with register forms plus extensive H8SX memory coverage across indirect, auto-update, displacement, and absolute modes for byte/word/long. It is strong as binary-tooling reference because many cases include commented literal encodings, and the expected results clearly separate rotate-through-carry semantics from plain `rotr`. The main risk is stylistic and possibly semantic inconsistency in the reset code: many blocks use unsuffixed `mov #0xa5a5a5a5, @byte_dest/@word_dest` instead of explicit `.b/.w/.l` restores, which is unusual relative to neighboring files and worth scrutiny.
