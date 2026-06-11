# Research: sources/binutils-gdb/opcodes/arc-dis.c

Source group: `group-000536-faa9691368ea`
Grouped report: `Docs/researches/groups/group-000536-faa9691368ea_research.md`

## `sources/binutils-gdb/opcodes/arc-dis.c`
- Purpose: full ARC disassembler implementation, including base ISA decoding, extension decoding, styled output, option parsing, and a higher-level instruction decode API.
- Important symbols:
  - State structs: `arc_operand_iterator` and private `arc_disassemble_info`.
  - Decode helpers: `find_format_from_table`, `find_format`, `operand_iterator_next`, `extract_operand_value`, `arc_insn_length`, `arc_opcode_to_insn_type`.
  - Extension/option plumbing: `add_to_decode`, `skip_this_opcode`, `parse_option`, `parse_cpu_option`, `parse_disassembler_options`, `arc_get_disassembler`, `disassembler_options_arc`, `print_arc_disassembler_options`, `arc_insn_decode`.
  - Data tables: `regnames`, `addrtypenames`, `cpu_types[]`.
- Dependencies: core disassembly API from `dis-asm.h`; ARC opcode model from `opcode/arc.h`; ELF machine data from `elf/arc.h` and `elf-bfd.h`; extension map services from `arc-ext.h`; public decode ABI from `arc-dis.h`; utility allocation/helpers from `libiberty.h`; translated messages from `opintl.h`.
- Integration role: central ARC runtime decoder for objdump/gdb/libopcodes. It not only prints instructions but also populates semantic metadata (`insn_type`, targets, delay slots, data size, writeback mode, explicit operands) consumed by `arc_insn_decode`.
- Behavior notes:
  - Supports 2/4/6/8-byte ARC instructions and optional LIMM fetch.
  - Distinguishes code vs non-code sections and falls back to `.byte/.short/.word` style data rendering.
  - Extension instructions are tried before the built-in opcode table.
  - `-M` options alter ISA mask, enabled extension classes, and immediate formatting.
- Risks: `info->private_data` is heap-allocated and never freed here, so lifetime is delegated outward. `MAX_DECODES` is fixed at 25 and only guarded by `assert`, which is not a production error path. Overlapping opcode spaces can trigger guessed-class warnings rather than deterministic decoding. Some correctness depends on ELF flags or explicit `-Mcpu=`/extension options.
- Study notes: this file is easiest to understand in layers: instruction length -> opcode lookup -> flag printing -> operand printing -> semantic metadata export. `arc_insn_decode` is effectively the structured API wrapper around textual disassembly.
