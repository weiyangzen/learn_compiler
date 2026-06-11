# Research: sources/bpf-next/arch/s390/include/asm/dis.h

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/include/asm/dis.h`
Purpose/role: disassembly support declarations plus a small inline instruction-length decoder. Key symbols are `insn_length()`, `show_code()`, `print_fn_code()`, `find_insn()`, and `is_known_insn()`.

Dependencies/integration: depends on generated `dis-defs.h` tables. Study note: `insn_length()` derives size from the first opcode byte using the s390 variable-length instruction encoding.
