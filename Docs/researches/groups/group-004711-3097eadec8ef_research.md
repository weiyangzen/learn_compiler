## `sources/elfutils/libdw/dwarf_offdie.c`
Purpose: reconstruct a `Dwarf_Die` from a raw section offset in `.debug_info` or `.debug_types`. Important symbols: internal `__libdw_offdie`, public `dwarf_offdie`, `dwarf_offdie_types`; it validates section presence/size, zeroes `Dwarf_Die`, sets `result->addr`, then resolves `result->cu` via `__libdw_findcu`. Dependencies/integration: relies on `dbg->sectiondata[...]`, `__libdw_findcu`, and `__libdw_seterrno`; this is a foundational entry point for offset-based DIE lookup across libdw. Risks/study notes: offset validity is section-local only until CU resolution; malformed input that maps outside any CU becomes `DWARF_E_INVALID_DWARF`.

## `sources/elfutils/libdw/dwarf_onearange.c`
Purpose: indexed accessor for one `Dwarf_Arange` inside a prebuilt `Dwarf_Aranges`. Important symbols: `dwarf_onearange`, `naranges`, `info[idx]`, `DWARF_E_INVALID_ARANGE_IDX`. Dependencies/integration: depends on layout from `libdwP.h`; used after `dwarf_getaranges`. Risks/study notes: `NULL` input returns `NULL` silently, but out-of-range indexes set an error.

## `sources/elfutils/libdw/dwarf_onesrcline.c`
Purpose: indexed accessor for one line-table row in a CU. Important symbols: `dwarf_onesrcline`, `lines->nlines`, `lines->info[idx]`, `DWARF_E_INVALID_LINE_IDX`. Dependencies/integration: pairs with `dwarf_getsrclines`; structure definitions live in `libdwP.h`. Risks/study notes: same pattern as `dwarf_onearange`; callers must distinguish `NULL` from bad index vs absent table.

## `sources/elfutils/libdw/dwarf_peel_type.c`
Purpose: follow alias/qualifier type DIEs to the underlying structural type. Important symbols: `dwarf_peel_type`, `dwarf_tag`, `dwarf_attr_integrate`, `dwarf_formref_die`, supported tags include `DW_TAG_typedef` and seven qualifier/modifier tags; `MAX_DEPTH` guards cycles/abuse. Dependencies/integration: works on integrated attributes, so it can cross abstract/specification/split-unit boundaries; exported with `INTDEF`. Risks/study notes: returns `1` for an unpeelable alias missing `DW_AT_type`, `-1` for errors or depth exhaustion; the explicit depth cap is a malformed-DWARF defense.

## `sources/elfutils/libdw/dwarf_ranges.c`
Purpose: enumerate PC ranges from DIEs and decode legacy/new DWARF range-list encodings. Important symbols: `__libdw_read_begin_end_pair_inc` handles `.debug_ranges`, `.debug_rnglists`, `.debug_loc`, `.debug_loclists`, plus GNU DebugFission encodings; `initial_offset` resolves `DW_FORM_rnglistx`; `dwarf_ranges` prefers contiguous `low_pc`/`high_pc` fast-path and otherwise iterates range entries with base-address state. Dependencies/integration: tightly coupled to CU metadata helpers like `__libdw_cu_base_address`, `__libdw_cu_ranges_base`, `__libdw_find_split_unit`, `__libdw_addrx`, relocation-aware readers, and section indices in `libdwP.h`. Risks/study notes: this is ABI-relevant parsing code with many version/unit-type branches; special return values `1` and `0` in `dwarf_ranges` mean “synthetic single range already handled” and “done,” so callers must preserve `basep` and offset correctly.

## `sources/elfutils/libdw/dwarf_setalt.c`
Purpose: install or replace alternate DWARF backing data for `.gnu_debugaltlink` / alt forms. Important symbols: `dwarf_setalt`, `main->alt_dwarf`, `main->alt_fd`, `dwarf_lock`; if libdw opened a previous alt file itself, it closes it and ends that `Dwarf`. Dependencies/integration: complements public `dwarf_getalt` and alt-form resolution elsewhere. Risks/study notes: ownership is asymmetric; explicitly supplied `alt` is not closed here, but auto-opened prior alt state is.

## `sources/elfutils/libdw/dwarf_siblingof.c`
Purpose: find the next sibling DIE while skipping children of the current DIE. Important symbols: `dwarf_siblingof`, `__libdw_find_attr`, `DW_AT_sibling`, `__libdw_formref`, `DWARF_END_ABBREV`; it tracks nesting level and interprets zero bytes as end-of-children markers. Dependencies/integration: depends on low-level DIE/abbrev decoding and CU bounds from `libdwP.h`; documented behavior is reflected in the public header comments. Risks/study notes: malformed sibling references that point backward or beyond the CU are rejected; return `1` means “no sibling,” and may still leave `result->addr` as the following non-sibling DIE for traversal helpers.

