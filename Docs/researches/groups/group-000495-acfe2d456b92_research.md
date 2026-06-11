## `sources/binutils-gdb/ld/ldcref.c`
- Purpose: maintains the linker cross-reference table used both for `--cref` style reporting (`output_cref`) and linker-script `NOCROSSREFS` / `NOCROSSREFS_TO` enforcement (`check_nocrossrefs`).
- Important symbols: `struct cref_ref` records per-BFD def/common/undef state; `struct cref_hash_entry` stores one symbol plus linked refs; global `cref_table`, `cref_initialized`, `cref_symcount` track lifetime and sizing; `add_cref` is the primary population hook.
- Dependencies: heavily uses BFD hash allocation/traversal, `bfd_link_hash_lookup` against `link_info.hash`, demangling via `bfd_demangle`, linker-script state via `nocrossref_list`, and file iteration via `lang_for_each_file` / `bfd_map_over_sections`.
- Integration role: symbol collection happens during link symbol processing; `output_cref` emits a sorted symbol→file report; `check_nocrossrefs` validates both global-symbol refs and relocations against local/section symbols by reading symbol tables and relocations from each input BFD.
- Risks: as-needed snapshot/rollback (`handle_asneeded_cref`) depends on raw memcpy restoration of hash entries and ref nodes plus objalloc rollback, so structure/layout assumptions are delicate; relocation scanning is potentially expensive because it rereads symbols and relocs across sections; `check_reloc_refs` assumes section/output-section pointers are usable and reports fatal errors on relocation read failures.
- Study notes: output order is definitions first, then commons, then unresolved refs; dynamic-only definitions are suppressed unless referenced by a non-dynamic object; local-symbol nocrossref enforcement is separate from global-symbol hash traversal.

## `sources/binutils-gdb/ld/ldctor.c`
- Purpose: implements linker-side constructor/set aggregation for the `CONSTRUCTORS` script command and legacy set-building behavior.
- Important symbols: globals `constructor_list`, `constructors_sorted`, `sets`; `ldctor_add_set_entry` records set members during early link; `ldctor_build_sets` materializes linker statements that emit count, elements, and trailing zero for each set; `ctor_prio` / `ctor_cmp` implement g++ constructor priority sorting.
- Dependencies: uses linker expression builders (`exp_assign`, `exp_unop`, `exp_intop`, `exp_relop`), language-layer statement emitters (`lang_add_assignment`, `lang_add_data`, `lang_add_reloc`), BFD reloc metadata (`bfd_reloc_type_lookup`, `bfd_get_reloc_size`), and map output helpers (`minfo`, `print_spaces`).
- Integration role: bridges collected symbol/set metadata into synthetic linker-script statements before final allocation/link phases; marks contributing sections `SEC_KEEP` so `--gc-sections` does not discard referenced constructor payloads.
- Risks: rejects mixed reloc kinds or mixed object formats within one set; nonrelocatable and relocatable links take different paths, so reloc-size/howto lookup failures can silently skip set emission after diagnostics; sorting is only enabled once globally and assumes one `CONSTRUCTORS` command.
- Study notes: emitted layout is “count, elements..., 0” using a size chosen from reloc width (`BYTE/SHORT/LONG/QUAD/SQUAD`); stable sorting is preserved by storing original element indices.

## `sources/binutils-gdb/ld/ldctor.h`
- Purpose: public interface and data model for constructor/set support.
- Important symbols: `constructor_list`, `constructors_sorted`, `sets`; `struct set_info` describes one synthesized set keyed by linker hash entry plus reloc kind; `struct set_element` stores optional symbol name plus `(section, value)` payload.
- Dependencies: depends on linker AST/list types (`lang_statement_list_type`) and BFD types (`bfd_link_hash_entry`, `bfd_reloc_code_real_type`, `asection`, `bfd_vma`).
- Integration role: lets parsing/symbol-collection code enqueue set members and later invoke `ldctor_build_sets` to inject the synthetic output statements.
- Risks: list nodes are mutable in two modes (`u.next` during accumulation, `u.idx` during sort), so callers must respect the build phase split.
- Study notes: header makes clear the design assumption that constructor sorting is link-global, not per-script-region.

