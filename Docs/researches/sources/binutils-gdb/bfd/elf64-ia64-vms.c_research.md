# Research: sources/binutils-gdb/bfd/elf64-ia64-vms.c

Source group: `group-000124-8cc29ea920ab`
Grouped report: `Docs/researches/groups/group-000124-8cc29ea920ab_research.md`

## `sources/binutils-gdb/bfd/elf64-ia64-vms.c`

Purpose: IA-64 OpenVMS backend for BFD/ELF. This file combines object-file recognition, linker backend hooks, relaxation, dynamic section synthesis, VMS-specific fixup/note generation, archive handling, and final write behavior for the `elf64-ia64-vms` target.

Important symbols and configuration:
- Core per-symbol/per-link state:
  - `elf64_ia64_dyn_sym_info` tracks addend-specific linker-created artifacts: GOT, FPTR, PLTOFF, PLT/FULL_PLT offsets, relocation counts, and `want_*`/`*_done` flags.
  - `elf64_ia64_local_hash_entry` and `elf64_ia64_link_hash_entry` attach arrays of `dyn_sym_info` to local/global symbols.
  - `elf64_ia64_link_hash_table` extends the ELF link hash table with VMS/IA-64 sections (`.opd`, `.fixups`, `.transfer`, `.vms.note`, `.plt`, `.got`, PLTOFF) plus GP-range tracking for short data.
  - `elf64_ia64_vms_obj_tdata` stores VMS image metadata (`ident`, per-input `fixups_off`, `needed_count`).
- Backend hooks are wired at the bottom via `#define` overrides for BFD ELF target generation, including relocation, section typing, dynamic section creation, final link, archive ops, and VMS object handling.
- Hard-coded ABI/layout constants:
  - `PLT_FULL_ENTRY_SIZE`, `plt_full_entry`, `oor_brl` encode IA-64 branch/PLT trampoline templates.
  - `NOTE_NAME "IPF/VMS"` and note constructors encode VMS image notes.
  - ELF target config sets `EM_IA_64`, OpenVMS OSABI, 64-bit class, 512-byte final max page size override, RELA usage, no GOT/PLT coupling, VMS archive functions.

Dependencies:
- Heavy use of BFD/ELF internals: `bfd.h`, `libbfd.h`, `elf-bfd.h`, `elfxx-ia64.h`, `elf/ia64.h`, `vms.h`, `objalloc.h`, `hashtab.h`.
- Relies on IA-64 helper routines/macros from elsewhere: `ia64_elf_lookup_howto`, `ia64_elf_install_value`, `ia64_elf_relax_br`, `ia64_elf_relax_brl`, `ia64_elf_relax_ldxmov`.
- VMS-specific support comes from `_bfd_vms_lib_*`, VMS note/fixup structs, `vms_get_module_name`, `vms_get_time`.
- Integration assumes generic ELF linker flows such as `_bfd_elf_final_link`, `_bfd_elf_link_read_relocs`, `elf_link_hash_traverse`, dynamic-entry helpers, and program-header lookup.

Integration role:
- Object read path:
  - `elf64_vms_section_from_shdr`, `elf64_vms_object_p`, `elf64_ia64_object_p` classify VMS/IA-64 section types and synthesize missing loadable sections or fake groups for `.gnu.linkonce.t.*` plus unwind companions.
  - `elf64_ia64_section_flags`, `elf64_ia64_fake_sections`, `elf64_vms_section_processing`, `elf64_vms_final_write_processing` translate between ELF/VMS section encodings and BFD flags/types.
- Link-time planning:
  - `elf64_vms_link_add_object_symbols` and archive variant import symbol definitions, recognize shared-library inputs, create dynamic sections early when needed, and invoke relocation scanning.
  - `elf64_ia64_check_relocs` is the main prepass that classifies relocations into required linker artifacts (`NEED_GOT`, `NEED_FPTR`, `NEED_FULL_PLT`, `NEED_DYNREL`, etc.), creates/sorts `dyn_sym_info`, and counts fixups/relocations.
  - `elf64_ia64_late_size_sections` allocates final offsets/sizes for GOT/FPTR/PLTOFF/PLT/fixups and populates `.dynamic`, `.vmsdynstr`, `.vms.note`.
- Relocation and relaxation:
  - `elf64_ia64_relax_section` performs two-pass IA-64 relaxation: pass 0 for branch growth/trampolines, pass 1 for `brl -> br`, `LTOFF22X -> GPREL22`, and `LDXMOV` relaxation.
  - `elf64_ia64_choose_gp` computes `__gp` from short-data and whole-image ranges; `elf64_ia64_update_short_info` feeds its range tracking.
  - `elf64_ia64_relocate_section` applies final relocations, synthesizes GOT/FPTR/PLTOFF contents, emits VMS fixups, handles PC-relative/segment-relative/section-relative forms, and rejects unsupported TLS-style relocs.
- Dynamic/VMS output finalization:
  - `elf64_ia64_finish_dynamic_symbol` emits PLT/PLTOFF data and VMS `FIXFD`.
  - `elf64_ia64_finish_dynamic_sections` patches `.dynamic` entries with final segment/offset data and writes `.transfer`.
  - `elf64_vms_write_shdrs_and_ehdr` writes the extended VMS ELF header field `needed_count`.
  - `elf64_vms_close_and_cleanup` enforces 8-byte file padding.

Risks and tricky areas:
- Many VMS/TLS/dynamic paths are incomplete or intentionally unsupported: several cases `abort()` (`TPREL*`, `DTPREL*`, some dynamic PCREL/IPLT/PLTOFF PIC paths). This backend is not robust for unimplemented relocation families.
- `get_dyn_sym_info` is performance-sensitive and nontrivial: mixed append/sort/deduplicate logic plus addend-based identity. Bugs here would corrupt GOT/PLT/fixup allocation globally.
- Relaxation mutates reloc arrays and section contents in place across passes; correctness depends on `skip_relax_pass_*`, GP recomputation assumptions, and exact trampoline range math.
- GP selection is central and fragile: short-data overflow or wrong coverage yields hard failures. Relaxation comments note GP may become stale after code growth.
- VMS fixup emission is scattered (`allocate_dynrel_entries`, `set_got_entry`, `relocate_section`, `finish_dynamic_symbol`) and uses per-shared-library `fixups_off` as both size accumulator and later offset base.
- The file mixes generic IA-64 ELF behavior and VMS overrides in one compilation unit, increasing maintenance risk from duplicated assumptions or macro override order.

Study notes:
- Best reading order:
  1. Data structures and “THE RULES” comment at top.
  2. `elf64_ia64_check_relocs` to understand requested linker artifacts per relocation.
  3. `elf64_ia64_late_size_sections` plus allocation helpers to see offset assignment.
  4. `set_got_entry` / `set_fptr_entry` / `set_pltoff_entry` and `elf64_ia64_relocate_section` for actual relocation materialization.
  5. `elf64_ia64_relax_section` and `elf64_ia64_choose_gp` for IA-64-specific codegen/layout behavior.
  6. VMS-specific finalization: notes, fixups, `.dynamic`, `.transfer`, archive hooks.
- Key mental model: relocations do not map 1:1 to output entries; they first mark per-symbol/addend desires in `dyn_sym_info`, then later passes allocate concrete section offsets and finally materialize contents/fixups.
- The backend treats VMS dynamic linking differently from standard ELF by favoring VMS image fixups (`R_IA64_VMS_FIX32/FIX64/FIXFD`) and custom dynamic tags/notes instead of normal RELA-heavy flows.