## `sources/elfutils/libdw/dwarf_sig8_hash.c`
Purpose: instantiate a concurrent dynamic hash table specialized for 8-byte type signatures mapped to `Dwarf_CU *`. Important symbols: macroized include of `dynamicsizehash_concurrent.c`, `NAME Dwarf_Sig8_Hash`, `TYPE struct Dwarf_CU *`, and reused `next_prime`. Dependencies/integration: used by libdw CU/type-unit internals for fast `.debug_types` / split-type lookup. Risks/study notes: behavior is mostly generated elsewhere; understanding requires the template header/source pair.

## `sources/elfutils/libdw/dwarf_sig8_hash.h`
Purpose: template configuration header for the signature hash specialization. Important symbols: `NAME Dwarf_Sig8_Hash`, `TYPE struct Dwarf_CU *`, inclusion of `dynamicsizehash_concurrent.h`. Dependencies/integration: pulled into `libdwP.h`, so `Dwarf` can embed `sig8_hash`. Risks/study notes: macro-generated APIs can obscure call sites; this header defines type shape indirectly rather than explicitly.

## `sources/elfutils/libdw/dwarf_srclang.c`
Purpose: bridge old `DW_LANG_*` encodings and newer `DW_LNAME_*` plus version pairs, and expose public language queries. Important symbols: `srclang_to_language`, `language_to_srclang`, versioned `dwarf_srclang`, and `dwarf_language`; mappings include recent language constants and compatibility quirks like assembly and C++03 handling. Dependencies/integration: uses `dwarf_attr_integrate`/`dwarf_formudata`; symbol-version macros tie behavior to ABI in `libdw.map`. Risks/study notes: mapping tables are policy-heavy and easy to regress as DWARF evolves; notable oddity is `DW_LANG_C_plus_plus_17`/`20` mapping to `DW_LANG_*` instead of `DW_LNAME_*`, which deserves scrutiny during review.

## `sources/elfutils/libdw/dwarf_tag.c`
Purpose: resolve a DIE’s abbreviation and return its DWARF tag. Important symbols: internal `__libdw_findabbrev` lazily extends the CU abbreviation cache under `abbrev_lock`; public `dwarf_tag` uses `__libdw_dieabbrev` and returns `DW_TAG_invalid` on malformed data. Dependencies/integration: central to nearly all DIE inspection, and the abbrev-cache machinery ties into `Dwarf_Abbrev_Hash`. Risks/study notes: lazy cache growth is concurrency-sensitive; invalid code `0` becomes sentinel `DWARF_END_ABBREV`.

## `sources/elfutils/libdw/dwarf_whatattr.c`
Purpose: trivial accessor for `Dwarf_Attribute.code`. Important symbols: `dwarf_whatattr`, returns `0` on `NULL`. Dependencies/integration: duplicated as inline in `libdw.h` for optimized builds. Risks/study notes: `0` is both null-sentinel and “not meaningful” for pseudo-attributes.

## `sources/elfutils/libdw/dwarf_whatform.c`
Purpose: trivial accessor for `Dwarf_Attribute.form`. Important symbols: `dwarf_whatform`, returns `0` on `NULL`. Dependencies/integration: also inlined in `libdw.h`. Risks/study notes: same null-sentinel caveat as `dwarf_whatattr`.

## `sources/elfutils/libdw/encoded-value.h`
Purpose: shared helpers for decoding DW_EH_PE encoded pointers/lengths in CFI/unwinder paths. Important symbols: `encoded_value_size`, `__libdw_cfi_read_address_inc`, `read_encoded_value`; supports pc-relative/data-relative/aligned/indirect forms and both raw `.eh_frame` and relocation-aware `.debug_frame`. Dependencies/integration: included by `fde.c`; relies on `Dwarf_CFI`, `memory-access.h`, section-size bounds, and libdw error setting. Risks/study notes: this is low-level binary parsing with subtle endian/width/relative-base rules; the `DW_EH_PE_uleb128` size loop appears to return on continuation bytes instead of termination bytes, which is worth close verification.

