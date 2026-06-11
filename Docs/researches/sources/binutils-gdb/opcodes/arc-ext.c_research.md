# Research: sources/binutils-gdb/opcodes/arc-ext.c

Source group: `group-000536-faa9691368ea`
Grouped report: `Docs/researches/groups/group-000536-faa9691368ea_research.md`

## `sources/binutils-gdb/opcodes/arc-ext.c`
- Purpose: manages ARC extension metadata loaded from ELF sections and synthesizes extension opcode descriptors usable by the disassembler.
- Important symbols:
  - Internal map structures: `ExtAuxRegister`, `ExtCoreRegister`, `arcExtMap`.
  - Map lifecycle: `create_map`, `destroy_map`, `build_ARC_extmap`, `dump_ARC_extmap`.
  - Lookup APIs: `arcExtMap_insn`, `arcExtMap_coreRegName`, `arcExtMap_coreReadWrite`, `arcExtMap_condCodeName`, `arcExtMap_auxRegName`.
  - Opcode synthesis: `arcExtMap_genOpcode`.
- Dependencies: BFD section traversal and ELF contents loading; ARC extension declarations from `arc-ext.h`; `elf/arc.h`; libiberty allocation helpers.
- Integration role: runtime extension registry behind ARC disassembly. `arc_get_disassembler` loads `.arcextmap` / `.gnu.linkonce.arcextmap.*`, `arc-dis.c` consults this registry for extra core regs/aux regs/condition codes and for dynamically generated opcode patterns.
- Risks:
  - Global mutable singleton `arc_extension_map` is process-wide and not thread-safe.
  - `arcExtMap_genOpcode` heap-allocates synthetic opcode arrays but this file does not show any freeing after decode use.
  - `arcExtMap_insn` contains instruction “un-mangling” logic with architecture-sensitive bit interpretation; mistakes here misroute extension decoding globally.
  - The record parser trusts serialized section layout and does limited validation beyond record length terminators.
- Study notes: the key split is static metadata vs generated opcode rows. `create_map` imports extension names and identifiers; `arcExtMap_genOpcode` converts one extension description into many ARC opcode-table-shaped variants so the normal decoder can reuse its table machinery.
