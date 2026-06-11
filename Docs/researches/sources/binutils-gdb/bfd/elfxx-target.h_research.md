# Research: sources/binutils-gdb/bfd/elfxx-target.h

Source group: `group-000136-5b75a6b6d2c5`
Grouped report: `Docs/researches/groups/group-000136-5b75a6b6d2c5_research.md`

## `sources/binutils-gdb/bfd/elfxx-target.h`
Purpose: generic macro/template header that materializes an ELF `bfd_target` definition and `elf_backend_data` table for a specific backend. It provides defaults for nearly every ELF backend hook and emits big-endian and/or little-endian target descriptors based on preprocessor configuration.

Important symbols and configuration:
- Large set of `#ifndef` defaults for `bfd_elfNN_*` operations and `elf_backend_*` hooks. Backends override selectively before including this template.
- Link-mode switch:
  - If `elf_backend_relocate_section` is defined, the target uses full ELF linker infrastructure (`_bfd_elf_link_hash_table_create`, `bfd_elf_link_add_symbols`, `_bfd_elf_final_link`, `TARGET_MERGE_SECTIONS true`).
  - Otherwise it falls back to generic linker support.
- ELF policy defaults:
  - GOT/PLT behavior (`elf_backend_want_got_plt`, `elf_backend_plt_readonly`, `elf_backend_want_plt_sym`, `elf_backend_plt_alignment`, etc.).
  - Dynamic relocation form (`elf_backend_may_use_rel_p`, `elf_backend_may_use_rela_p`, `elf_backend_rela_plts_and_copies_p`).
  - GC, object attributes, GNU properties, TLS alignment, stack alignment, execstack default, mmap use.
- `static const struct elf_backend_data elfNN_bed`: assembled backend vtable/config blob passed through `bfd_target.backend_data`.
- `TARGET_BIG_SYM` / `TARGET_LITTLE_SYM`: fully instantiated `bfd_target` objects for big-/little-endian ELF targets, wiring byte-swap routines, jump tables, format probes, and `elfNN_bed`.

Dependencies:
- Depends on the includer predefining architecture-specific macros such as `ELF_ARCH`, `ELF_MACHINE_CODE`, `ELF_MAXPAGESIZE`, target names/symbols, and any backend overrides.
- Relies on wide BFD ELF internals: `_bfd_elf_*`, `bfd_elf_*`, jump-table macros, `struct elf_backend_data`, `struct bfd_target`.

Integration role:
- This is the generic scaffolding that turns backend-specific hook functions into concrete BFD targets. SPARC code such as `elfxx-sparc.c` supplies overrides and hook implementations; this template publishes them through the standard `bfd_target` interface used everywhere else in BFD.
- It is the main indirection layer between architecture backend code and the rest of the linker/object-file framework.

Risks and study notes:
- Behavior is highly macro-driven; understanding a concrete target requires knowing which defaults were overridden before inclusion.
- Duplicate/overlapping defaults can hide backend omissions: if a SPARC hook is not defined, generic behavior may silently apply.
- Best studied by tracing from a concrete target include site: identify macro overrides first, then read `elfNN_bed` and the generated `TARGET_*_SYM` objects to see what the backend actually exposes.
