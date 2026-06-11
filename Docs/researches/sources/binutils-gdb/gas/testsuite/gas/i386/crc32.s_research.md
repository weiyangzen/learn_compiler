# Research: sources/binutils-gdb/gas/testsuite/gas/i386/crc32.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/crc32.s`
Purpose: positive SSE4.2 `crc32` test across byte/word/dword forms and syntax aliases. It validates both mnemonic suffix variants (`crc32b/w/l`) and unsuffixed forms where operand size implies encoding, in AT&T and Intel syntax. Risk is size inference and alias normalization.
