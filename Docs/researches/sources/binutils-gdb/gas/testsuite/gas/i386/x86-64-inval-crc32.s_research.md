# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-inval-crc32.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-inval-crc32.s`
Purpose: rejects illegal CRC32 width combinations in 64-bit mode. Important items: wrong accumulator widths, impossible source/destination pairs, bad suffixes, and Intel syntax mirrors. Integration role: operand-size checker for SSE4.2 CRC32. Risks/study notes: useful reference for valid CRC32 accumulator progression rules by source width.
