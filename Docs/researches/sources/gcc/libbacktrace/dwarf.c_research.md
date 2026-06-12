# Research: sources/gcc/libbacktrace/dwarf.c

## Purpose
`dwarf.c` is the `libbacktrace` implementation that converts DWARF debug sections into runtime PC-to-file, line, and function-name lookups. It parses `.debug_info`, `.debug_abbrev`, `.debug_line`, `.debug_ranges`, `.debug_rnglists`, `.debug_str*`, and `.debug_addr` data, builds searchable address maps per compilation unit, lazily decodes line tables and function ranges, and exposes the resulting lookup path through `backtrace_dwarf_add`.

## Important APIs/Data Structures
- `struct dwarf_buf` is the core parsing cursor. It tracks section name, buffer bounds, remaining bytes, endianness, error callback state, and underflow reporting.
- DWARF description structures include `struct attr`, `struct abbrev`, `struct abbrevs`, `struct attr_val`, and `enum attr_val_encoding`; together they model abbreviation tables and decoded attribute values.
- Line-mapping structures are `struct line_header`, `struct line_header_format`, `struct line`, and `struct line_vector`.
- Function and compilation-unit mapping structures are `struct function`, `struct function_addrs`, `struct function_vector`, `struct unit`, `struct unit_addrs`, `struct unit_addrs_vector`, `struct unit_vector`, and `struct dwarf_data`.
- Parsing helpers include `read_string`, `read_byte`, `read_uint{16,24,32,64}`, `read_uleb128`, `read_sleb128`, `read_initial_length`, `read_attribute`, `resolve_string`, and `resolve_addr_index`.
- Map-building and lookup entry points include `read_abbrevs`, `find_address_ranges`, `build_address_map`, `read_line_info`, `read_function_info`, `dwarf_lookup_pc`, `dwarf_fileline`, `build_dwarf_data`, and exported `backtrace_dwarf_add`.

## Control Flow
- The file begins with defensive byte-reading primitives. Every higher-level parser funnels through `require`, `advance`, and typed read helpers so malformed DWARF produces bounded failures through the supplied error callback.
- `read_attribute` is the central form decoder. It understands scalar forms, string forms, indexed DWARF 5 forms, alternate debug-object references, and range-list indices, while intentionally discarding block/expression payloads that `libbacktrace` does not need.
- `build_address_map` performs the first pass over `.debug_info`. For each unit it reads initial length/version/type metadata, loads the unit’s abbreviation table with `read_abbrevs`, allocates a `struct unit`, and calls `find_address_ranges`.
- `find_address_ranges` walks DIEs recursively, records unit-level metadata such as `DW_AT_stmt_list`, `DW_AT_name`, `DW_AT_comp_dir`, `DW_AT_str_offsets_base`, `DW_AT_addr_base`, and `DW_AT_rnglists_base`, and extracts PC coverage from either low/high PC pairs or range lists through `add_ranges`.
- `add_ranges` dispatches to `add_low_high_range`, `add_ranges_from_ranges`, or `add_ranges_from_rnglists` depending on DWARF version and attribute form. Those routines normalize addresses with the module base address and append entries into unit or function range vectors.
- After the first pass, `build_dwarf_data` sorts unit address ranges, repairs nested-overlap cases with `resolve_unit_addrs_overlap`, releases backing vectors, and packages everything into `struct dwarf_data`.
- Runtime lookup is lazy. `dwarf_lookup_pc` first binary-searches `ddata->addrs` to find the compilation unit for a PC. If that unit has never had line/function details decoded, it invokes `read_line_info` and `read_function_info` on demand, then caches results into the unit.
- `read_line_info` parses a single `.debug_line` program. `read_line_header` supports both pre-DWARF-5 and DWARF-5 header layouts, `read_v2_paths` and `read_line_header_format_entries` resolve directories/files, and `read_line_program` interprets standard, special, and extended line opcodes to produce sorted `struct line` entries.
- `read_function_info` re-walks the unit DIE tree via `read_function_entry` to collect `DW_TAG_subprogram`, `DW_TAG_entry_point`, and `DW_TAG_inlined_subroutine` ranges. Function names are chosen with explicit precedence: linkage names first, referenced specification/origin names second, direct `DW_AT_name` last.
- Once a PC match exists, `dwarf_lookup_pc` finds the best line record, optionally resolves the enclosing function, recursively reports inlined frames via `report_inlined_functions`, and finally invokes the caller’s `backtrace_full_callback`.
- `backtrace_dwarf_add` is the exported integration point. It builds `struct dwarf_data`, appends it to `state->fileline_data` with either plain list insertion or atomic compare-and-swap, and installs `dwarf_fileline` as the file/line resolver.

## Dependencies
- Includes project headers `dwarf2.h`, `filenames.h`, `backtrace.h`, and `internal.h`, plus generated `config.h`.
- Relies on allocator/vector/sort/runtime helpers from `internal.h`, including `backtrace_alloc`, `backtrace_free`, `backtrace_vector_*`, `backtrace_qsort`, `libbacktrace_add_base`, and atomic load/store helpers used in threaded mode.
- Consumes the `struct dwarf_sections` layout and section indices defined elsewhere in the library.
- Depends on client-supplied `backtrace_error_callback` and `backtrace_full_callback` for all error reporting and result delivery.

## Integration Points
- `backtrace_dwarf_add` is called by higher-level object-format readers once they have located DWARF sections for an executable or shared object.
- The code integrates alternate debug info through `altlink`, supporting `DW_FORM_GNU_ref_alt`, `DW_FORM_GNU_strp_alt`, and `DW_FORM_strp_sup` when another `struct dwarf_data` tree is available.
- Runtime lookup integrates with `struct backtrace_state`: non-threaded mode reuses a shared function-range vector for memory efficiency, while threaded mode uses atomic publication of per-unit lazy decode results.
- File-path handling integrates compile-unit `DW_AT_name`/`DW_AT_comp_dir` data with line-table directory/file tables to synthesize absolute or joined paths when possible.

## Risks
- This file is large and highly stateful; subtle parser bugs can surface as wrong file/line results rather than hard failures.
- Several searches rely on sentinel entries and custom overlap repair. Off-by-one mistakes in range normalization, sorting, or sentinel placement would corrupt lookup behavior.
- The code intentionally supports many DWARF versions and forms, including DWARF 5 indexed strings and rnglists, which expands the surface area for malformed-input handling bugs.
- Threaded lazy initialization is deliberately race-tolerant by allowing duplicate work and leaked duplicate structures. That preserves correctness but can hide memory-growth issues under contention.
- Some data is ignored by design, such as location lists, expressions, discriminators, timestamps, and segment selectors. If future consumers need those semantics, this implementation would not preserve them.
- Path joining assumes `/` separators and contains explicit FIXMEs for DOS-style paths, so path reconstruction can be imperfect on non-POSIX-style debug data.

## Test/Build Signals
- The parser contains explicit support for DWARF 5 line headers, `DW_FORM_strx`, `DW_FORM_addrx`, and `DW_RLE_*` range-list encodings, which matches the build-time `-gdwarf-5` probing in `configure.ac`.
- Multiple hard error paths call the provided error callback with messages for underflow, out-of-range offsets, unsupported versions, invalid line-table indices, and unrecognized forms/opcodes; those are clear targets for negative tests.
- `backtrace_dwarf_add` only installs the resolver after a successful full address-map build, so any startup failure leaves the DWARF fileline backend inactive.
- The lazy decode path means tests should exercise both initial resolution and repeated lookups, including threaded mode, to cover atomic publication and fallback behavior for units whose line info fails to decode.
