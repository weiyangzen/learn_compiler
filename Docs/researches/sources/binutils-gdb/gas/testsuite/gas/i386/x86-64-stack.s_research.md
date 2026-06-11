# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-stack.s

Source group: `group-000250-3bb2b6c20e2c`
Grouped report: `Docs/researches/groups/group-000250-3bb2b6c20e2c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-stack.s`
Byte-oriented test for stack/control opcodes under varying operand-size and REX prefixes, driven by a local `.macro try bytes:vararg` that emits raw opcode streams with plain, `0x66`, `0x48`, and combined prefixes. `_start` sequences `push`, `pop`, indirect call/jmp, and segment-register push encodings, then uses `nop` as a disassembly sync point; integration is with objdump/disassembler-side suffix/prefix interpretation rather than mnemonic parsing. Risk is that any change in prefix decoding or disassembly synchronization can invalidate many expected outputs at once.
