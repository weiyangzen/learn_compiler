# Research: sources/binutils-gdb/bfd/elf32-spu.h

Source group: `group-000118-a57a3adb9e5f`
Grouped report: `Docs/researches/groups/group-000118-a57a3adb9e5f_research.md`

## `sources/binutils-gdb/bfd/elf32-spu.h`
- Purpose: public SPU ELF backend interface and shared data definitions for the implementation file. It exposes linker parameters, per-section private data, overlay mode enums, built-in overlay-manager stream type, and entry points used by the linker frontend.
- Important configuration: `struct spu_elf_params` is the central runtime policy block. It carries callbacks for section placement, builtin overlay-manager loading, overlay-script creation, and relink; bitfields for `AUTO_OVERLAY`, `AUTO_RELINK`, `OVERLAY_RODATA`, stub emission, non-overlay stubs, LR-liveness analysis, stack analysis, stack symbol emission, non-IA text allowance, and `.fixup` generation; plus local-store bounds and overlay sizing knobs (`num_lines`, `line_size`, `max_branch`, reserved/fixed sizes, extra stack).
- Section-private state: `struct _spu_elf_section_data` extends `bfd_elf_section_data` with a union split by input/output role. Input sections store `stack_info` used by function/call-graph analysis; output sections store `ovl_index` and `ovl_buf` used by overlay numbering and segment generation. `spu_elf_section_data(sec)` is the key accessor macro used throughout the backend.
- ABI/tooling role: `enum _ovly_flavour` selects between `ovly_normal` and `ovly_soft_icache`, affecting stub encoding, overlay-table layout, and relocation behavior. `struct _ovl_stream` abstracts an in-memory builtin object for `spu_elf_open_builtin_lib`.
- Exported integration points: declarations such as `spu_elf_setup`, `spu_elf_create_sections`, `spu_elf_find_overlays`, `spu_elf_size_stubs`, `spu_elf_place_overlay_data`, and `spu_elf_check_vma` show the expected linker-driver sequence: initialize params, create special sections, detect overlays, size/place generated sections, then validate address ranges.
- Risks and study notes: the bitfield-heavy `spu_elf_params` packs many orthogonal policies into one struct, so callers must initialize every field coherently. The split input/output meaning inside `_spu_elf_section_data.u` is subtle but critical; misuse would corrupt either stack-analysis metadata or overlay metadata.
