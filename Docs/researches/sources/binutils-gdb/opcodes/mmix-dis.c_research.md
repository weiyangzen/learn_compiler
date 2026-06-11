# Research: sources/binutils-gdb/opcodes/mmix-dis.c

Source group: `group-000568-322f52acb941`
Grouped report: `Docs/researches/groups/group-000568-322f52acb941_research.md`

## `sources/binutils-gdb/opcodes/mmix-dis.c`
- Purpose: implements MMIX disassembly, from raw 32-bit instruction fetch through opcode lookup, operand formatting, branch metadata, and symbolic register naming.
- Important symbols: `struct mmix_dis_info` caches register and special-register names; `initialize_mmix_dis_info` populates names from a `*REG*` BFD section or falls back to `$0`..`$255`; `get_opcode(unsigned long insn)` selects a `mmix_opcode` entry and enforces operand-class-specific constraints; `print_insn_mmix` is the disassembler entrypoint.
- Dependencies and integration: relies on `opcode/mmix.h` for `mmix_opcode`, `mmix_spec_regs`, operand/type enums, and opcode tables; uses `disassemble_info` callbacks (`read_memory_func`, `fprintf_func`, `print_address_func`, `memory_error_func`) and BFD symbol/section APIs to resolve register names from object metadata.
- Behavior details: caches first-match opcode candidates by top byte for speed; uses `bfd_getb32`, so MMIX instruction bytes are treated as big-endian in memory display; fills `disassemble_info` fields like `insn_type`, `target`, `data_size`, and `display_endian` so callers get branch/data-reference metadata.
- Risks: `get_opcode` correctness depends on `mmix_opcodes[]` grouping more-specific variants before less-specific ones; invalid enum cases abort via `BAD_CASE`; private data allocation is never freed here and is expected to follow binutils disassembler lifetime conventions.
- Study notes: read this alongside `mmix-opc.c`; operand rendering is driven almost entirely by `opcodep->operands`, while branch/dataflow classification is driven by `opcodep->type`.
