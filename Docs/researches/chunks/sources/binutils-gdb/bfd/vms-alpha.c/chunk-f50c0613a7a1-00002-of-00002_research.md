## `sources/binutils-gdb/bfd/vms-alpha.c`

This chunk covers the Alpha/VMS BFD backend’s late link/write path plus target-vector wiring. It shows how the backend synthesizes linker-created sections, lazily materializes section contents from VMS records, initializes per-BFD/per-section state, and exposes the backend through `alpha_vms_vec`.

- Purpose:
  - Finalize Alpha/VMS output during linking by creating `$FIXUP$` and optionally `$DMT$`, loading input section contents, applying link orders, computing fixups, and emitting DMT records.
  - Provide BFD hooks for section reads/writes, object creation, cleanup, symbol display/classification, and target registration.

- Important symbols and configuration:
  - `alpha_vms_build_*` flow in the top block:
    - Creates `$FIXUP$` with `SEC_ALLOC | SEC_LOAD | SEC_HAS_CONTENTS | SEC_LINKER_CREATED`.
    - Aligns `last_addr` to 64 KiB before assigning `fixupsec->vma`.
    - Optionally creates `$DMT$` when `$DST$` exists and is non-empty.
    - Iterates `info->input_bfds`; dynamic inputs go through `alpha_vms_create_eisd_for_shared`, others through `alpha_vms_read_sections_content`.
    - Applies link orders via `_bfd_default_link_order`; reloc/symbol reloc link orders abort here.
    - Builds fixups with `alpha_vms_build_fixups`.
    - Emits DMT in two passes: pass 0 sizes/allocates, pass 1 writes `vms_dmt_header` and `vms_dmt_psect`.
  - `alpha_vms_get_section_contents`:
    - Fast path delegates to `_bfd_generic_get_section_contents` for file-backed or non-content sections.
    - Special path for `filepos == 0` sections: allocates memory for all similar sections, marks them `SEC_IN_MEMORY`, then populates via `alpha_vms_read_sections_content`.
    - Includes explicit overflow/bounds check on `offset + count`.
  - `alpha_vms_mkobject`:
    - Calls `vms_initialize`, allocates `PRIV(recwr.buf)` of `MAX_OUTREC_SIZE`, and sets architecture using `bfd_scan_arch("alpha")`.
  - `vms_close_and_cleanup`:
    - Frees Alpha/VMS private data for object BFDs and, on VMS write builds, converts output to variable-record format after closing.
  - `vms_new_section_hook`:
    - Forces alignment 0, allocates `struct vms_section_data_struct` into `section->used_by_bfd`, then creates the section symbol via `_bfd_generic_new_section_hook`.
  - Symbol helpers:
    - `vms_print_symbol` prints name or full info with section name.
    - `vms_get_symbol_info` maps symbols to `A/C/U/I/T/D/B/?` based on section kind and flags.
    - `vms_bfd_is_local_label_name` treats `$...` as compiler-generated local labels.
  - `_bfd_vms_set_section_contents`:
    - Allocates `section->contents` and copies only on first write; no visible handling for subsequent writes.
  - `alpha_vms_set_arch_mach`:
    - Accepts only `bfd_arch_alpha` or `bfd_arch_unknown`.
  - `bfd_vms_set_section_flags` / `bfd_vms_get_data`:
    - Small backend-private accessors.
  - `alpha_vms_vec`:
    - Registers target name `vms-alpha`, little-endian data/header order, object/section capability flags, format probes, writers, and mostly generic BFD jump-table hooks with VMS/Alpha-specific overrides.

- Dependencies and integration role:
  - Heavy dependence on generic BFD services: allocation (`bfd_alloc`, `bfd_zalloc`), section creation, symbol printing, link-order handling, architecture selection, error reporting, jump-table macros.
  - Relies on Alpha/VMS-specific helpers not shown here, especially `alpha_vms_read_sections_content`, `alpha_vms_build_fixups`, `alpha_vms_create_eisd_for_shared`, `_bfd_vms_find_nearest_line`, and private-data macros like `PRIV`/`PRIV2`.
  - Integrates as the concrete BFD target backend for Alpha/VMS objects and archives through `alpha_vms_vec`.

- Risks and sharp edges visible in this chunk:
  - `_bfd_vms_set_section_contents` appears to ignore writes after the initial allocation/copy, which is risky if callers expect multiple partial writes.
  - Link-order handling aborts on reloc link orders, so unsupported order types fail hard rather than degrade gracefully.
  - Lazy ETIR-backed section loading depends on all zero-`filepos` content sections being allocatable and correctly populated in one pass; partial failures could leave mixed in-memory state.
  - DMT construction trusts section/output offsets and sizes from earlier phases; corruption there would propagate directly into emitted debug metadata.
  - `vms_get_symbol_info` classifies based on broad flags and section type only; ambiguous sections may collapse to coarse types.

- Study notes:
  - This is a backend-registration and lifecycle-management slice, not the parser/relocation logic itself.
  - The most backend-specific behavior here is the treatment of zero-`filepos` sections as synthesized from ETIR/EDBG/ETBT records and the construction of `$FIXUP$`/`$DMT$`.
  - `alpha_vms_vec` is the map for what this backend overrides versus inherits generically; it is the quickest way to locate the rest of the implementation surface.
