## `sources/binutils-gdb/bfd/elf32-v850.c`
Implements the BFD ELF backend for classic V850 and RH850/V800-family objects. The file covers almost the full target integration surface: relocation descriptors (`v850_elf_howto_table`, `v800_elf_howto_table`), BFD↔ELF relocation mapping, final relocation execution, linker relaxations, target-private ELF notes, special small-data/common sections, object flag/machine handling, and backend hook wiring through `elf32-target.h`.

Important symbols and mechanisms:
- `v850_elf_check_relocs` scans relocations before final link, records C++ GC metadata, and tags symbols for SDA/ZDA/TDA usage via `h->other`; it also rewrites common symbols into `.scommon`, `.zcommon`, `.tcommon`.
- `remember_hi16s_reloc`, `find_remembered_hi16s_reloc`, and `v850_elf_perform_lo16_relocation` implement the paired `HI16_S`/`LO16` fixup logic needed for V850 sign-extension edge cases.
- `v850_elf_perform_relocation` contains the target-specific bitfield encoding for many relocation forms, including split-field encodings and PC-relative branches.
- `v850_elf_final_link_relocate` resolves special register-relative models using linker-defined symbols `__gp`, `__ep`, and `__ctbp`.
- `v850_elf_relax_section` and `v850_elf_relax_delete_bytes` recognize long-call/long-jump instruction templates and shrink them into shorter branches/jumps while updating relocs and symbols.
- Note support (`v850_elf_make_note_section`, `v850_elf_merge_notes`, `v850_elf_print_notes`) manages `.note.renesas`-style ABI metadata such as alignment, double size, FPU, SIMD, cache, and MMU requirements.
- Backend hooks at the bottom create two targets from one implementation: `elf32-v850` and `elf32-v850-rh850`.

Dependencies and integration role:
- Depends heavily on generic ELF/BFD helpers (`RELOC_FOR_GLOBAL_SYMBOL`, `_bfd_final_link_relocate`, `_bfd_elf_*`, `bfd_elf_gc_record_*`).
- Uses architecture constants from `elf/v850.h` and public note helpers declared in `elf32-v850.h`.
- Acts as the architecture-specific policy layer between assembler-emitted relocs/sections and the generic ELF linker.

Risks and study notes:
- The file explicitly warns about 8/16/32-bit host-type assumptions; portability and overflow reasoning are fragile.
- Relocation tables are manually order-sensitive; comments state enum values must match array indices.
- Relaxation logic pattern-matches raw opcodes and reloc offsets, so assembler/backend drift can silently break shrink transforms.
- The small-data-region validation stored in `h->other` is easy to miss but important: symbols may not legally occupy multiple SDA/ZDA/TDA regions.
- For RH850 study, focus on the second target instantiation and `v800_elf_howto_table`; it reuses much of the V850 machinery but shifts relocation numbering and architecture flag semantics.

## `sources/binutils-gdb/bfd/elf32-v850.h`
Small public header exposing V850-specific note-section helpers to the rest of BFD/linker code.

Important symbols:
- `v850_elf_create_sections(struct bfd_link_info *)`: ensures required V850 note sections exist early in the link.
- `v850_elf_set_note(bfd *, unsigned int, unsigned int)`: sets one ABI note value in the note section.

Dependencies and integration role:
- Couples non-backend code to the private note/ABI machinery implemented in `elf32-v850.c`.
- Uses BFD types only; no local constants are defined here.

Risks and study notes:
- This header is intentionally minimal, so all semantics live in the `.c` file.
- The API is narrow but ABI-significant: callers can influence emitted RH850/V850 note metadata without touching ELF headers directly.

## `sources/binutils-gdb/bfd/elf32-vax.c`
Implements the 32-bit ELF backend for VAX, with strong emphasis on dynamic linking. It defines relocation tables, VAX-specific linker hash extensions, GOT/PLT allocation, dynamic relocation emission, copy reloc support, and final `.plt`/`.got` materialization.

Important symbols and mechanisms:
- `howto_table`, `reloc_map`, `rtype_to_howto`, `reloc_type_lookup`, `reloc_name_lookup` define relocation metadata and BFD mapping.
- `struct elf_vax_link_hash_entry` extends the generic ELF hash entry with `pcrel_relocs_copied` and `got_addend`.
- `elf_vax_check_relocs` decides whether references need GOT, PLT, copied dynamic relocs, or GC metadata for GNU vtable relocs.
- `elf_vax_adjust_dynamic_symbol` chooses between PLT entries, direct resolution, or `.dynbss`/copy-reloc allocation for imported data.
- `elf_vax_early_size_sections` / `elf_vax_late_size_sections` size and optionally discard dynamic sections depending on static vs dynamic/shared link mode.
- `elf_vax_relocate_section` handles final relocation, including indirect GOT/PLT rewrites and emission of runtime relocations into `.rela.*`.
- `elf_vax_finish_dynamic_symbol` and `elf_vax_finish_dynamic_sections` write actual PLT/GOT entries and dynamic tags.

Dependencies and integration role:
- Depends on generic ELF dynamic-link infrastructure (`_bfd_elf_create_got_section`, `_bfd_elf_add_dynamic_tags`, `_bfd_final_link_relocate`, linker-created sections like `.got`, `.plt`, `.rela.*`).
- Uses `elf/vax.h` for relocation and flag constants.
- Serves as the VAX target’s bridge between static reloc semantics and SVR4-style dynamic loader contracts.