## `sources/elfutils/libdw/fde.c`
Purpose: parse, cache, and search Frame Description Entries for unwinding. Important symbols: `compare_fde`, `intern_fde`, `__libdw_fde_by_offset`, `binary_search_fde`, `__libdw_find_fde`; it decodes FDE start/range using the associated CIE’s encoding and stores entries in a search tree. Dependencies/integration: consumes `dwarf_next_cfi`, CIE cache helpers, `encoded-value.h`, `eu-search`, and optional `.eh_frame_hdr` binary search tables. Risks/study notes: duplicate/overlapping FDEs are tolerated by reusing the first cached one; malformed augmentations or nonsensical zero-length ranges are rejected or skipped depending on context.

## `sources/elfutils/libdw/frame-cache.c`
Purpose: destroy CFI/frame-cache structures and backend resources. Important symbols: `__libdw_destroy_frame_cache`, `free_cie`, `free_expr`, `eu_search_tree_fini`, `ebl_closebackend`. Dependencies/integration: finalizer for `Dwarf_CFI` caches built by libdw/libdwfl unwinding code. Risks/study notes: ownership is mixed; `cie->initial_state` and expression storage are heap-owned, while some other pointers are not.

## `sources/elfutils/libdw/libdw.h`
Purpose: public libdw ABI surface for DWARF session management, DIE/attribute access, ranges/lines/macros, CFI, split DWARF, and error handling. Important symbols/configuration: core opaque types (`Dwarf`, `Dwarf_CU`, `Dwarf_CFI`, `Dwarf_Frame`), public structs (`Dwarf_Die`, `Dwarf_Attribute`, `Dwarf_CIE`, `Dwarf_FDE`), sentinel macros, extensive API contracts, and optimized inline `dwarf_whatattr`/`dwarf_whatform`. Dependencies/integration: sits atop `libelf`/`gelf`; comments document semantic contracts that implementations in this subset must honor. Risks/study notes: ABI stability matters heavily here; several functions have nuanced return-value protocols and symbol-version caveats reflected later in `libdw.map`.

## `sources/elfutils/libdw/libdw.map`
Purpose: linker version script defining exported symbols and symbol-version history for `libdw`/`libdwfl`/`libdwelf` combined outputs. Important symbols/configuration: versions from `ELFUTILS_0.122` through `ELFUTILS_0.193[_EXPERIMENTAL]`, with explicit replacement comments for bug-compat wrappers and newly exported APIs like `dwarf_language`. Dependencies/integration: implementation files use `NEW_VERSION`, `OLD_VERSION`, `INTDEF`, `NEW_INTDEF` to match this map. Risks/study notes: adding or changing APIs requires coordinated updates across source annotations and this map; mis-versioning can create silent ABI regressions.

## `sources/elfutils/libdw/libdwP.h`
Purpose: central private header defining internal structures, section indices, error enums, helpers, and inline parsers. Important symbols/configuration: internal `struct Dwarf`, `struct Dwarf_CU`, abbrev/line/arange/package-index layouts, section index enums, allocation macros, offset/base helpers, relocation-aware readers, CU/DIE constructors, and large sets of internal declarations/macros (`INTDECL`, `CUDIE`, `READ_AND_RELOCATE`). Dependencies/integration: nearly every libdw source file depends on it; it stitches together memory access, caching, split-DWARF linking, and section parsing. Risks/study notes: this is the key architectural file; many correctness assumptions live in inline helpers, so small changes here have repo-wide impact.

## `sources/elfutils/libdw/libdw_alloc.c`
Purpose: thread-aware arena allocation for libdw-owned long-lived objects plus OOM handler plumbing. Important symbols: TLS `thread_id`, atomic `next_id`, `__libdw_alloc_tail`, `__libdw_thread_tail`, `__libdw_allocate`, `dwarf_new_oom_handler`, `__libdw_oom`; storage is sharded per thread in `dbg->mem_tails` under `mem_rwl`. Dependencies/integration: backs `libdw_alloc` macros in `libdwP.h`; helgrind annotations document synchronization intent. Risks/study notes: thread IDs monotonically increase process-wide, so a long-lived process with many short-lived threads can grow `mem_tails`; allocations are never individually freed.

## `sources/elfutils/libdw/libdw_find_split_unit.c`
Purpose: lazily resolve skeleton/split DWARF relationships via `.dwo` or `.dwp` files. Important symbols: `try_split_file`, `try_dwp_file`, `__libdw_find_split_unit`; it searches by `unit_id8`, links units with `__libdw_link_skel_split`, and caches failure/success in `cu->split`. Dependencies/integration: uses `dwarf_begin`, `dwarf_get_units`, package-index helpers, path construction, `split_tree`, and ELF fd handling. Risks/study notes: file discovery policy is heuristic and path-based; state sentinel `(Dwarf_CU *) -1` means “not searched yet,” later normalized to `NULL`.

