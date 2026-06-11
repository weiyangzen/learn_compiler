# Research: sources/binutils-gdb/include/opcode/pj.h

Source group: `group-000487-0d5d8cacbf8d`
Grouped report: `Docs/researches/groups/group-000487-0d5d8cacbf8d_research.md`

## `sources/binutils-gdb/include/opcode/pj.h`
- picoJava opcode argument-encoding header with compact operand-attribute macros and a flexible opcode record.
- Important symbols: operand encodings `O_16`, `O_U16`, `O_R16`, `O_8`, `O_R32`, etc.; extractor macros `ASIZE`, `PCREL`, `UNS`; `pj_opc_info_t`.
- Integration role: each operand attribute packs relocation kind, size, pcrel-ness, and signedness into one byte-like value; opcode entries may point either to a mnemonic string or a formatting function.
- Dependencies: none explicit.
- Risks: heavy bit packing and the union field make misuse easy; `opcode_next` suggests multiword or prefix relationships that are not self-explanatory here; comments are minimal about how relocation codes map to assembler backends.
- Study notes: this file is more of a tiny encoding ABI than a full opcode model. Focus on how operand metadata is compressed.