Risks and study notes:
- Shared/static/-Bsymbolic paths diverge heavily; correctness depends on refcount bookkeeping (`got.refcount`, `plt.refcount`) and later section sizing passes.
- VAX PC-relative relocations are unusual: the code manually subtracts relocation size because the ISA defines PC-relative offsets from the end of the relocated field.
- GOT addend mismatches only warn, so mixed objects may proceed with potentially surprising semantics.
- Many decisions are name-based (`.plt`, `.rela.plt`, `.dynbss`), which is conventional in BFD but brittle if section conventions change.

## `sources/binutils-gdb/bfd/elf32-visium.c`
Implements a relatively small 32-bit ELF backend for Visium. Core responsibilities are relocation description, parity-aware instruction relocations, GC support for GNU vtable relocs, and private-flag/ABI merging.

Important symbols and mechanisms:
- `visium_elf_howto_table` defines absolute, PC-relative, split high/low/immediate relocations; several instruction relocs use `visium_elf_howto_parity_reloc`.
- `visium_parity_bit` computes the instruction parity bit over the lower 31 bits.
- `visium_elf_howto_parity_reloc` is the custom reloc path used when the generic howto engine is bypassed; it performs relocation and rewrites instruction parity.
- `visium_elf_relocate_section` uses `_bfd_final_link_relocate` for normal final links, then recomputes parity for instruction relocations.
- `visium_elf_merge_private_bfd_data` validates tune flags in `e_flags` and reports mismatches for `gr6`, `mcm`, and `mcm24`.
- `visium_elf_init_file_header` sets `EI_ABIVERSION = 1`.

Dependencies and integration role:
- Relies on `elf/visium.h` for relocation IDs and flag bits.
- Uses generic ELF GC helpers for GNU vtable metadata.
- Integrates via standard BFD backend hooks, without dynamic linker machinery.

Risks and study notes:
- Instruction parity is architecturally significant; any new relocation path must remember to recompute bit 31 or emitted code becomes invalid.
- The special reloc function exists mainly for cross-format output (`--oformat srec`); final ELF linking uses generic relocation plus a parity post-pass.
- Flag merging warns but does not reconcile incompatible tuning modes; mixed-architecture inputs can still continue after diagnostics.

## `sources/binutils-gdb/bfd/elf32-wasm32.c`
Minimal 32-bit ELF backend for WebAssembly. It currently defines only two relocations and wires them into the generic ELF backend.

Important symbols:
- `elf32_wasm32_howto_table` contains `R_WASM32_NONE` and `R_WASM32_32`.
- `elf32_wasm32_reloc_type_lookup`, `elf32_wasm32_reloc_name_lookup`, `elf32_wasm32_rtype_to_howto`, and `elf32_wasm32_info_to_howto_rela` provide lookup/translation.
- Backend configuration sets `ELF_ARCH = bfd_arch_wasm32`, `EM_WEBASSEMBLY`, RELA mode, GC enabled, and declares GOT/PLT support flags mainly for generic ELF testing paths.

Dependencies and integration role:
- Depends on `elf/wasm32.h` and generic ELF relocation plumbing.
- No custom relocation executor, section policy, or dynamic-link implementation appears in this file.

Risks and study notes:
- This is intentionally skeletal; unsupported relocations fail via `bfd_error_bad_value`.
- Comments indicate paging/dynamic-relro settings are partly placeholder/testing-oriented rather than a full wasm ELF runtime model.
- Good file to study for the smallest viable `elf32-target.h` backend.

## `sources/binutils-gdb/bfd/elf32-xgate.c`
Implements the XGATE ELF backend with REL relocations (`USE_REL 1`), a relocation table, special section definitions, simple symbol tagging, and private-flag printing. Compared with VAX/V850, it is much thinner and delegates most relocation work to generic helpers.

Important symbols and mechanisms:
- `elf_xgate_howto_table` defines the target relocation set, including ordinary absolute/PC-relative forms, immediate-field encodings, page relocation, and GNU vtable/relaxation markers.
- `xgate_reloc_map` maps BFD relocation codes to ELF relocation IDs.
- `xgate_info_to_howto_rel` is the REL-mode howto translator.
- `elf32_xgate_special_sections` declares target-recognized sections like `.eeprom`, `.page0`, `.softregs`, and `.vectors`.
- `elf32_xgate_backend_symbol_processing` marks symbols with `st_target_internal = 1`.
- `xgate_elf_ignore_reloc` absorbs relaxation-only relocs (`R_XGATE_RL_JUMP`, `R_XGATE_RL_GROUP`).
- `_bfd_xgate_elf_print_private_bfd_data` decodes ABI and CPU information from `e_flags`.

Dependencies and integration role:
- Depends on `elf/xgate.h` and `opcode/xgate.h` for relocation and ISA details.
- Integrates mostly through generic ELF relocation handling provided by `elf32-target.h`; this file mainly supplies metadata and a few hooks.

Risks and study notes:
- `xgate_elf_special_reloc` just `abort()`s, so any live path to `R_XGATE_GPAGE` special handling is a hard failure.
- Several relocation names/comments suggest packed immediate-field encodings rather than whole-word writes; correctness depends on assembler and generic relocation engine agreeing on field layout.
- The backend does not show custom final relocation logic, so unsupported corner cases likely must be handled elsewhere or are currently unimplemented.
