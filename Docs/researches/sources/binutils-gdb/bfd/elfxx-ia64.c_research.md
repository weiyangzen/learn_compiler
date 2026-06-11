# Research: sources/binutils-gdb/bfd/elfxx-ia64.c

Source group: `group-000134-dcc119a6ffea`
Grouped report: `Docs/researches/groups/group-000134-dcc119a6ffea_research.md`

## `sources/binutils-gdb/bfd/elfxx-ia64.c`
- Purpose: IA-64 ELF relocation backend support for BFD. This chunk defines relocation metadata lookup, simple reloc hooks, bundle-level relaxation helpers, and the low-level routine that writes resolved values back into IA-64 instructions or data.
- Important symbols: `ia64_howto_table[]` is the central relocation descriptor table, populated via `IA64_HOWTO`; `elf_code_to_howto_index[]` plus `ia64_elf_lookup_howto` provide ELF-reloc-code to `reloc_howto_type` mapping; `ia64_elf_reloc_type_lookup` maps BFD relocation enums to IA-64 ELF relocations; `ia64_elf_reloc_name_lookup` resolves textual relocation names.
- Instruction handling: the `IS_NOP_*`, `IS_BR_*`, and slot/template bit macros encode IA-64 bundle layout knowledge. `ia64_elf_relax_br` rewrites eligible `br` forms into `brl` by converting the bundle to MLX and repacking slots; `ia64_elf_relax_brl` performs the inverse shape change; `ia64_elf_relax_ldxmov` rewrites an `ldxmov`-related instruction into `nop` or `mov` depending on register identity.
- Value installation: `ia64_elf_install_value` dispatches by relocation type into instruction operands (`IA64_OPND_*`) or plain data stores. It depends on `elf64_ia64_operands`, operand inserters from `opcode/ia64.h`, and BFD byte-order helpers like `bfd_getl64`, `bfd_putb64`, `bfd_putl32`.
- Integration role: this file is the executable core behind the declarations in `elfxx-ia64.h`; linker-side IA-64 code can use it for relocation lookup, relaxation, and final field insertion without duplicating IA-64 bitfield logic.
- Risks: relocation coverage is intentionally selective in `ia64_elf_install_value`, with unsupported or dynamic cases returning `bfd_reloc_notsupported`; several paths rely on exact bundle alignment and call `abort()` on impossible slot states; lazy initialization of `elf_code_to_howto_index` is one-shot stateful code.
- Study notes: the opening comment block is important because it documents linker-created IA-64 objects (`GOT`, `FPTR`, `FULL_PLT`, `PLTOFF`, `MIN_PLT`). The hardest part of this file is the IA-64 bundle repacking logic and the special handling for split immediates such as `IA64_OPND_IMMU64` and `IA64_OPND_TGT64`.
