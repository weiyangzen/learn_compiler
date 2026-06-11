# Research: sources/binutils-gdb/sim/testsuite/h8300/rotl.s

Source group: `group-000662-dbbe3d1d868d`
Grouped report: `Docs/researches/groups/group-000662-dbbe3d1d868d_research.md`

## `sources/binutils-gdb/sim/testsuite/h8300/rotl.s`
This file exercises rotate-left without carry on H8S/H8SX for byte, word, and long sizes, using both 1-bit and `#2` counts; H8SX adds memory/indexed variants, especially rich indexed byte/word/long forms with 16-bit and 32-bit base-index combinations. The key symbols are the reusable `byte_dest`, `word_dest`, `long_dest` fixtures and the repeated pattern of mutate, assert CCR/result, then restore fixture contents for later cases. It integrates as a deep simulator regression for rotate and indexed-address evaluation; the main risk is broad but repetitive structure where reset mistakes or copy/paste inconsistencies could leak across later tests.
