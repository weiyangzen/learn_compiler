# Research: sources/binutils-gdb/ld/ldelf.c

Source group: `group-000495-acfe2d456b92`
Grouped report: `Docs/researches/groups/group-000495-acfe2d456b92_research.md`

## `sources/binutils-gdb/ld/ldelf.c`
- Purpose: ELF emulation support layer for target emulations using `elf.em`, covering parse-time policy, DT_NEEDED discovery/loading, build-id/package metadata notes, pre-allocation ELF setup, dynamic archive opening, and orphan placement.
- Important symbols/configuration: globals `ldelf_emit_note_gnu_build_id`, `ldelf_emit_note_fdo_package_metadata`; parse hooks `ldelf_after_parse`, `ldelf_load_symbols`; DT_NEEDED machinery `ldelf_handle_dt_needed`, `ldelf_try_needed`, `ldelf_search_needed`; note writers `ldelf_setup_build_id`, `ldelf_setup_package_metadata`; allocation hook `ldelf_before_allocation`; orphan logic `ldelf_place_orphan`.
- Dependencies: broad coupling to BFD ELF internals (`bfd_elf_*`, `elf_tdata`, `elf_backend_data`, `elf_section_type`, `elf_link_hash_table`), linker globals (`link_info`, `command_line`, `search_head`, `nocrossref_list` indirectly through generic code), filesystem/env APIs (`stat`, `glob`, `getenv`, `fopen`), and optional JSON validation via `jansson`.
- Integration role: this is the central ELF-specific policy layer plugged into the generic emulation interface. It normalizes ELF linker flags, pulls in transitive shared libraries similar to runtime loader search order, configures dynamic sections/interpreter/audit state, emits ELF note sections, and determines default placement of ELF orphan sections.
- Risks: DT_NEEDED loading logic is stateful and heuristic-heavy, especially Linux version-conflict checks and libc-specific filtering; path substitution for `$ORIGIN/$LIB/$PLATFORM` and sysroot rewriting manipulates raw strings manually; build-id/package note writing directly patches section contents and file offsets; orphan placement relies on many ELF/BFD flags and can affect segment layout subtly.
- Study notes: notable policy points visible here are disabling `DT_RELR` outside PIC, forbidding ET_EXEC/PIE inputs as link inputs, stripping input `.note.gnu.build-id`, honoring `.gnu.warning` sections as diagnostics only, and treating `.note.*` alloc sections specially so PT_NOTE stays near headers.
