# Research: sources/binutils-gdb/bfd/elf32-cris.c

Source group: `group-000103-558f41792f09`
Grouped report: `Docs/researches/groups/group-000103-558f41792f09_research.md`

## `sources/binutils-gdb/bfd/elf32-cris.c`

Purpose: BFD ELF backend for 32-bit CRIS, covering relocation semantics, dynamic linking/PLT/GOT/TLS handling, Linux core-note parsing, CRIS-specific ELF flags, and target-vector registration for both normal and underscore-prefixed symbol variants.

Important symbols/configuration:
- `cris_elf_howto_table` defines all CRIS relocations, including absolute/PC-relative, GOT/PLT, copy/glob-dat/jump-slot/relative, GNU vtable relocs, and TLS forms. `cris_elf_pcrel_reloc` and `cris_final_link_relocate` encode CRIS-specific PC-relative semantics: offsets are relative to the address after the reloc, with extra adjustments for some forms.
- `cris_reloc_map`, `cris_reloc_type_lookup`, `cris_reloc_name_lookup`, `cris_info_to_howto_rela` map BFD relocation codes and ELF `r_info` values into `howto` descriptors.
- Dynamic-link data structures extend generic ELF link state: `elf_cris_link_hash_entry` tracks copied PC-relative relocs, GOTPLT vs regular GOT usage, and TLS GOT usage counts; `elf_cris_link_hash_table` adds `next_gotplt_entry` and `dtpmod_refcount`.
- Static PLT templates (`elf_cris_plt0_entry*`, `elf_cris_plt_entry*`, PIC variants) hardcode machine instruction bytes for CRIS and CRISv32; `PLT_ENTRY_SIZE` differs between variants.
- ELF/private flags logic is CRIS-specific: `EF_CRIS_UNDERSCORE` and `EF_CRIS_VARIANT_*` are interpreted by `cris_elf_object_p`, `cris_elf_final_write_processing`, `cris_elf_set_mach_from_flags`, and merge/copy hooks.

Dependencies and integration role:
- Built on generic BFD/ELF infrastructure: `bfd_elf_generic_reloc`, `_bfd_final_link_relocate`, `RELOC_FOR_GLOBAL_SYMBOL`, `_bfd_elf_create_got_section`, `_bfd_elf_make_dynamic_reloc_section`, ELF hash table helpers, and `elf32-target.h`.
- Integrates with linker passes through hooks such as `elf_backend_check_relocs`, `elf_backend_relocate_section`, `elf_backend_adjust_dynamic_symbol`, `elf_backend_finish_dynamic_symbol`, `elf_backend_finish_dynamic_sections`, `elf_backend_late_size_sections`, and `elf_backend_hide_symbol`.
- Core dump support is wired via `cris_elf_grok_prstatus`/`cris_elf_grok_psinfo`, with differing note sizes/layouts for CRIS vs CRISv32.
- Registers two target vectors: `elf32-cris` with no leading underscore and `elf32-us-cris` with `_`.

Risks:
- Large amount of stateful GOT/PLT/TLS bookkeeping; several code paths use low bits in offsets as implicit flags, which is compact but error-prone.
- Many invariants are enforced with `BFD_ASSERT`; malformed or cross-variant inputs may fail late or through internal-error-style paths.
- TLS handling explicitly rejects some PIC/shared-object cases and assumes compiler/linker script discipline; incorrect inputs produce hard errors.
- PLT/GOT merging is subtle: symbol visibility, `-Bsymbolic`, executable vs DSO, and GOTPLT folding all affect relocation emission and section sizing.
- Some comments note FIXME gaps around cross-format linking, synthetic PLT symbols, literal constants, and imperfect diagnostics.

Study notes:
- Read this file as a pipeline: relocation descriptors -> `check_relocs` sizing/accounting -> `adjust_dynamic_symbol` decisions -> `relocate_section` application/output relocs -> `finish_dynamic_*` content emission.
- The most CRIS-specific logic is PC-relative adjustment, PLT stub byte layouts, and the interaction between regular GOT, GOTPLT, and TLS entries.
- `elf_cris_got_elt_size` and the `LGOT_*` macros are key to understanding how local/global TLS GOT layouts are multiplexed through generic ELF GOT machinery.
