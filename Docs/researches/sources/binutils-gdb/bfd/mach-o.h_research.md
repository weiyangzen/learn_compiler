# Research: sources/binutils-gdb/bfd/mach-o.h

Source group: `group-000142-803782f022a4`
Grouped report: `Docs/researches/groups/group-000142-803782f022a4_research.md`

## `sources/binutils-gdb/bfd/mach-o.h`
- Purpose: internal Mach-O BFD interface and data model. It defines the in-memory representation of Mach-O headers, sections, load commands, symbols, relocations, backend hooks, and exported helper APIs.
- Important symbols/config:
  - Core structs: `bfd_mach_o_header`, `bfd_mach_o_asymbol`, `bfd_mach_o_section`, `bfd_mach_o_segment_command`, `bfd_mach_o_load_command`, `mach_o_data_struct`.
  - Symbol/dynamic-linking state: `bfd_mach_o_symtab_command`, `bfd_mach_o_dysymtab_command`, `bfd_mach_o_dylib_module`, `bfd_mach_o_dylib_reference`.
  - Load-command payload structs: dylib/dylinker, UUID, dyld info, version-min, encryption-info, main, note, build-version, etc.
  - Backend extension point: `bfd_mach_o_backend_data` with relocation hooks, thread printer, section-name translations, and target section-type validator.
  - Name translation interfaces: `mach_o_section_name_xlat`, `mach_o_segment_name_xlat`, plus lookup helpers.
  - State sentinels: `SYM_MACHO_FIELDS_UNSET`, `SYM_MACHO_FIELDS_NOT_VALIDATED`.
- Dependencies:
  - `mach-o/loader.h` and `mach-o/external.h` for Mach-O constants and external wire-format structs.
  - BFD core types like `bfd`, `asection`, `asymbol`, `arelent`, `bfd_architecture`.
- Integration role:
  - Shared contract between `mach-o.c`, target-specific Mach-O backends, and generic BFD call sites.
  - Encodes both parsed file state and output-construction state inside `abfd->tdata.mach_o_data`.
- Risks:
  - Frequent use of `unsigned long` beside fixed-width fields and `bfd_vma` means width assumptions must stay consistent across host/target combinations.
  - `bfd_mach_o_load_command` stores only selected command payloads; some command families have reduced internal models.
  - `bfd_mach_o_build_version_command` tracks header fields but not an explicit tool-array payload, so support is incomplete at this layer.
- Study notes:
  - `used_by_bfd` on `asection` holds `bfd_mach_o_section`; many code paths depend on that invariant.
  - The backend hook signatures explain where CPU-specific Mach-O support diverges from the generic layer.
  - `mach_o_data_struct` is the main object to follow while reading `mach-o.c`.
