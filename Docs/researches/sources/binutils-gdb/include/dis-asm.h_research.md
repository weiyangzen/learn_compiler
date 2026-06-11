# Research: sources/binutils-gdb/include/dis-asm.h

Source group: `group-000479-709279ccb789`
Grouped report: `Docs/researches/groups/group-000479-709279ccb789_research.md`

## `sources/binutils-gdb/include/dis-asm.h`
- Purpose: main interface between libopcodes disassemblers and callers, defining the callback-based `disassemble_info` context, style enums, option metadata, initialization helpers, and common utility functions.
- Important symbols/configuration: instruction classification `dis_insn_type`; styled output categories `disassembler_style`; callback typedefs `fprintf_ftype`, `fprintf_styled_ftype`, `disassembler_ftype`; large `disassemble_info` struct containing target description, symbol/reloc context, memory and printing callbacks, display controls, result fields (`insn_info_valid`, `insn_type`, `target`), and option string.
- Dependencies: includes `stdio.h`, `string.h`, and `bfd.h`; many fields use BFD symbols/types (`bfd_vma`, `asection`, `asymbol`, `arelent`, `bfd_architecture`, `bfd_endian`).
- Integration role: universal adapter used by objdump/GDB/libopcodes targets so every disassembler can be selected and driven through a common ABI regardless of ISA.
- Risks: `disassemble_info` is state-heavy and partially bidirectional; callers must initialize it correctly and honor callback contracts; public/private `flags` bit partitioning matters; `disassembler_options` may be temporarily mutated despite being `const char *`; correctness can depend on section/symbol context.
- Study notes: learn `disassemble_info` field groups in layers: I/O callbacks, target identity, symbol/reloc context, raw-buffer helpers, presentation knobs, then decoder result outputs. That structure explains most target disassembler interactions.
