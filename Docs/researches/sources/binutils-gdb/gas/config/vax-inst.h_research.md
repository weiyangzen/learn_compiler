# Research: sources/binutils-gdb/gas/config/vax-inst.h

Source group: `group-000206-b8428cad499d`
Grouped report: `Docs/researches/groups/group-000206-b8428cad499d_research.md`

## `sources/binutils-gdb/gas/config/vax-inst.h`
VAX instruction parse-tree header: it defines operand and instruction structures (`struct vop`, `struct vit`), operand/access/width metadata, synthetic-opcode flags, and branch/jump opcode constants used by VAX parsing/optimization code. It is source-structure glue rather than runtime logic, but it is ABI-relevant for any code sharing these parse nodes. Main risks are the dense encoding of semantics into small fields, use of raw source-span pointers in operands, and synthetic opcodes larger than the hardware opcode width.