## `sources/elfutils/libdw/libdw_findcu.c`
Purpose: intern and locate compilation/type units by offset or DIE address. Important symbols: `findcu_cb`, `__libdw_finddbg_cb`, `__libdw_intern_next_unit`, `__libdw_findcu`, `__libdw_findcu_addr`, `__libdw_find_split_dbg_addr`; unit creation fills caches, locks, bases, and type-unit signature hash entries. Dependencies/integration: depends on `__libdw_next_unit`, package-index lookup, `dwarf_tag`/`dwarf_attr` for DWARFv4 unit-type inference, and search trees in `Dwarf`. Risks/study notes: malformed headers are partially normalized, e.g. bad address/offset sizes default to 8; lazy unit interning under `dwarf_lock` is central to many APIs.

## `sources/elfutils/libdw/libdw_form.c`
Purpose: compute encoded length of non-fixed-size DWARF forms. Important symbols: `__libdw_form_val_compute_len`; handles addresses, offsets, blocks, strings, LEB128-based forms, and `DW_FORM_indirect`. Dependencies/integration: complements inline `__libdw_form_val_len` in `libdwP.h`; used by attribute scanners. Risks/study notes: boundary checking is strict and converts malformed/truncated data into `DWARF_E_INVALID_DWARF`; indirect forms forbidding nested `DW_FORM_indirect`/`implicit_const` is an explicit validation choice.

## `sources/elfutils/libdw/libdw_visit_scopes.c`
Purpose: generic scope-tree walker for DIE hierarchies, with support for imported units and pre/post callbacks. Important symbols: `may_have_scopes`, `__libdw_visit_scopes`, `walk_children`, `struct Dwarf_Die_Chain`; imported units are flattened logically into sibling traversal. Dependencies/integration: used by higher-level scope queries; relies on `dwarf_child`, `dwarf_siblingof`, `dwarf_tag`, `dwarf_attr`, and `dwarf_formref_die`. Risks/study notes: cycle detection for imported units is manual and error-producing; traversal only descends tags deemed scope-capable, so extending tag coverage changes semantics.

## `sources/elfutils/libdw/memory-access.h`
Purpose: low-level decoding primitives for LEB128 and unaligned integer reads with endian conversion. Important symbols/configuration: `get_uleb128`, `get_sleb128`, `read_{2,3,4,8}{u,s}byte_unaligned[_inc]`, `ALLOW_UNALIGNED`, and byte-order helpers. Dependencies/integration: included broadly, including in `libdwP.h` and unwinder code; many parsers rely on its boundary-aware variants. Risks/study notes: this file is performance-critical and correctness-critical; macro-heavy control flow can hide corner cases, especially sentinel returns on overflow/truncation.

## `sources/elfutils/libdwelf/Makefile.am`
Purpose: automake definition for building `libdwelf` static and PIC archives and installing `libdwelf.h`. Important symbols/configuration: `AM_CPPFLAGS` includes neighboring libs, `libdwelf_a_SOURCES` enumerates implementation units, `VERSION = 1`, and manifest-generation rules capture built objects. Dependencies/integration: links conceptually against `libdw`, `libelf`, `libebl`, `libeu`; this subset shows `libdwelf` as a small low-level companion library. Risks/study notes: build manifest is auto-generated from object lists, so source additions must update `libdwelf_a_SOURCES`.

## `sources/elfutils/libdwelf/dwelf_dwarf_gnu_debugaltlink.c`
Purpose: read `.gnu_debugaltlink` payload from a `Dwarf` handle. Important symbols: `dwelf_dwarf_gnu_debugaltlink`, `IDX_gnu_debugaltlink`, `memchr` to split filename/build-id, `DWARF_E_INVALID_ELF` on malformed layout. Dependencies/integration: used with `dwarf_setalt`/alt-DWARF workflows. Risks/study notes: success returns positive build-id length; zero means section absent, not error.

## `sources/elfutils/libdwelf/dwelf_elf_begin.c`
Purpose: create an `Elf *` from a file descriptor that may require decompression or image-header handling. Important symbols: versioned `dwelf_elf_begin`, `__libdw_open_elf`, fallback path that synthesizes a libelf “bad ELF” error when the open failure was not a pure libelf error. Dependencies/integration: bridges libdwfl/open logic into public libdwelf API. Risks/study notes: error reporting is intentionally approximate; comments note the real decompression/errno cause is not preserved cleanly.

