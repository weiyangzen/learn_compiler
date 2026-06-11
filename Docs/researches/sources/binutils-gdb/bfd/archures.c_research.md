# Research: sources/binutils-gdb/bfd/archures.c

Source group: `group-000086-553b15fbc213`
Grouped report: `Docs/researches/groups/group-000086-553b15fbc213_research.md`

## `sources/binutils-gdb/bfd/archures.c`
- Purpose: central registry and utility layer for BFD architecture descriptors (`bfd_arch_info_type`), architecture lookup, compatibility checks, and parsing of architecture names.
- Important symbols/configuration:
  - Large documented `enum bfd_architecture` and many `bfd_mach_*` constants define the ABI-visible architecture/machine taxonomy.
  - `bfd_arch_info_type` documents the per-architecture contract: word/address/byte sizes, names, compatibility/scan hooks, fill hook, linked variants, and relocation-disassembly hint.
  - `bfd_archures_list[]`: compile-time registry of architecture roots, optionally filtered by `SELECT_ARCHITECTURES`.
  - Core APIs: `bfd_scan_arch`, `bfd_arch_list`, `bfd_lookup_arch`, `bfd_default_set_arch_mach`, `bfd_arch_get_compatible`, `bfd_octets_per_byte`.
  - Defaults: `bfd_default_arch_struct`, `bfd_default_compatible`, `bfd_default_scan`, `bfd_arch_default_fill`.
- Dependencies:
  - Extern references to per-architecture descriptors provided by many other backend files.
  - Uses generic BFD allocation/error routines and section/target metadata from `bfd.h`/`libbfd.h`.
- Integration role:
  - This is the shared architecture vocabulary for the entire library: object readers/writers set `abfd->arch_info`, linkers query compatibility, UIs print names, and config parsing maps strings to concrete machine descriptors.
  - The file is also part of public API surface via functions and documented enum/constants.
- Risks:
  - `bfd_archures_list[]` ordering matters because default variants are expected to lead each architecture chain.
  - `bfd_default_scan` carries legacy compatibility parsing with hard-coded numeric aliases; extending it carelessly could create ambiguous matches.
  - `bfd_arch_get_compatible` has special acceptance rules for unknown/plugin/binary targets, which can affect linker permissiveness.
- Study notes:
  - Separate the concerns: registry traversal, name parsing, compatibility, and byte-width helpers.
  - The long enum/comment block is not just documentation; it defines stable identifiers many back ends and tools depend on.
