# Research: sources/binutils-gdb/opcodes/or1k-opc.c

Source group: `group-000573-83acca48a07f`
Grouped report: `Docs/researches/groups/group-000573-83acca48a07f_research.md`

## `sources/binutils-gdb/opcodes/or1k-opc.c`
Purpose: machine-generated OpenRISC 1000 opcode metadata and init glue for CGEN-based assembly/disassembly. It defines instruction bitfield formats (`CGEN_IFMT`), the main opcode table (`or1k_cgen_insn_opcode_table`), hash hooks, and `or1k_cgen_init_opcode_table`.

Important symbols/configuration: `or1k_cgen_insn_supported` gates instructions by `CGEN_INSN_MACH`; `CGEN_DIS_HASH`/`CGEN_ASM_HASH` support mnemonic/opcode lookup; `MAX_INSNS`-sized opcode table enumerates OR1K integer, memory, MAC, custom, and floating-point forms. The macro-insn tables are present but empty here.

Dependencies: CGEN core types/macros from `or1k-desc.h`, `or1k-opc.h`, and libiberty `xmalloc`; regex construction comes from `or1k_cgen_build_insn_regex`.

Integration role: this is the central decode/print/parse table the OR1K assembler/disassembler plugs into via `CGEN_CPU_DESC`. Other OR1K files populate field tables and instruction bases; this file wires opcode records into the CPU descriptor.

Risks: generated data must stay in sync with `or1k-desc` field/operand numbering; `or1k_cgen_init_opcode_table` allocates macro entries even though the macro table is empty, and relies on the surrounding CGEN init lifecycle to own/free that memory.

Study notes: most instruction variants reuse a small set of formats with different fixed opcode words; the disassembler hash is based on the high 6 bits (overridden in the header), not the default first byte.
