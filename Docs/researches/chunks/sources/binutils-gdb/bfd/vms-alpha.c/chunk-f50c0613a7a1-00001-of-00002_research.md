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
