# Research: sources/binutils-gdb/bfd/elf32-fr30.c

Source group: `group-000105-0ad56472177c`
Grouped report: `Docs/researches/groups/group-000105-0ad56472177c_research.md`

## `sources/binutils-gdb/bfd/elf32-fr30.c`
Purpose: BFD ELF backend for 32-bit FR30 objects. It defines FR30 relocation semantics, hooks them into generic ELF linking, and supplies minimal GC/vtable handling for the target.

Important symbols/configuration:
- `fr30_elf_howto_table[]` is the core ABI table. It maps FR30 relocation numbers to `HOWTO` descriptors, including bit widths, masks, PC-relative behavior, overflow policy, and special handlers.
- Custom reloc handlers:
  - `fr30_elf_i20_reloc()` packs a 20-bit absolute value into a split instruction field.
  - `fr30_elf_i32_reloc()` writes a 32-bit relocation into bytes starting at `address + 2` for `R_FR30_48`.
- `fr30_reloc_map[]`, `fr30_reloc_type_lookup()`, and `fr30_reloc_name_lookup()` bridge BFD reloc codes/names to FR30 ELF relocation IDs.
- `fr30_info_to_howto_rela()` validates `r_info` and assigns the `howto`.
- `fr30_final_link_relocate()` overrides generic relocation for `R_FR30_20`, `R_FR30_48`, and the two PC-relative branch forms.
- Backend wiring is done with target macros at the end: `ELF_ARCH`, `ELF_MACHINE_CODE`, `elf_backend_relocate_section`, `elf_backend_check_relocs`, `elf_backend_gc_mark_hook`, and `bfd_elf32_bfd_reloc_*_lookup`.

Dependencies/integration role:
- Depends on generic BFD/ELF helpers such as `_bfd_final_link_relocate`, `_bfd_elf_rela_local_sym`, `RELOC_FOR_GLOBAL_SYMBOL`, and vtable GC helpers.
- Includes `elf/fr30.h` for relocation constants and machine IDs.
- `fr30_elf_relocate_section()` is the linker-facing entry point: resolves local/global symbols, skips GNU vtable annotations, handles discarded sections, and invokes the target-specific relocate routine.

Risks:
- Several paths duplicate generic BFD relocation logic with comments like `FIXME: ... Is this right?`, so relocatable-link behavior is subtle.
- `R_FR30_20` and `R_FR30_48` rely on exact instruction bit packing; mask errors would silently corrupt codegen.
- PC-relative branches manually subtract `2` for FR30 branch semantics and reject odd displacements; any ISA misunderstanding here would mis-encode control flow.
- No special handling for advanced dynamic-linking machinery; this backend looks intentionally simple and mostly static-link focused.

Study notes:
- Read `fr30_elf_howto_table[]` first; it explains the target’s relocation surface area.
- Then follow `fr30_elf_relocate_section()` -> `fr30_final_link_relocate()` to see final-link behavior.
- The GNU vtable relocations are metadata-only and only matter for section GC.
