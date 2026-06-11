# Research: sources/binutils-gdb/opcodes/visium-dis.c

Source group: `group-000582-e3963a016aba`
Grouped report: `Docs/researches/groups/group-000582-e3963a016aba_research.md`

## `sources/binutils-gdb/opcodes/visium-dis.c`
- Purpose: Visium disassembler for fixed 32-bit instructions, split by major instruction class with parity checking before decode.
- Important symbols: `struct private`, `FETCH_DATA/fetch_data`, `size_names`, `cc_names`, and `disassem_class0` through `disassem_class3`; `print_insn_visium` computes byte parity, class-selects on `(ins >> 25) & 0x3`, and prints `err` on illegal encodings.
- Dependencies/config: relies on masks/opcode constants from `opcode/visium.h`, `disassemble_info` callbacks, and `setjmp`/`longjmp` for fetch failures.
- Integration role, risks, study notes: decoder is handwritten and validation-heavy, rejecting illegal combinations of condition-code bits, EAM/FP selectors, size fields, and unused bits; branch metadata in `disassemble_info` is mostly defaulted and not richly populated; parity failure short-circuits all decode, so parity is part of architectural validity here.
