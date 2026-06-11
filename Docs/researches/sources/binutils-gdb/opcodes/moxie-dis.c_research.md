# Research: sources/binutils-gdb/opcodes/moxie-dis.c

Source group: `group-000568-322f52acb941`
Grouped report: `Docs/researches/groups/group-000568-322f52acb941_research.md`

## `sources/binutils-gdb/opcodes/moxie-dis.c`
- Purpose: implements the Moxie disassembler for the architecture’s three 16-bit instruction forms, including extension-word/immediate fetches for longer encodings.
- Important symbols: `OP_A`, `OP_B`, and `INST2OFFSET` decode register and PC-relative fields; `reg_names[16]` provides textual register names; `print_insn_moxie` dispatches by top instruction bits into Form 1, Form 2, or Form 3 and formats operands based on `moxie_opc_info_t.itype`.
- Dependencies and integration: depends on `opcode/moxie.h` for `moxie_form1_opc_info`, `moxie_form2_opc_info`, `moxie_form3_opc_info`, and operand type constants; integrates through `disassemble_info` callbacks and BFD endian helpers (`bfd_getb16/l16`, `bfd_getb32/l32`).
- Behavior details: base instruction length is 2 bytes, extended immediates grow to 4 or 6 total bytes depending on format; endian handling is runtime-selected from `info->endian`; PC-relative branches print resolved target addresses via `print_address_func`.
- Risks: table-driven decode assumes opcode tables are complete and consistent; unknown encodings print `"bad"` for reserved opcode slots, but unexpected `itype` values abort; static globals `fpr` and `stream` make the implementation non-reentrant/thread-hostile.
- Study notes: the core design is simple: bit-pattern class selection here, mnemonic/type definitions in `moxie-opc.c`.
