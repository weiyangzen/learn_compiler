# Research: sources/binutils-gdb/include/opcode/avr.h

Source group: `group-000484-99ec7bd1a03b`
Grouped report: `Docs/researches/groups/group-000484-99ec7bd1a03b_research.md`

## `sources/binutils-gdb/include/opcode/avr.h`
- Purpose: AVR ISA capability flags plus a declarative instruction list driven by `AVR_INSN(...)` macro expansions supplied elsewhere.
- Important symbols: feature masks `AVR_ISA_*` and aggregate families like `AVR_ISA_AVR5`, helper predicates `REGISTER_P`, `AVR_UNDEF_P`, `AVR_SKIP_P`, `AVR_DISP0_P`, operand constraint legend in comments, and the long instruction table entries for core/pseudo mnemonics.
- Dependencies/configuration: this file expects `AVR_INSN` and likely `struct` definitions to be provided by the includer; it is a table source, not a standalone API header. Comments document operand letters and disassembly ordering rules.
- Integration role: one source of truth for mnemonic spelling, operand syntax, opcode bit patterns, word size, and ISA gating. Alias/pseudo behavior is represented by duplicate encodings (`clr`, `lsl`, `rol`, `tst`, `bclr`, `bset`, etc.) ordered so disassembly prefers one spelling.
- Risks: ordering is semantically important; changing entry order can change disassembly output. Some instructions share encodings and rely on operand constraints or “next entry” comments for correct interpretation. The `?` operand and hidden `__gcc_isr` pseudo are especially context-sensitive.
- Study notes: treat the binary pattern strings as the real encoding spec. The comments around undefined opcodes, skip instructions, and `b+0` load/store special-casing explain several decoder edge cases that are not obvious from the macro calls alone.
