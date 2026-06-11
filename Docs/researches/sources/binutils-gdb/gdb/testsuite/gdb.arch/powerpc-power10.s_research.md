# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/powerpc-power10.s

Source group: `group-000370-e499b4997828`
Grouped report: `Docs/researches/groups/group-000370-e499b4997828_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/powerpc-power10.s`
Purpose: very large Power10 opcode corpus, including both 32-bit and prefixed 64-bit instructions. `func` is only a container symbol; comments explain why prefixed instructions are emitted as paired `.long` words rather than `.quad`, to remain endian-robust for disassembly. Integration role is broad decoder/disassembler coverage, especially for new MMA/prefixed/vector instructions. Risk/study note: encoding layout and comment alignment are the actual value here.
