## `sources/binutils-gdb/gdb/dwarf2/read.h`
- Purpose: central DWARF reader interface and state model for GDB’s DWARF2/3/4/5 pipeline, covering CU/TU metadata, per-BFD/shared state, per-objfile state, DIE-reading helpers, indexing hooks, and public lookup helpers.
- Important symbols: `dwarf2_per_cu` is the core persistent unit record; `signatured_type` extends it for `.debug_types`/type-unit handling; `dwarf2_per_bfd` owns shared DWARF sections, unit tables, DWO/DWP/DWZ resources, and index state; `dwarf2_per_objfile` owns objfile-local caches like `m_compunit_symtabs`, `m_dwarf2_cus`, `die_type_hash`, and read queues; `cutu_reader` is the main unit/DIE parser façade.
- Configuration/concurrency: many fields are atomic or `packed<>` to support concurrent indexing/reading without bitfield races; `all_units` ordering is explicitly important for `DW_FORM_ref_addr` resolution and binary search helpers; `scoped_remove_all_units` is failure cleanup for partially built unit tables.
- Dependencies: integrates with DWARF section abstractions, abbrev tables, DWO/DWZ machinery, index/cache implementations, GDB symtabs/types, and quick symbol APIs. Public helpers like `create_all_units`, `finalize_all_units`, `dwarf2_find_containing_unit`, and `dwarf2_fetch_die_type_sect_off` connect this header to the rest of the reader.
- Risks: state consistency is delicate. `length`, `unit_type`, language, section/offset, and address-size fields are lazily set and asserted for consistency; misuse can trip `gdb_assert`. Imported-unit graphs and skeleton/DWO direct reads add nontrivial identity/lifetime complexity.
- Study notes: understand object ownership split first: `per_bfd` = shareable section/index/unit metadata, `per_objfile` = local caches, `dwarf2_cu` = live expanded CU, `cutu_reader` = parser session. The TU path (`signatured_type`, `type_unit_group_key`, `reading_dwo_directly`) is the most specialized branch.

## `sources/binutils-gdb/gdb/dwarf2/sect-names.h`
- Purpose: defines the name map for DWARF sections, including normal and compressed spellings, plus the aggregate `dwarf2_debug_sections` table used when scanning object files.
- Important symbols: `dwarf2_section_names::matches` encapsulates dual-name matching; `dwarf2_debug_sections` lists all supported section kinds, including modern DWARF5 sections like `loclists`, `rnglists`, `addr`, `str_offsets`, `line_str`, and GDB-specific/index sections.
- Dependencies: consumers include section-location code in the DWARF reader; `dwarf2_elf_names` is the standard ELF mapping used when no target-specific override is supplied.
- Integration role: this is the bridge between object-file section names and typed DWARF section slots in `dwarf2_per_bfd`.
- Risks: structure layout must stay synchronized everywhere; the `sentinel` field exists to catch incomplete updates when adding new section kinds.
- Study notes: this file is pure schema/configuration; changes here ripple into section discovery and reader initialization.

## `sources/binutils-gdb/gdb/dwarf2/section.c`
- Purpose: implements low-level DWARF section access, including virtual-section handling for DWP v2, relocated section reads, memory mapping, and string extraction.
- Important symbols: `dwarf2_section_info::read` is the core loader; `read_string` validates presence and bounds before returning a NUL-terminated DWARF string; `get_bfd_owner`, `get_bfd_section`, `get_name`, `get_file_name`, `empty`, and `overflow_complaint` are utility accessors.
- Dependencies: uses BFD section APIs, objfile obstacks, `symfile_relocate_debug_section`, complaint/error helpers, and the section descriptor from `section.h`.
- Integration role: every higher-level DWARF parser depends on this layer for section bytes, especially when relocations or DWP virtual sections prevent direct mmap use.
- Risks: virtual sections assume the containing section has already been validated and fully read; relocation-bearing DWP V2 virtual sections are rejected. `read_string` returns `NULL` for empty strings, which callers must distinguish from failure.
- Study notes: there are two access modes: mmap via `gdb_bfd_map_section` for simple sections, or explicit copy/relocation into objfile-owned storage for relocatable debug sections.

## `sources/binutils-gdb/gdb/dwarf2/section.h`
- Purpose: declares the DWARF section descriptor and the section+offset key type used heavily in caches and unit lookup.
- Important symbols: `dwarf2_section_info` stores BFD section/backlink, loaded buffer, size, virtual offset, and read state; `section_and_offset` models a typed absolute DWARF location; `unordered_section_and_offset_map` provides a standard hash-map alias keyed by that pair.
- Dependencies: relies on `dwarf2/types.h` for `sect_offset` and on GDB’s unordered-map wrapper.
- Integration role: shared address identity for line-header caches, TU grouping, unit lookup, and reference resolution across `.debug_info`, `.debug_types`, DWO, and virtual DWP slices.
- Risks: `section_and_offset` hashes by pointer identity of `dwarf2_section_info`; correctness depends on section descriptor stability over the owning object’s lifetime.
- Study notes: virtual sections are a first-class concept here, not just an implementation detail in `section.c`.

