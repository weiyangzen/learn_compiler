# Research: sources/binutils-gdb/opcodes/cr16-dis.c

Source group: `group-000540-33465129ca22`
Grouped report: `Docs/researches/groups/group-000540-33465129ca22_research.md`

## `sources/binutils-gdb/opcodes/cr16-dis.c`
- Purpose: Handwritten CR16 disassembler. It reads up to 3 words, matches the instruction against `cr16_instruction`, extracts operands, and prints assembly syntax through `disassemble_info`.
- Important symbols: `print_insn_cr16` is the public entrypoint; `cr16_match_opcode` chooses an `inst`; `make_argument` decodes operand fields into `argument`; `print_arg` and `print_arguments` format registers, immediates, branches, indexed forms, and special cases like `cinv`, `excp`, and register lists.
- Dependencies: `disassemble.h`/`disassemble_info` callbacks, `opcode/cr16.h` types and tables, and libiberty helpers such as `startswith`. It relies heavily on tables defined in `cr16-opc.c`: `cr16_instruction`, `cr16_optab`, register tables, condition tables, and trap tables.
- Integration role: this is the runtime consumer of the CR16 opcode metadata. The opcode table describes syntax and bit positions; this file turns that description plus fetched instruction words into printable text and instruction length.
- Risks: state is carried in file-scope globals (`instruction`, `cr16_currInsn`, `cr16_words`, `cr16_allWords`, flags), so the decoder is not reentrant/thread-safe. Memory-read failures in `get_word_at_PC` collapse to zero words, which can turn transport errors into `illegal` or misleading decodes. A large amount of operand behavior is encoded in mnemonic/type special cases, so table changes can silently require decoder changes.
- Study notes: the core mental model is a 48-bit packed instruction image (`cr16_allWords`) plus per-operand extraction rules. Branch and displacement printing are especially bespoke: signedness, relative addressing, and size suffixes are handled in `print_arg`, not solely by operand metadata.
