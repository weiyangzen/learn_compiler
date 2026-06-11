# Research: sources/binutils-gdb/binutils/objcopy.c

Source group: `group-000159-9023d7e064f3`
Grouped report: `Docs/researches/groups/group-000159-9023d7e064f3_research.md`

## `sources/binutils-gdb/binutils/objcopy.c`

- Purpose: main implementation of GNU `objcopy` and `strip`. It parses CLI options, opens inputs via BFD, decides whether the input is an object/core/archive/unknown blob, and drives section/symbol/header rewriting into a new output file or archive.

- Important symbols and state:
  - Global mode/state flags drive nearly all behavior: `strip_symbols`, `discard_locals`, `merge_notes`, `strip_section_headers`, `preserve_dates`, `deterministic`, `verbose`, `extract_symbol`, `weaken`, `wildcard`, `localize_hidden`, `change_leading_char`, `remove_leading_char`, PE tuning globals (`pe_*`), and debug compression/common-symbol controls (`do_debug_sections`, `do_elf_stt_common`).
  - Section policy is encoded in `struct section_list` plus `change_sections`; context bits represent remove/copy/keep/VMA/LMA/flags/alignment/reloc-removal actions. `find_section_list()` is the central matcher and conflict checker.
  - Symbol policy is encoded in multiple hash tables: `strip_specific_htab`, `keep_specific_htab`, `localize_specific_htab`, `globalize_specific_htab`, `keepglobal_specific_htab`, `weaken_specific_htab`, and redefine tables. `filter_symbols()` is the main decision engine.
  - Extra content mutations are tracked through linked lists: `add_sections`, `update_sections`, `dump_sections`, `section_rename_list`, and `add_sym_list`.

- CLI/configuration surface:
  - `strip_options[]` and `copy_options[]` define the two command-line personalities.
  - `main()` chooses `strip_main()` vs `copy_main()` based on program name / `is_strip`.
  - `copy_usage()` and `strip_usage()` document the supported transformations, including section renames, symbol localization/globalization/weaken/redefine, PE header tuning, debug compression, interleaving, byte reversal, and note merging.
  - `default_deterministic()` applies archive determinism defaults when `-D/-U` are absent.

- Core transformation pipeline:
  - `copy_file()` opens the input with BFD, classifies it (`bfd_archive`, `bfd_object`, `bfd_core`, plugin-backed object, or unknown), sets compression/common-symbol flags on the input BFD, and dispatches to `copy_archive()`, `copy_object()`, or `copy_unknown_file()`.
  - `copy_object()` is the main workflow:
    1. Validate format/endianness/support constraints.
    2. Copy/adjust file flags, start address, architecture, PE header fields.
    3. Load the symbol table into `isympp`.
    4. Create output sections with `setup_section()`.
    5. Copy private header data via `setup_bfd_headers()`.
    6. Add/update/dump requested sections; optionally create `.gnu_debuglink`.
    7. Precompute gap filling / padding.
    8. Optionally read/convert debug info.
    9. Mark relocation-used symbols with `mark_symbols_used_in_relocations()`.
    10. Filter symbols with `filter_symbols()`, then set the output symtab.
    11. Copy relocations via `copy_relocations_in_section()`.
    12. Copy section contents via `copy_section()`.
    13. Write added/updated/merged-note/debuglink contents.
    14. Fill gaps, copy private BFD data, and optionally switch alt machine code.
  - `copy_archive()` reconstructs an archive member-by-member in a temp directory, reusing `copy_object()`/`copy_unknown_object()` for each element.

- Format- and ABI-relevant behavior:
  - Strong dependence on BFD/libiberty/binutils helper APIs: `bfd_*`, ELF helpers (`elf_section_data`, `elf_elfheader`, `elf_group_id`), COFF/PE helpers (`bfd_coff_*`, `pe_data()`), plugin hooks, and debug helpers.
  - ELF-specific logic includes:
    - DWO section detection with `is_dwo_section()`.
    - hidden-symbol localization via `is_hidden_symbol()` / `clear_visibility()`.
    - GNU build attribute note merging in `merge_gnu_build_notes()`.
    - ELF common symbol type conversion via `do_elf_stt_common`.
    - `--strip-section-headers` support only on ELF.
  - COFF/PE-specific logic includes long section name handling, PE image/stack/heap/alignment/subsystem mutation, and `.gnu_debuglink` VMA placement rules for PE.
  - Unknown/non-object inputs can still be byte-copied unchanged.

- Notable implementation details:
  - `parse_flags()` and `parse_symflags()` interpret textual section/symbol flag sets used by rename/add-symbol/set-section-flags options.
  - `handle_remove_section_option()` has a relocation-section special case: removing `.rel*`/`.rela*` also schedules relocation removal for the target section pattern.
  - `setup_section()` may mutate input section flags (`isection->flags &= ~clr`) as an ELF hack to avoid unwanted program-header rewriting when stripping to debug-only/NOBITS outputs.
  - `filter_symbols()` can rename symbols, rewrite leading chars/prefixes, localize/globalize/weaken, insert added symbols before named symbols, and reject impossible cases like redefining LTO slim symbols.
  - `merge_gnu_build_notes()` parses raw note payloads, validates note versions/types/ranges, sorts/merges overlapping attributes, and reconstructs a compacted note section buffer.

- Risks and tricky areas:
  - Heavy global mutable state means option interactions are subtle and non-local.
  - Many transformations are order-sensitive; `copy_object()` relies on a strict sequence (sections before sym filtering, relocs before contents, private BFD copy last).
  - Wildcard/negated matching in section/symbol lists (`fnmatch`, leading `!`) can create surprising precedence.
  - Several code paths mutate input-derived data in place: symbol names, input section flags, and BSF flags.
  - Note merging is complex and format-specific; malformed notes, relocations on note sections, or version mismatches degrade to warnings/errors.
  - Archive handling explicitly refuses thin archives when transformations are involved.
  - Some user-facing error handling is non-fatal to preserve temp-file cleanup, so callers must track `status` carefully.

- Study notes:
  - Read `copy_main()` and `strip_main()` first to understand the option-to-state mapping.
  - Then study `copy_file()` and `copy_object()` as the high-level execution graph.
  - For symbol behavior, focus on `filter_symbols()`, `mark_symbols_used_in_relocations()`, and redefine/hash-table helpers.
  - For section behavior, focus on `find_section_list()`, `setup_section()`, `is_strip_section()`, `copy_relocations_in_section()`, and `copy_section()`.
  - For format-specific behavior, isolate ELF note merging and PE header mutation as the two densest specialization blocks.