## `sources/binutils-gdb/ld/ldelf.c`
- Purpose: ELF emulation support layer for target emulations using `elf.em`, covering parse-time policy, DT_NEEDED discovery/loading, build-id/package metadata notes, pre-allocation ELF setup, dynamic archive opening, and orphan placement.
- Important symbols/configuration: globals `ldelf_emit_note_gnu_build_id`, `ldelf_emit_note_fdo_package_metadata`; parse hooks `ldelf_after_parse`, `ldelf_load_symbols`; DT_NEEDED machinery `ldelf_handle_dt_needed`, `ldelf_try_needed`, `ldelf_search_needed`; note writers `ldelf_setup_build_id`, `ldelf_setup_package_metadata`; allocation hook `ldelf_before_allocation`; orphan logic `ldelf_place_orphan`.
- Dependencies: broad coupling to BFD ELF internals (`bfd_elf_*`, `elf_tdata`, `elf_backend_data`, `elf_section_type`, `elf_link_hash_table`), linker globals (`link_info`, `command_line`, `search_head`, `nocrossref_list` indirectly through generic code), filesystem/env APIs (`stat`, `glob`, `getenv`, `fopen`), and optional JSON validation via `jansson`.
- Integration role: this is the central ELF-specific policy layer plugged into the generic emulation interface. It normalizes ELF linker flags, pulls in transitive shared libraries similar to runtime loader search order, configures dynamic sections/interpreter/audit state, emits ELF note sections, and determines default placement of ELF orphan sections.
- Risks: DT_NEEDED loading logic is stateful and heuristic-heavy, especially Linux version-conflict checks and libc-specific filtering; path substitution for `$ORIGIN/$LIB/$PLATFORM` and sysroot rewriting manipulates raw strings manually; build-id/package note writing directly patches section contents and file offsets; orphan placement relies on many ELF/BFD flags and can affect segment layout subtly.
- Study notes: notable policy points visible here are disabling `DT_RELR` outside PIC, forbidding ET_EXEC/PIE inputs as link inputs, stripping input `.note.gnu.build-id`, honoring `.gnu.warning` sections as diagnostics only, and treating `.note.*` alloc sections specially so PT_NOTE stays near headers.

## `sources/binutils-gdb/ld/ldelf.h`
- Purpose: exported interface for the ELF emulation helper layer.
- Important symbols: option-state globals for note emission; lifecycle hooks `ldelf_after_parse`, `ldelf_after_open`, `ldelf_before_allocation`, `ldelf_before_plugin_all_symbols_read`; helpers for build-id/package metadata, separated-string accumulation, dynamic archive opening, orphan placement, and output-arch setup.
- Dependencies: types tie directly into linker core structures such as `lang_input_statement_type`, `search_dirs_type`, `lang_output_section_statement_type`, and `bfd`.
- Integration role: header is the contract consumed by emulation-generated code and generic linker orchestration.
- Risks: interface surface is broad and phase-sensitive; calling the wrong hook at the wrong time would affect ELF section sizing and DT_NEEDED handling.
- Study notes: signatures expose that ELF hooks require environment context (`use_libpath`, `native`, `is_linux`, `elfsize`, `prefix`) rather than deriving everything internally.

## `sources/binutils-gdb/ld/ldelfgen.c`
- Purpose: shared ELF-target logic for segment mapping, SHF_LINK_ORDER fixups, and optional CTF integration.
- Important symbols: `struct os_sections` caches input-section ordering metadata on each output section; `link_order_scan`, `compare_link_order`, `fixup_link_order` reorder input section statements to match linked-to section layout; `ldelf_map_segments` drives relax/layout/segment-map iteration; CTF hooks `ldelf_emit_ctf_early`, `ldelf_acquire_strings_for_ctf`, `ldelf_new_dynsym_for_ctf`.
- Dependencies: uses linker statement trees (`statement_list`, `constructor_list`, `lang_*` section statements), ELF section relations (`elf_linked_to_section`, `elf_program_header_size`, `bfd_elf_map_sections_to_segments`), and optional libctf APIs when `ENABLE_LIBCTF` is enabled.
- Integration role: sits between generic section layout and ELF backend segment mapping, ensuring ordered sections reflect the order of their linked targets before final program-header construction.
- Risks: `ldelf_map_segments` may loop up to 10 times trying to stabilize layout; SHF_LINK_ORDER with mixed ordered/unordered inputs is fatal for relocatable links; fixup works by rewriting existing `lang_input_section_type.section` pointers in place, which is efficient but brittle if other code caches earlier ordering assumptions.
- Study notes: CTF support has early-vs-late emission paths; when not targeting ELF, `ldelf_emit_ctf_early` returns true so CTF can be emitted before ELF-specific strtab/dynsym timing exists.