## `sources/binutils-gdb/gdb/dwarf2/stringify.c`
- Purpose: converts DWARF numeric enums and some GDB-private pseudo-tags into readable strings for diagnostics and debug output.
- Important symbols: `dwarf_unknown` formats fallback names like `DW_TAG_<unknown: N>`; exported helpers are `dwarf_tag_name`, `dwarf_attr_name`, `dwarf_form_name`, `dwarf_bool_name`, `dwarf_type_encoding_name`, and `dwarf_unit_type_name`.
- Dependencies: relies on generated/libdwarf-style `get_DW_*_name` helpers, GDB index pseudo-tag constants, and print-cell scratch storage.
- Integration role: used by error paths, tracing, and human-readable DWARF dumps.
- Risks: special-case collisions like `DW_AT_MIPS_fde` vs `DW_AT_HP_block_index` are target-conditional and easy to overlook.
- Study notes: this file is small but important for readable diagnostics in parser failures such as unit-header validation.

## `sources/binutils-gdb/gdb/dwarf2/stringify.h`
- Purpose: public declarations for DWARF enum-to-string helpers.
- Important symbols: the header mirrors the six exported conversion functions from `stringify.c`.
- Dependencies: consumed by DWARF reader code that wants symbolic names in errors or debug logs.
- Integration role: keeps diagnostics decoupled from the low-level numeric constants.
- Risks: no logic here; drift risk is only interface mismatch with `stringify.c`.
- Study notes: useful entrypoint when tracing how parser errors become readable messages.

## `sources/binutils-gdb/gdb/dwarf2/tag.h`
- Purpose: inline classification helpers for DWARF tags, mainly for indexing and symbol-domain filtering.
- Important symbols: `tag_is_type` enumerates type-like tags; `tag_matches_domain` maps tags to GDB search domains, with language-sensitive behavior for struct/class/enum tags and some GDB index pseudo-tags.
- Dependencies: depends on DWARF tag constants, `domain_search_flags`, and `language` enums.
- Integration role: supports quick/full symbol lookup decisions, especially around search domain matching without expanding full DIE graphs.
- Risks: classification policy is opinionated. The “C++ tag hack” and `DW_TAG_imported_declaration` being forced into `TYPE_DOMAIN` reflect implementation compromises, not pure DWARF semantics.
- Study notes: if symbol lookup behavior looks surprising, this header is one of the first places to inspect.

## `sources/binutils-gdb/gdb/dwarf2/types.h`
- Purpose: defines strongly typed DWARF offset wrappers.
- Important symbols: `cu_offset` is unit-relative, `sect_offset` is section-relative, `invalid_sect_offset` is a sentinel, and `sect_offset_str` formats offsets in hex.
- Dependencies: uses GDB offset-type helpers and underlying-value extraction.
- Integration role: prevents accidental mixing of CU-relative and section-relative offsets across the DWARF reader.
- Risks: conversions back to raw integers still exist at boundaries; correctness depends on callers preserving the distinction.
- Study notes: these wrappers are small but central to the reader’s type-safety story.

## `sources/binutils-gdb/gdb/dwarf2/unit-head.c`
- Purpose: parses and validates DWARF unit headers, including DWARF5 unit-type handling and type-unit signatures.
- Important symbols: `read_unit_head` parses length/version/unit type/abbrev offset/address size/signature/type offset; `read_and_check_unit_head` adds section-relative bookkeeping and basic bounds validation; `unit_head::read_address` decodes signed or unsigned addresses by `addr_size`.
- Dependencies: uses LEB/low-level byte readers, section metadata, stringify helpers for unit-type names, and DWARF error reporting.
- Integration role: first parsing stage before any DIE decoding; establishes the invariants later used by `cutu_reader` and unit caches.
- Risks: version/unit-kind combinations are strictly checked; malformed lengths or abbrev offsets hard-error. Section kind and unit type must match, except where DWARF5 permits more variants.
- Study notes: note the split between `m_length` in `unit_head` and `dwarf2_per_cu::m_length`; the latter explicitly includes the initial-length field.

## `sources/binutils-gdb/gdb/dwarf2/unit-head.h`
- Purpose: declares the normalized in-memory representation of a DWARF unit header and the unit-header parsing entrypoints.
- Important symbols: `unit_head` stores version, addr/offset sizing, abbrev offset, unit type, first-DIE offset, section offset, TU type offset, and DWARF5 signature/dwo-id; helpers include `get_length_with_initial`, `offset_in_unit_p`, `read_offset`, and `read_address`.
- Dependencies: depends on DWARF core constants, LEB helpers, and typed offsets.
- Integration role: shared contract between raw header parsing and higher-level CU/TU readers.
- Risks: many fields are only valid in specific unit kinds; callers must already know whether they are parsing compile vs type sections via `ruh_kind`.
- Study notes: this structure is a parsed header, not a persistent cache object; it feeds later construction of `dwarf2_per_cu` / live CU state.

