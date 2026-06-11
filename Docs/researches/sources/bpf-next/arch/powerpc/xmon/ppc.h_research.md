# Research: sources/bpf-next/arch/powerpc/xmon/ppc.h

Source group: `group-000855-c142b145cda8`
Grouped report: `Docs/researches/groups/group-000855-c142b145cda8_research.md`

## `sources/bpf-next/arch/powerpc/xmon/ppc.h`
Purpose: shared opcode/operand metadata schema for PowerPC disassembly/assembly, adapted from binutils/GDB tables and consumed by xmon’s disassembler-facing code.

Important symbols/configuration: `struct powerpc_opcode`, `struct powerpc_operand`, `struct powerpc_macro`; CPU feature bitmasks like `PPC_OPCODE_POWER8`, `PPC_OPCODE_VLE`, `PPC_OPCODE_VSX3`; operand flags like `PPC_OPERAND_SIGNED`, `PPC_OPERAND_OPTIONAL`, `PPC_OPERAND_RELATIVE`; helpers `PPC_OP()`, `VLE_OP()`, `ppc_optional_operand_value()`.

Dependencies/integration: declares external opcode/operand/macro tables, so this header is interface-only; depends on `uint64_t` and on downstream code to provide insert/extract callbacks and actual tables.

Risks: bitmask namespace is dense and historical; consumers must respect `PPC_OPSHIFT_INV`, optional-operand hacks, and VLE width differences or decode/encode logic can silently mis-handle instructions.

Study notes: this is the type system behind PowerPC instruction decoding, not the tables themselves; useful to understand xmon’s instruction dumping and any PowerPC disassembler glue.
