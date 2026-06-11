# Research: sources/binutils-gdb/bfd/vms-alpha.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/bfd/vms-alpha.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/bfd/vms-alpha.c/chunk-f50c0613a7a1-00001-of-00002_research.md` |
| 2 | 262144-278280 | `Docs/researches/chunks/sources/binutils-gdb/bfd/vms-alpha.c/chunk-f50c0613a7a1-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-f50c0613a7a1-00001-of-00002`

## `sources/binutils-gdb/bfd/vms-alpha.c`

Partial view of the Alpha/OpenVMS BFD backend. This chunk implements most of the format-specific core for reading, writing, dumping, and linking EVAX object files and images inside binutils `bfd`.

**Purpose**
- Provides the `bfd` target logic for OpenVMS/Alpha object modules and images.
- Translates VMS records (`EMH`, `EGSD`, `ETIR`, `EEOM`, `EIHD`, `EISD`, `EIHS`, DST/DMT debug data) into BFD sections, symbols, relocs, and link-time fixups.
- Emits both object files and executable/shared-image style outputs.
- Supplies symbol/reloc canonicalization, nearest-line support, private dump formatting, and linker integration hooks.

**Important symbols / state**
- `struct vms_private_data_struct`: central per-BFD state. Holds raw record buffers, header/EOM data, section and symbol tables, ETIR evaluation stack, debug module cache, DST relocation-base slots, shared-library metadata, EISD lists, and file layout position.
- `struct vms_section_data_struct`: per-section VMS metadata (`eisd`, flag adjustments, reloc capacity).
- `struct vms_symbol_entry`: backend-native symbol model used before conversion to `asymbol`.
- `struct module`, `fileinfo`, `srecinfo`, `lineinfo`, `funcinfo`: minimal DST/DMT debug model for nearest-line lookup.
- `struct alpha_vms_link_hash_table` / `alpha_vms_link_hash_entry`: linker-side extension storing original VMS symbols, shared-library fixup vectors, fixup section, and base address.
- `alpha_howto_table[]`: relocation definitions mapping Alpha/VMS relocation types into BFD howto records.
- Section flag tables:
  - `evax_section_flags[]`
  - helpers `vms_secflag_by_name`, `vms_esecflag_by_name`
- Record parsing/writing helpers:
  - `_bfd_vms_slurp_*`, `_bfd_vms_write_*`
  - `image_write_*`
  - ETIR stack helpers `_bfd_vms_push` / `_bfd_vms_pop`

**Dependencies visible in this chunk**
- BFD core APIs: section creation, symbol creation, link hash, relocation lookup, allocation, I/O, error handling.
- VMS layout headers under `vms/*.h` for on-disk record structures and constants.
- Shared utilities from `vms/internal.h` and related VMS helpers such as counted-string extraction and output record builders.
- Uses many BFD flags/integration points: `SEC_*`, `BSF_*`, `HAS_SYMS`, `HAS_DEBUG`, `EXEC_P`, `DYNAMIC`, `bfd_link_info`, archive map handling, final-link callbacks.

**Integration role**
- **Format detection**: `alpha_vms_object_p` distinguishes VMS images from record-based object modules, handles Unix-transferred “foreign” object records, initializes target arch to Alpha.
- **Image/object readers**:
  - Image path: `_bfd_vms_slurp_eihd`, `_bfd_vms_slurp_eisd`, `_bfd_vms_slurp_eihs`
  - Object path: `_bfd_vms_get_object_record`, `_bfd_vms_slurp_ehdr`, `_bfd_vms_slurp_egsd`, `_bfd_vms_slurp_etir`, `_bfd_vms_slurp_eeom`
- **Section/content materialization**:
  - ETIR interpreter writes bytes into section buffers and records relocation/fixup intent.
  - `alpha_vms_read_sections_content` replays ETIR/EDBG/ETBT during linking.
- **Writers**:
  - Object emission via `_bfd_vms_write_ehdr`, `_bfd_vms_write_egsd`, `_bfd_vms_write_etir`, `_bfd_vms_write_eeom`
  - Image emission via `alpha_vms_write_exec`, including EIHD/EIHA/EIHI/EIHS/EISD layout and GST generation
- **Debug support**:
  - DST parsing in `parse_module`
  - module list construction via DMT or in-memory DST
  - nearest-line entrypoint `_bfd_vms_find_nearest_line`
- **Linker hooks**:
  - symbol ingestion for objects and archives
  - VMS-specific link hash table
  - shared-image fixup collection/build (`alpha_vms_add_fixup_*`, `alpha_vms_build_fixups`)
  - final link path starts in `alpha_vms_bfd_final_link` but is truncated in this chunk

**Notable behavior and design**
- ETIR is treated like a small stack machine. Commands push symbolic/immediate values, mutate location state, and store bytes/words/quadwords into output images.
- Object files may appear in two transport forms:
  - native RMS record form
  - “foreign” fixed/Unix-transferred form with embedded length fields
- Debug parsing is intentionally minimal: only enough DST structure is decoded to recover source file, function, and line associations.
- Shared-library fixups are accumulated per input shared image in growable vectors and later serialized into the image activator fixup section.

**Risks / limitations visible here**
- The file header TODO already lists major gaps: PIC, shared image generation pieces, relocation optimizations, 64-bit sections, entry point handling, protected sections, etc.
- Many ETIR commands are explicitly unsupported or unimplemented and fail hard.
- Several paths still use `abort()` for “should not happen” states; malformed or unexpected-but-valid inputs could crash instead of reporting a recoverable BFD error.
- Some relocation support is incomplete:
  - `alpha_vms_add_fixup_lr` returns `false`
  - `alpha_vms_add_lw_reloc` and `alpha_vms_add_qw_reloc` are stubs
- Shared-image and conditional-store relocation handling is only partially realized.
- Debug parsing is lossy/minimal and only targets nearest-line needs, not full symbolic fidelity.
- The code has many historical PR-driven bounds checks, which suggests this parser has been security-sensitive and frequently hardened against malformed inputs.

**Study notes**
- Best way to read this file is by pipeline:
  1. format detection (`alpha_vms_object_p`)
  2. object/image record slurping
  3. ETIR execution model
  4. symbol/reloc canonicalization
  5. object/image emission
  6. linker integration and fixup generation
- Key mental model: VMS object records are not ELF-like tables; they are command streams plus record descriptors.
- For relocation understanding, track:
  - ETIR command sequences emitted by `_bfd_vms_write_etir`
  - reverse decoding in `alpha_vms_slurp_relocs`
  - mapping through `alpha_howto_table[]`
- For debug understanding, pair:
  - `build_module_list`
  - `parse_module`
  - `module_find_nearest_line`
- This chunk ends mid-`alpha_vms_bfd_final_link`, so final output layout/fixup integration continues beyond the visible text.

### Chunk 2: `chunk-f50c0613a7a1-00002-of-00002`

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
