# Research: sources/binutils-gdb/opcodes/s390-dis.c

Source group: `group-000576-c7ffd278b61e`
Grouped report: `Docs/researches/groups/group-000576-c7ffd278b61e_research.md`

## `sources/binutils-gdb/opcodes/s390-dis.c`
- Purpose: S/390 disassembler frontend. It parses per-disassembler options, matches a 2/4/6-byte instruction against `s390_opcodes`, extracts operands from bitfields, and prints styled output.
- Important symbols: global option state (`opc_index`, `current_arch_mask`, `option_use_insn_len_bits_p`, `option_print_insn_desc`); `disassemble_init_s390`; `s390_insn_length`; `s390_extract_operand`; `skip_optargs_*`; `s390_print_insn_with_opcode`; `print_insn_s390`; option metadata helpers at the end.
- Dependencies: opcode tables and operand descriptors from `opcode/s390.h`/`s390-opc.c`, styled disassembly APIs, BFD section flags, and `libiberty` allocation helpers in the option-reporting path.
- Integration role: this is the runtime consumer of the generated/static S/390 opcode metadata. It also populates `disassemble_info` branch metadata (`insn_type`, `target`) for control-flow visualization.
- Risks: the option and opcode-index state is file-global, so initialization is not obviously thread-safe or per-instance; option parsing uses prefix checks (`startswith`), which is permissive; unknown-instruction fallback is formatting-oriented rather than diagnostic and depends on section flags plus optional length-bit behavior.
- Study notes: most of the sophistication is in operand extraction and omission rules, not opcode lookup. Optional operands can disappear when trailing values decode to zero.
