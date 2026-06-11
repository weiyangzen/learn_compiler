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

## `sources/binutils-gdb/bfd/elf32-frv.c`
Purpose: Full 32-bit FRV ELF backend, including both standard ELF and FRV FDPIC variants. This file handles relocations, GOT/PLT/function-descriptor allocation, TLS models and relaxations, ELF flag compatibility, dynamic-section construction, and FRV/Linux core-note decoding.

Important symbols/configuration:
- `elf32_frv_howto_table[]` defines the main relocation ABI, spanning absolute, branch, GP-relative, GOT/GOTOFF, function descriptor, and TLS relocations.
- Separate `reloc_howto_type` objects exist for:
  - GNU vtable metadata (`elf32_frv_vtinherit_howto`, `elf32_frv_vtentry_howto`)
  - REL-form dynamic relocations where `partial_inplace = true` (`elf32_frv_rel_*_howto`).
- FDPIC-specific state lives in `struct frvfdpic_elf_link_hash_table`, with section pointers (`.got`, `.rel.got`, `.rofixup`, `.plt`, `.rel.plt`) and cached allocation summaries.
- `struct frvfdpic_relocs_info` is the key per-symbol+addend accounting object. It records which relocation classes touched a symbol and later stores assigned GOT/PLT/function-descriptor offsets.
- Lookup and decode functions:
  - `frv_reloc_type_lookup()`, `frv_reloc_name_lookup()`
  - `frv_info_to_howto_rela()` for regular RELA objects
  - `frvfdpic_info_to_howto_rel()` for FDPIC REL dynamic relocations
- Handwritten relocation helpers exist for FRV-specific encodings: `elf32_frv_relocate_gprel12()`, `elf32_frv_relocate_gprelu12()`, `elf32_frv_relocate_hi16()`, `elf32_frv_relocate_lo16()`, `elf32_frv_relocate_label24()`, `elf32_frv_relocate_gprelhi()`, `elf32_frv_relocate_gprello()`.

Dependencies/integration role:
- Deeply coupled to generic BFD ELF linker internals: dynamic-symbol recording, section-offset queries, GC/vtable helpers, `.dynamic` tag filling, backend hook macros, and ELF core-note helpers.
- Uses `elf/frv.h` for relocation numbers and `e_flags` bit definitions; `dwarf2.h` for EH encoding constants; `hashtab.h`/`libiberty.h` for the symbol+addend relocation-info table.
- Two backends are emitted by including `elf32-target.h` twice:
  - `frv_elf32_vec` for normal `elf32-frv`
  - `frv_elf32_fdpic_vec` for `elf32-frvfdpic`, with many hook overrides enabled only in the second inclusion.
- `elf32_frv_relocate_section()` is the central final-link path. In FDPIC mode it also:
  - materializes deferred GOT/PLT/function-descriptor/TLS entries,
  - rewrites relocation kinds during TLS relaxation,
  - enforces segment-locality rules,
  - emits dynamic relocations or `.rofixup` records.

Risks:
- FDPIC handling is intricate and stateful: symbol accounting in `check_relocs`, offset assignment in later sizing passes, then instruction rewriting during relocation. Bugs can come from pass ordering rather than local logic.
- The code mutates `rel->r_info` during TLS relaxation (`GETTLSOFF`, `GOTTLSDESC*`, `TLSOFF_RELAX`, etc.); downstream logic depends on those updates remaining consistent.
- Segment checks are central to FDPIC correctness. Many relocations are valid only when source/target/GOT/PLT/TLS land in compatible segments; failures can flip `EF_FRV_PIC` or hard-error.
- Mixed REL/RELA semantics are easy to mishandle. FDPIC uses REL for dynamic relocations only, while input relocation processing still uses internal `Rela` structures.
- Instruction synthesis is raw bit encoding for PLT/lazy PLT/TLS PLT stubs. ISA-field mistakes would be hard to diagnose.
- ELF flag merging (`frv_elf_merge_private_bfd_data()`) has many compatibility rules around CPU, register width, PIC mode, and FDPIC; bad merges fail link-time rather than locally.

Study notes:
- Start with the two big control points: `elf32_frv_check_relocs()` for early accounting and `elf32_frv_relocate_section()` for final application.
- For FDPIC, follow the pipeline:
  1. collect per-symbol relocation usage in `frvfdpic_relocs_info`
  2. size/assign with `_frvfdpic_count_*`, `_frvfdpic_compute_got_alloc_data()`, `_frvfdpic_assign_*`
  3. emit tables/stubs in `_frvfdpic_emit_got_relocs_plt_entries()`
  4. finalize in `elf32_frvfdpic_finish_dynamic_sections()`
- TLS support is a major subsystem here; the relaxation logic in `_frvfdpic_relax_tls_entries()` and the relocation rewriting inside `elf32_frv_relocate_section()` are the most nontrivial parts.
- The file also owns non-relocation target metadata: ELF machine detection (`elf32_frv_machine()`), object validation (`elf32_frv_object_p()`), private `e_flags` printing/merging, `.scommon` placement for small commons, and FRV Linux core dump note parsing.
