# Research: sources/bpf-next/arch/s390/kernel/dis.c

Source group: `group-000867-903049a48928`
Grouped report: `Docs/researches/groups/group-000867-903049a48928_research.md`

## `sources/bpf-next/arch/s390/kernel/dis.c`
- s390 instruction disassembler used for diagnostics: contains operand/format tables, opcode lookup tables, operand extraction logic, instruction formatting, and helpers to dump faulting code sequences.
- Key symbols are `operands[]`, `formats[]`, `find_insn()`, `print_insn()`, `show_code()`, and `print_fn_code()`; dependencies include `insn_length()`, user/kernel fault-safe copy helpers, and kallsyms-style symbol printing. Risks are table drift and operand-decoding correctness, especially for PC-relative, vector-extension, and long-displacement encodings.
