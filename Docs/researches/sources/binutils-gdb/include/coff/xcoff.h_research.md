# Research: sources/binutils-gdb/include/coff/xcoff.h

Source group: `group-000479-709279ccb789`
Grouped report: `Docs/researches/groups/group-000479-709279ccb789_research.md`

## `sources/binutils-gdb/include/coff/xcoff.h`
- Purpose: internal BFD/XCOFF format header defining XCOFF-specific COFF flags, section names/types, relocation numbers, loader-section records, linker hash state, runtime-init records, and archive wire formats.
- Important symbols/configuration: `F_*` file flags, `STYP_*`/`SSUBTYP_*` section kinds, `RS6K_AOUTHDR_*` magic/aux-header flags, `R_*` relocation codes, storage classes like `XMC_*`, loader structs `internal_ldhdr`/`internal_ldsym`/`internal_ldrel`, linker state `xcoff_link_hash_entry`, loader build context `xcoff_loader_info`, archive magic/constants and `xcoff_ar_*` structs.
- Dependencies: relies on BFD/COFF types and macros such as `bfd_vma`, `bfd_size_type`, `asection`, `bfd`, `bfd_link_hash_entry`, `SYMNMLEN`, `C_EXT`, `C_AIX_WEAKEXT`, `areltdata`, `bfd_ardata`.
- Integration role: shared ABI contract for BFD backends, XCOFF linkers/loaders, archive readers, and relocation handlers; comments explicitly tie relocation numbers to `xcoff[64]_ppc_relocate_section`.
- Risks: many layout-sensitive structs represent on-disk formats; `size_t` usage in loader structs means host-size assumptions matter in serializers; macros like `xcoff_big_format_p` depend on archive metadata initialization; flag spaces mix 32/64-bit semantics and import/export/link-time state.
- Study notes: track three domains separately: object sections/relocs, `.loader` metadata, and XCOFF archive format. The linker hash entry is the highest-value structure for understanding how symbol, TOC, descriptor, and loader-symbol state are threaded through linking.