## `sources/binutils-gdb/ld/ldelfgen.h`
- Purpose: declarations for shared ELF generation helpers.
- Important symbols: `ldelf_map_segments`, CTF timing/query helpers, and strtab/dynsym callbacks.
- Dependencies: forward-declares `elf_internal_sym`, `elf_strtab_hash`, `ctf_dict` instead of pulling large headers into users.
- Integration role: lightweight bridge between generic linker/emulation code and ELF-common implementation.
- Risks: none visible beyond phase sensitivity of the declared callbacks.
- Study notes: header shows CTF linkage is designed as callback-style cooperation with per-target code.

## `sources/binutils-gdb/ld/ldemul.c`
- Purpose: dispatch layer for linker emulation backends plus default implementations for common lifecycle hooks.
- Important symbols: static `ld_emulation`; wrappers such as `ldemul_after_parse`, `ldemul_after_open`, `ldemul_place_orphan`, `ldemul_open_dynamic_archive`; mode selection via `ldemul_choose_mode`; defaults `after_parse_default`, `after_open_default`, `before_allocation_default`, `finish_default`, `set_output_arch_default`.
- Dependencies: driven by `ld_emulation_xfer_type` instances in `EMULATION_LIST`, linker globals like `link_info`, `entry_symbol`, `command_line`, and language helpers such as `ldlang_add_undef`, `strip_excluded_output_sections`, `lang_relax_sections`.
- Integration role: central indirection point letting one generic `ld` binary select target/emulation-specific behavior at runtime while preserving a stable core pipeline.
- Risks: nearly every wrapper assumes `ld_emulation` is initialized correctly by `ldemul_choose_mode`; default behaviors can materially affect linking, e.g. auto-adding undefined entry symbols or choosing endianness from first input.
- Study notes: `finish_default` frees `os->data`, which matters because `ldelfgen.c` stores ordering metadata there; CTF hooks also route through emulation so targets can override early/late emission policy.

## `sources/binutils-gdb/ld/ldemul.h`
- Purpose: interface and vtable definition for linker emulation backends.
- Important symbols: `ld_emulation_xfer_type` with hooks spanning parse, file handling, section/orphan placement, allocation, output arch, option parsing, version patterns, map-file text, CTF, and alternate start-symbol lookup; exported wrapper APIs mirror those hooks.
- Dependencies: depends on many linker core forward declarations and BFD structures, especially `bfd_link_hash_entry`, `search_dirs`, statement/input structs, `bfd_elf_version_expr`, `elf_internal_sym`, `elf_strtab_hash`, `ctf_dict`.
- Integration role: formalizes the plugin-like ABI between the generic linker core and emulation-specific code.
- Risks: the hook table is large and partially optional, so backend omissions change behavior via defaults rather than compile-time failures; header contains duplicate `finish_default` declaration, which is harmless in C but a maintenance smell.
- Study notes: comments document subtle semantics, such as `emit_ctf_early` deciding whether later string-table examination callbacks will happen at all.

