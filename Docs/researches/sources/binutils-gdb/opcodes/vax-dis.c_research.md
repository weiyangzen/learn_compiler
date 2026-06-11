# Research: sources/binutils-gdb/opcodes/vax-dis.c

Source group: `group-000582-e3963a016aba`
Grouped report: `Docs/researches/groups/group-000582-e3963a016aba_research.md`

## `sources/binutils-gdb/opcodes/vax-dis.c`
- Purpose: VAX single-instruction disassembler that fetches variable-length instructions, decodes addressing modes, and prints operands/instruction mnemonics.
- Important symbols: `reg_names`, `entry_mask_bit`, `NEXTBYTE/NEXTWORD/NEXTLONG`, `struct private`, `FETCH_DATA`, `fetch_data`, `print_insn_mode`, `print_insn_arg`, and `print_insn_vax`; `parse_disassembler_options` supports `-M entry:...` hints for ROM-like disassembly.
- Dependencies/config: uses `opcode/vax.h` opcode table `votstrs`, `disassemble_info` callbacks, BFD symbol flags (`BSF_FUNCTION`, `BSF_SYNTHETIC`), and longjmp-based bailout on memory faults.
- Integration role, risks, study notes: symbol-aware special cases treat function-entry words and PLT tails as data rather than instructions; operand decoding is recursive for index mode and guarded against invalid nested forms; state for parsed options and forced entry addresses is process-global and intentionally leaks memory because teardown hooks are absent.
