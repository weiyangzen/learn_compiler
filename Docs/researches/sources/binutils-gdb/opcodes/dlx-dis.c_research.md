# Research: sources/binutils-gdb/opcodes/dlx-dis.c

Source group: `group-000542-072a6d41a106`
Grouped report: `Docs/researches/groups/group-000542-072a6d41a106_research.md`

## `sources/binutils-gdb/opcodes/dlx-dis.c`
- Purpose: Hand-written DLX disassembler that decodes a 32-bit big-endian word into several instruction families by trial.
- Important symbols: Global decode scratch vars (`opc`, `rs1`, `rs2`, `rd`, `imm16`, `imm26`, `func`, `current_insn_addr`); extract helpers like `dlx_get_opcode`; family decoders `dlx_r_type`, `dlx_load_type`, `dlx_store_type`, `dlx_aluI_type`, `dlx_br_type`, `dlx_jmp_type`, `dlx_jr_type`; public entrypoint `print_insn_dlx`.
- Dependencies: Uses `opcode/dlx.h` opcode/function macros and `disassemble.h`. Output goes through `disassemble_info` callbacks.
- Integration role: Standalone decoder selected by `disassemble.c` for `bfd_arch_dlx`.
- Risks: Uses global mutable state, so it is not reentrant/thread-friendly in isolation. Opcode recognition is table-by-table linear search. Some formatting/padding logic is ad hoc (`operand_deliminator`).
- Study notes: Branch/jump immediates are manually sign-extended and converted to absolute target addresses using `current_insn_addr + 4`. Unrecognized encodings print `<Unrecognized Opcode>` rather than raw `.long`.