## `sources/elfutils/libdwelf/dwelf_elf_e_machine_string.c`
Purpose: map ELF `e_machine` numeric values to human-readable architecture names. Important symbols: large `switch` in `dwelf_elf_e_machine_string`, including common and obscure architectures plus aliases like `EM_ALPHA`. Dependencies/integration: standalone utility API in `libdwelf.h`. Risks/study notes: maintenance burden is table freshness; unknown values return `NULL`, not a placeholder string.

## `sources/elfutils/libdwelf/dwelf_elf_gnu_build_id.c`
Purpose: locate GNU build IDs in ELF note sections or note program headers. Important symbols: `check_notes`, internal `find_elf_build_id`, `__libdwfl_find_elf_build_id`, public `dwelf_elf_gnu_build_id`; it handles both sectioned ELFs and sectionless binaries via `PT_NOTE`. Dependencies/integration: reused by libdwfl for module identity; depends on `gelf_getnote`, `gelf_getshdr`, relocation helper `__libdwfl_relocate_value` for relocatable objects. Risks/study notes: section-address computation differs for allocated/non-allocated/relocatable sections; return `0` means “no build ID found.”

## `sources/elfutils/libdwelf/dwelf_elf_gnu_debuglink.c`
Purpose: extract separate-debug-file name and CRC from `.gnu_debuglink`. Important symbols: `dwelf_elf_gnu_debuglink`, section-name scan, raw section read, and `gelf_xlatetom` to decode CRC in ELF byte order. Dependencies/integration: operates on `Elf *` only and complements build-id / altlink helpers. Risks/study notes: malformed section data simply returns `NULL`; the code assumes CRC occupies the last word after padded filename.

## `sources/elfutils/libdwelf/dwelf_scn_gnu_compressed_size.c`
Purpose: detect legacy GNU `ZLIB`-compressed sections and report uncompressed size. Important symbols: `dwelf_scn_gnu_compressed_size`, `SHF_ALLOC`/`SHT_NOBITS` rejection, 12-byte legacy header parse, `be64toh` size decode. Dependencies/integration: utility for consumers handling `.zdebug*` data. Risks/study notes: it only recognizes GNU-style compression, not generic ELF `SHF_COMPRESSED`; sanity check rejects impossible sizes.

## `sources/elfutils/libdwelf/dwelf_strtab.c`
Purpose: construct deduplicated ELF/DWARF string tables with suffix sharing and later materialization into `Elf_Data`. Important symbols: `Dwelf_Strtab`, `Dwelf_Strent`, `dwelf_strtab_init/add/add_len/finalize/free`, `searchstring`, `copystrings`; strings are stored in a custom unbalanced tree keyed by reversed bytes to detect suffix reuse. Dependencies/integration: used when emitting ELF/DWARF tables, not parsing. Risks/study notes: the tree is intentionally not self-balancing, so pathological insertion orders can hurt performance; string pointers passed in must remain valid until free/finalize lifecycle ends.

## `sources/elfutils/libdwelf/libdwelf.h`
Purpose: public API for ELF/DWARF low-level helpers around debuglink, debugaltlink, build IDs, compressed sections, string tables, ELF opening, and machine-name formatting. Important symbols: `dwelf_elf_gnu_debuglink`, `dwelf_dwarf_gnu_debugaltlink`, `dwelf_elf_gnu_build_id`, `Dwelf_Strtab` APIs, `dwelf_elf_begin`, `dwelf_elf_e_machine_string`. Dependencies/integration: thin companion API on top of `libdw.h` and libelf types. Risks/study notes: comments define nuanced return contracts, especially `0` vs `-1` for metadata discovery helpers.

## `sources/elfutils/libdwelf/libdwelfP.h`
Purpose: small private header for libdwelf internals and PLT-avoidance aliases. Important symbols: includes `libdwP.h`, `INTDECL` declarations for exported dwelf helpers, plus standard/assert/string includes. Dependencies/integration: ties libdwelf internals directly to libdw private infrastructure. Risks/study notes: this coupling means private libdw changes can ripple into libdwelf build behavior.

## `sources/elfutils/libdwfl/Makefile.am`
Purpose: automake definition for `libdwfl`, its source inventory, optional compression backends, and generated object manifest. Important symbols/configuration: broad `AM_CPPFLAGS`, `libdwfl_a_SOURCES`, conditional `bzip2.c`/`lzma.c`/`zstd.c`, `VERSION = 1`, `libdwfl.manifest` rule. Dependencies/integration: shows `libdwfl` as the higher-level consumer of `libdw`, `libelf`, `libebl`, `libdwelf`, and debuginfod pieces. Risks/study notes: source list is the authoritative integration map; enabling compression features changes the compiled surface materially.
