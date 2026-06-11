# Research: sources/binutils-gdb/include/opcode/ppc.h

Source group: `group-000487-0d5d8cacbf8d`
Grouped report: `Docs/researches/groups/group-000487-0d5d8cacbf8d_research.md`

## `sources/binutils-gdb/include/opcode/ppc.h`
- Major PowerPC opcode ABI header: opcode tables, operand tables, CPU/feature flags, VLE/LSP/SPE2 support, and helper macros for classic and prefixed instructions.
- Important symbols: `ppc_cpu_t`, `ppc_opindex_t`, `struct powerpc_opcode`, extern tables (`powerpc_opcodes`, `prefix_opcodes`, `vle_opcodes`, `lsp_opcodes`, `spe2_opcodes`), `struct powerpc_operand`, massive `PPC_OPCODE_*` feature bitmap set, operand flags `PPC_OPERAND_*`, and helpers like `PPC_OP`, `PPC_PREFIX_P`, `VLE_OP`, `ppc_optional_operand_value`.
- Dependencies: `<stdint.h>`; external parser `ppc_parse_cpu`; consumers define the real opcode/operand tables elsewhere.
- Integration role: this is the central contract between assembler/disassembler code and the data tables. It supports multiple instruction widths, optional operands, custom insert/extract callbacks, and feature/deprecation gating.
- Risks: feature bitmap space is huge and semantically layered; optional operand handling is subtle, especially `PPC_OPERAND_NEXT` and `PPC_OPERAND_OPTIONAL32`; custom insert/extract hooks mean not all operands follow simple bitmask/shift rules; prefixed/VLE/LSP/SPE2 paths make decode routing complex.
- Study notes: read in this order: `struct powerpc_opcode`, feature flags, `struct powerpc_operand`, operand flags, then the VLE/prefix helper macros. This header is mostly framework, not concrete instruction data.
