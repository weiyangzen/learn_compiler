# Research: sources/binutils-gdb/include/opcode/cgen.h

Source group: `group-000484-99ec7bd1a03b`
Grouped report: `Docs/researches/groups/group-000484-99ec7bd1a03b_research.md`

## `sources/binutils-gdb/include/opcode/cgen.h`
- Purpose: generic infrastructure for CGEN-generated assemblers/disassemblers: attributes, ISA/machine descriptions, operands, fields, syntax encoding, instruction tables, keyword tables, handler dispatch, and CPU descriptor lifecycle.
- Important symbols: `CGEN_CPU_DESC`, `CGEN_ATTR` and attribute macros, `CGEN_ISA`, `CGEN_MACH`, `CGEN_FIELDS`, `CGEN_EXTRACT_INFO`, parse/insert/extract/print handler typedefs, `CGEN_OPERAND`, `CGEN_IFLD`, `CGEN_OPCODE`, `CGEN_IBASE`, `struct cgen_insn`, `CGEN_CPU_TABLE`, and APIs like `CGEN_SYM(cpu_open)`, `CGEN_SYM(init_asm)`, `cgen_lookup_insn`.
- Dependencies/configuration: includes `symcat.h`, `cgen/bitset.h`, and `<stdint.h>`. Many interfaces are conditional on `__BFD_H_SEEN__`, so `bfd_vma`-using signatures only appear when `bfd.h` was included first.
- Integration role: this is the abstraction layer that lets many targets share one assembler/disassembler framework while machine-specific `*-desc.h` files plug in tables and handlers. Hash tables, keyword lookup, operand parsing callbacks, and runtime-added entries all live here.
- Risks: the header is extremely stateful and macro-driven. Inclusion order around `bfd.h` changes available prototypes. Many structs contain variable-sized trailing attribute storage, so entry sizing must stay consistent with generated tables. Architecture-specific enums must align with generated data.
- Study notes: separate static description concepts from runtime state. Static: ISA, mach, operands, ifields, instructions. Runtime: `CGEN_CPU_TABLE`, hash tables, selected ISAs/machs, parser callbacks. The `CGEN_SYM` macro is the bridge between generic code and per-architecture generated symbol names.
