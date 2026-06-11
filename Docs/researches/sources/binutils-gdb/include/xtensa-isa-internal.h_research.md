# Research: sources/binutils-gdb/include/xtensa-isa-internal.h

Source group: `group-000492-023ebf691a69`
Grouped report: `Docs/researches/groups/group-000492-023ebf691a69_research.md`

## `sources/binutils-gdb/include/xtensa-isa-internal.h`
- Purpose: private/internal data structures backing the public Xtensa ISA library API.
- Important symbols: flag bits for operands/opcodes/states/interfaces; function-pointer typedefs for encoding/decoding/relocation hooks; internal descriptor structs for formats, slots, operands, iclasses, opcodes, regfiles, interfaces, functional units, states, sysregs, lookup tables, and the master `xtensa_isa_internal`.
- Dependencies: depends heavily on public opaque types and helper typedefs from `xtensa-isa.h` (`xtensa_insnbuf`, `xtensa_regfile`, `xtensa_funcUnit_use`, etc.).
- Integration role: implementation side of the ISA reflection/encode/decode library; table-driven decoding and lookup live here.
- Risks/study notes: many arrays are raw pointers with parallel counts; consistency bugs would surface as decoder corruption rather than compile-time errors.
