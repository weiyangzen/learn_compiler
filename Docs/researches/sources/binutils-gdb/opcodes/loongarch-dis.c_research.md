# Research: sources/binutils-gdb/opcodes/loongarch-dis.c

Source group: `group-000555-aaee97358d8e`
Grouped report: `Docs/researches/groups/group-000555-aaee97358d8e_research.md`

## `sources/binutils-gdb/opcodes/loongarch-dis.c`
- Purpose: hand-written LoongArch disassembler implementation. It selects opcodes by binary format, applies user options, and prints operands with styled output.
- Important symbols/config: `get_loongarch_opcode_by_binfmt` lazily initializes per-ASE opcode hash tables and resolves aliases, including a special skip rule for `amswap.w` aliasing when `rd != rj`. `parse_loongarch_dis_options` recognizes `no-aliases` and `numeric`. `dis_one_arg` decodes each format operand and updates branch metadata. `print_insn_loongarch` is the public entry point.
- Dependencies: uses LoongArch opcode/ASE tables and register-name arrays from `opcode/loongarch.h`, `disassemble_info` styled-print/read-memory hooks, and helper routines from `loongarch-coder.c` such as `loongarch_decode_imm`, `loongarch_split_args_by_comma`, and `loongarch_foreach_args`.
- Integration role: architecture-specific disassembly frontend for GNU opcodes. It combines binary opcode selection with operand-format-driven printing and disassembler UI options.
- Risks/study notes: option parsing runs only once via static `not_init_yet`, so disassembler-option changes after first use will not take effect in-process. The function temporarily stores `&insn` in `info->private_data` for operand callbacks, which is fine synchronously but is implicit coupling. Alias display behavior depends on both global `loongarch_dis_show_aliases` and opcode-table `INSN_DIS_ALIAS` flags, so canonical-vs-alias output bugs should be traced through both layers.
