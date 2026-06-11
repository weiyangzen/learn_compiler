# Research: sources/binutils-gdb/opcodes/moxie-opc.c

Source group: `group-000568-322f52acb941`
Grouped report: `Docs/researches/groups/group-000568-322f52acb941_research.md`

## `sources/binutils-gdb/opcodes/moxie-opc.c`
- Purpose: defines the Moxie opcode metadata tables for all three instruction forms.
- Important symbols: `moxie_form1_opc_info[128]`, `moxie_form2_opc_info[4]`, and `moxie_form3_opc_info[16]` map opcode numbers to `itype` and mnemonic strings; the header comment documents the three instruction bit layouts.
- Configuration and encoding model: Form 1 is the broadest class with optional 32-bit or 16-bit extension words depending on `itype`; Form 2 is compact register-plus-8-bit-immediate; Form 3 is 10-bit PC-relative branching.
- Dependencies and integration: depends on `opcode/moxie.h` for `moxie_opc_info_t` and `MOXIE_F*`/`MOXIE_BAD` enums; these tables are read directly by `moxie-dis.c` and presumably the assembler side in the same architecture support.
- Risks: large swaths of form-1 space are explicitly reserved as `"bad"`, so consumers must not assume dense valid coverage; semantic meaning is split between this table and the disassembler’s formatting logic.
- Study notes: the table is highly readable and is the quickest way to enumerate supported Moxie mnemonics and which operand formatter each uses.