## `sources/binutils-gdb/ld/ldexp.c`
- Purpose: expression-tree construction, folding, symbol assignment, and linker-script expression semantics.
- Important symbols/configuration: global `expld` (`struct ldexp_control`) carries phase, current dot/section, assignment state, and DATA_SEGMENT state; AST constructors `exp_intop`, `exp_relop`, `exp_binop`, `exp_assign`, `exp_provide`, etc.; evaluator core `exp_fold_tree_1`; definedness tracking via `definedness_table` and `struct definedness_hash_entry`.
- Dependencies: deeply coupled to linker-script parsing (`ldlex_filename`, `lineno`, token codes from `ldgram.h`), linker hash/BFD symbol state (`bfd_wrapped_link_hash_lookup`, `bfd_link_hash_lookup`), output-section/memory-region lookups, and diagnostics via `fatal`/`einfo`.
- Integration role: this is the semantic engine for linker scripts and `--defsym`. It resolves constants vs section-relative values, updates linker-defined symbols across multiple link phases, preserves information for `DEFINED()`, and finalizes some absolute script symbols into section-relative ones.
- Risks: semantics are intentionally phase-dependent and sometimes nonintuitive (`lang_first_phase_enum`, `lang_mark_phase_enum`, `lang_final_phase_enum`, etc.); assignment to `.` has many special cases and can keep sections alive; arithmetic on section-relative values degrades to absolute/plain-number behavior in ways that are easy to misuse; invalid expressions may be temporarily tolerated before final phases.
- Study notes: visible special operators include `SIZEOF_HEADERS`, `SEGMENT_START`, `DATA_SEGMENT_ALIGN`, `DATA_SEGMENT_RELRO_END`, `NEXT`, `ALIGN`, `DEFINED`, `ORIGIN`, `LENGTH`; constant folding is opportunistic but explicitly excludes operators whose meaning depends on layout phase.

## `sources/binutils-gdb/ld/ldexp.h`
- Purpose: type definitions and public API for linker expression ASTs and evaluation control.
- Important symbols: `etree_type` union and `node_tree_enum`; `etree_value_type`; phase enums `lang_phase_type`, segment-alignment state enums, `seg_align_type`, and global evaluator state `struct ldexp_control`; exported AST builders and evaluators.
- Dependencies: references BFD core types, output-section statements, linker hash entries, and fill data structures.
- Integration role: shared contract between parser, linker-script executor, and consumers that need evaluated VMAs, fills, or absolute ints.
- Risks: many APIs depend on global `expld` state and current phase rather than being pure functions.
- Study notes: the header documents the subtle “symbol assigned from dot/SEGMENT_START/ORIGIN outside output section” tracking used later by `ldexp_finalize_syms`.

## `sources/binutils-gdb/ld/ldfile.c`
- Purpose: manages linker file discovery/opening, library search paths, script lookup, architecture search suffixes, and input remapping.
- Important symbols/configuration: globals `ldfile_assumed_script`, `ldfile_output_machine_name`, `ldfile_output_machine`, `ldfile_output_architecture`, `search_head`; remap support via `ldfile_add_remap`, `ldfile_add_remap_file`, `ldfile_possibly_remap_input`; BFD opening via `ldfile_try_open_bfd`; search/open orchestration via `ldfile_open_file`, `ldfile_open_file_search`; script handling via `ldfile_open_command_file[_1]`, `ldfile_find_command_file`, `processed_scripts`.
- Dependencies: BFD format/arch checks, linker emulation hooks (`ldemul_open_dynamic_archive`, `ldemul_unrecognized_file`, `ldemul_find_potential_libraries`), lexer/parser machinery for fallback script probing, plugin claiming (`plugin_maybe_claim`), filesystem helpers (`fnmatch`, `same-inode`, `lrealpath`, `make_relative_prefix`).
- Integration role: this is the generic “input resolution” layer used before symbol loading. It decides whether a path is an object/archive/script, searches `-L` directories, enforces arch compatibility, allows plugins to claim files, and prevents duplicate linker-script inclusion.
- Risks: `ldfile_try_open_bfd` mixes probing, compatibility validation, script autodetection, and plugin handoff, so control flow is subtle; remap files use a simple whitespace/`=` parser with no quoting; fallback treatment of unrecognized files as scripts can change behavior based on contents; script-search path list is temporarily spliced into the main search chain.
- Study notes: search behavior distinguishes explicit files from `-l` style archive lookups; missing-library diagnostics include static-link guidance and a hint when a library exists without the `lib` prefix.

## `sources/binutils-gdb/ld/ldfile.h`
- Purpose: declarations and shared data types for linker file/path management.
- Important symbols: output-architecture globals, `search_dirs_type`, `script_open_style`, `script_name_list`, `search_head`, and APIs for adding search paths/architectures, opening files/scripts, remap management, and cleanup.
- Dependencies: tied to linker input statement structs and BFD architecture enums.
- Integration role: consumed by parsing, emulation, and file-loading code across `ld`.
- Risks: exposes mutable global search state, so call ordering matters.
- Study notes: the header makes clear that script lookup tracks how a script was opened (`script_nonT`, `script_T`, `script_defaultT`) to support duplicate detection semantics.
