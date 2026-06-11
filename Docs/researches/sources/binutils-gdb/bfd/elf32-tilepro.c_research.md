# Research: sources/binutils-gdb/bfd/elf32-tilepro.c

Source group: `group-000119-bf5db9546ec2`
Grouped report: `Docs/researches/groups/group-000119-bf5db9546ec2_research.md`

## `sources/binutils-gdb/bfd/elf32-tilepro.c`
- Purpose: full 32-bit ELF backend for TILEPro, including relocation definitions, relocation application, GOT/PLT generation, TLS model transitions, dynamic relocation/copy-reloc handling, core-note parsing, section GC support, and target registration.
- Important symbols/config:
  - Large `tilepro_elf_howto_table` and `tilepro_elf_howto_table2` define base relocations plus GNU vtable extensions.
  - `tilepro_reloc_map`, `tilepro_reloc_type_lookup`, `tilepro_reloc_name_lookup`, `tilepro_info_to_howto_rela` provide relocation lookup and ELF->BFD translation.
  - `struct tilepro_elf_link_hash_entry` adds `tls_type` state (`GOT_NORMAL`, `GOT_TLS_GD`, `GOT_TLS_IE`) to each symbol.
  - `_bfd_tilepro_elf_obj_tdata` stores per-object local GOT TLS typing.
  - PLT/GOT constants and literal instruction templates (`tilepro_plt0_entry`, `tilepro_short_plt_entry`, `tilepro_long_plt_entry`) encode ABI-specific lazy-binding stubs.
- Dependencies/integration:
  - Depends on generic BFD/ELF machinery plus `elf/tilepro.h`, `opcode/tilepro.h`, and helper constructors like `create_Imm16_X0`.
  - Registers itself via `elf32-target.h` using backend hook macros for relocation, dynamic linking, GC, NOTE parsing, and program-header count adjustment.
  - Core-note parsing uses `elf32-tilepro.h` layout constants.
- Relocation and TLS role:
  - `tilepro_elf_check_relocs` performs first-pass accounting for GOT/PLT/dynamic relocations and determines TLS access mode requirements.
  - TLS transitions are explicit: `tilepro_elf_tls_transition`, `tilepro_tls_translate_to_le`, and `tilepro_tls_translate_to_ie` rewrite GD/IE references toward LE/IE in executable links when possible.
  - `tilepro_elf_relocate_section` is the main relocation engine. It rewrites instructions for TLS optimizations, materializes GOT/TLS descriptors, emits runtime relocations when necessary, handles PLT indirection, and patches bundle-encoded immediate operands via `reloc_to_create_func`.
- Dynamic linking role:
  - `tilepro_elf_create_got_section`, `tilepro_elf_create_dynamic_sections`, `allocate_dynrelocs`, `tilepro_elf_finish_dynamic_symbol`, and `tilepro_elf_finish_dynamic_sections` allocate/fill `.got`, `.got.plt`, `.plt`, `.rela.*`, `.dynbss`, and `.dynrelro`.
  - `tilepro_plt_entry_build` computes short vs long PLT entries depending on GOT distance, so PLT encoding depends on final layout.
  - `tilepro_finish_dyn` backfills dynamic tags like `DT_PLTGOT`, `DT_JMPREL`, and `DT_PLTRELSZ`.
- GC and ABI/tooling extras:
  - `tilepro_elf_gc_mark_hook` adds implicit `__tls_get_addr` reachability for TLS GD call relocations.
  - `tilepro_additional_program_headers` reserves extra PT_LOAD headers for `.intrpt0`-`.intrpt3` and four padding headers to tolerate custom linker scripts.
  - `tilepro_elf_grok_prstatus` / `tilepro_elf_grok_psinfo` decode core dump notes.
- Risks:
  - TLS handling is intricate and distributed across first-pass accounting, symbol typing, instruction rewriting, GOT initialization, and runtime reloc emission; mismatches can easily produce subtle runtime TLS failures.
  - Bundle relocation uses bit masks and instruction constructors instead of generic `_bfd_final_link_relocate`; operand encoding bugs would be architecture-specific and hard to diagnose.
  - PLT/GOT logic assumes exact layout constraints and uses flag bits in GOT offsets as internal state.
  - Many fallback/error paths rely on BFD invariants or `abort()`, so malformed state is not always gracefully handled.
- Study notes:
  - Best reading order: howto tables and reloc map; TLS typing and transitions; `check_relocs`; GOT/PLT creation/allocation; `relocate_section`; finish-dynamic hooks.
  - This file contains both linker policy and instruction encoding policy; `opcode/tilepro.h` operand constructors are key to understanding nontrivial reloc writes.
