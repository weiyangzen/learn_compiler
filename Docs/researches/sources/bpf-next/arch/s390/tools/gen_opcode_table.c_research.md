# Research: sources/bpf-next/arch/s390/tools/gen_opcode_table.c

Source group: `group-000875-0e8166ea89a0`
Grouped report: `Docs/researches/groups/group-000875-0e8166ea89a0_research.md`

## `sources/bpf-next/arch/s390/tools/gen_opcode_table.c`
Host generator that parses opcode metadata from stdin and emits enums/initializers for the in-kernel s390 disassembler. Important logic includes format-to-type classification via `insn_type_table`, instruction ingestion, long-name table generation, grouped opcode table generation, and offset metadata; dependencies are only libc and the external opcode text input. Integration role is build-time disassembler table synthesis; risks are abrupt `exit(EXIT_FAILURE)` on malformed input and tight assumptions about opcode string shapes and instruction formats. Study note: it groups by opcode prefix and instruction-format nibble placement.
