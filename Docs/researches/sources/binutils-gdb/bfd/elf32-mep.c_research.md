# Research: sources/binutils-gdb/bfd/elf32-mep.c

Source group: `group-000110-58ee597501a7`
Grouped report: `Docs/researches/groups/group-000110-58ee597501a7_research.md`

## `sources/binutils-gdb/bfd/elf32-mep.c`
- Purpose: ELF32 backend for MeP. It defines the relocation table, implements bitfield-level relocation writes for MeP instruction encodings, manages MeP-specific ELF flags and machine/config identification, and plugs those hooks into the generic ELF target framework.
- Important symbols/configuration: `mep_elf_howto_table` is generated-style data driven by `MEPREL`; `mep_reloc_type_lookup` and `mep_reloc_name_lookup` expose it. `mep_final_link_relocate` is the architecture-specific core and directly patches instruction/data bytes for all supported relocation forms. `config_names`, `core_names`, `elf32_mep_machine`, and `mep_elf_print_private_bfd_data` decode `e_flags`.
- Dependencies: relies on `elf/mep.h` for relocation and flag constants, `bfd_elf_perform_complex_relocation` for `R_RELC`, and generic symbol-resolution/linker callback macros (`RELOC_FOR_GLOBAL_SYMBOL`, `_bfd_elf_rela_local_sym`, overflow/undefined callbacks).
- Integration role: compared with MCore, this backend owns more of the actual relocation application instead of deferring to `_bfd_final_link_relocate`. It also participates in object identification (`mep_elf_object_p`), section flag translation (`SHF_MEP_VLIW` <-> `SEC_MEP_VLIW`), and flag compatibility checks during link.
- Risks: `mep_info`, `warn_tp`, and `warn_sda` are file-scope statics, so behavior depends on global mutable state rather than explicit per-link context. TLS/SDA base resolution depends on linker-visible `__tpbase` and `__sdabase`; missing symbols are reported only after relocation scan. Overflow checks are hand-coded per relocation pattern, so correctness depends on the generated mapping comments staying aligned with the ABI.
- Private flag logic: `mep_elf_merge_private_bfd_data` handles library vs non-library objects, core compatibility, and configuration compatibility, with upgrade rules from generic `mep`/basic variants. This is stricter and more complete than the MCore merge path.
- Study notes: the generated `MEPRELOC:*` blocks are the key to understanding MeP ABI coverage. For control flow, read `mep_elf_relocate_section` together with `mep_final_link_relocate`; for object-format behavior, focus on `e_flags` handling and `SEC_MEP_VLIW` propagation.