## `sources/binutils-gdb/gdb/elf-none-tdep.c`
- Purpose: provides generic ELF corefile-note generation for bare-metal `GDB_OSABI_NONE` targets.
- Important symbols: `elf_none_make_corefile_notes` builds `prpsinfo`, enumerates threads, emits thread register notes, prefers the signalled thread first, and emits a target-description note; `elf_none_init_abi` registers this note builder on the architecture.
- Dependencies: uses inferior/thread APIs, ELF core note helpers (`elfcore_write_prpsinfo`, `gcore_elf_build_thread_register_notes`, `gcore_elf_make_tdesc_note`), regcache/gdbarch, and exception handling.
- Integration role: hooks generic corefile support into otherwise architecture-independent bare-metal targets when BFD has ELF support.
- Risks: assumes tools infer the signalled thread from ordering; thread list refresh can fail and only logs exceptions. It also picks one tdesc even though per-thread architectures may exist.
- Study notes: this is ABI plumbing, not symbol-reading logic; the interesting design choice is “best-effort ELF corefile” for targets without an OS ABI.

## `sources/binutils-gdb/gdb/elf-none-tdep.h`
- Purpose: declares the bare-metal ELF ABI initialization hook.
- Important symbols: `elf_none_init_abi`.
- Dependencies: consumed by architecture setup code.
- Integration role: single-function header that exposes the generic none-ABI ELF support.
- Risks: none in-file.
- Study notes: a thin declaration layer for `elf-none-tdep.c`.

## `sources/binutils-gdb/gdb/elfread.c`
- Purpose: main ELF symbol-file reader for GDB, handling segment metadata, minimal symbols, DWARF/CTF selection, probe discovery, and GNU ifunc resolution support.
- Important symbols: `elf_symfile_segments` derives load segments and section-to-segment mapping; `elf_symtab_read` classifies ELF symbols into GDB minimal symbol kinds; `elf_rel_plt_read` synthesizes `@got.plt` slot symbols for ifunc support; `elf_symfile_read_dwarf2` manages DWARF init and separate-debug fallback; `elf_symfile_read` orchestrates the whole read path.
- Important configuration: `always_read_ctf` controls whether CTF is loaded even when DWARF exists; `debug_gnu_ifunc` enables verbose ifunc tracing; both are installed as set/show commands in `INIT_GDB_FILE`.
- GNU ifunc integration: caches resolved targets per objfile (`elf_gnu_ifunc_cache`), resolves by cache or GOT slot, can fall back to calling the resolver, and manages helper breakpoints (`bp_gnu_ifunc_resolver` / `_return`) to learn resolved targets dynamically.
- Dependencies: heavy BFD/ELF internals usage, minimal symbol reader, DWARF public init, CTF reader, breakpoint/inferior/call machinery, auxv, and probe backends. This file is a central bridge between object-file format details and GDB symbol/runtime subsystems.
- Risks: symbol classification is full of ABI quirks: PLT detection, synthetic symbols, MIPS special section indices, ifunc resolution via live inferior state, separate-debug interactions, and malformed ELF tolerance. Bugs here can silently skew symbol lookup or call targets.
- Study notes: read this in layers: section discovery, minimal-symbol ingestion, synthetic/GOT helpers, DWARF/CTF decision logic, then ifunc runtime support. The ifunc machinery is especially cross-cutting.

## `sources/binutils-gdb/gdb/eval.c`
- Purpose: visible portion implements much of expression evaluation in GDB: parsing helpers, operation dispatch, overload resolution, address/sizeof/cast specializations, pointer math, watchpoint value capture, Objective-C message sends, and function-call evaluation.
- Important symbols: top-level helpers like `parse_and_eval`, `parse_and_eval_address`, `fetch_subexp_value`, `evaluate_subexp_do_call`, `evaluate_var_value`, and `evaluate_var_msym_value`; language-semantics helpers `unop_promote`, `binop_promote`, `ptrmath_type_p`; many `expr::operation::evaluate*` overrides define behavior for AST node types.
- Dependencies: deeply integrated with symbols/types/values, language frontends, inferior calls, frame/register access, overload resolution, RTTI support, user registers, and Objective-C runtime hooks. It is one of the main consumers of type and value abstractions across GDB.
- Integration role: this is the execution engine behind parsed expressions, including special no-side-effect modes used for `whatis`, completion, watchpoints, and type queries.
- Risks: semantics depend on language, `noside` mode, dynamic typing, overloaded operators, and live inferior memory. The visible code has many special cases for C++, Objective-C, arrays, member pointers, dynamic types, and GNU ifuncs. Incorrect promotion/coercion or side-effect suppression would produce user-visible mis-evaluation.
- Study notes: separate “evaluate normally” from “evaluate for address/sizeof/cast” and from `EVAL_AVOID_SIDE_EFFECTS`; much complexity comes from carrying those modes through the same AST. The visible chunk is not just arithmetic evaluation, but also overload selection and runtime-assisted calls.
