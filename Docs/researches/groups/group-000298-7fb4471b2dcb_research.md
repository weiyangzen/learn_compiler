## `sources/binutils-gdb/gdb/dwarf2/frame.h`
- Purpose: public DWARF CFI frame-unwinding interface for GDB, defining register recovery rules, CFA description state, and architecture hooks for DWARF-based unwinder setup.
- Important symbols:
  - `enum dwarf2_frame_reg_rule`: encodes how a previous-frame register value is recovered (`SAVED_OFFSET`, `SAVED_REG`, `SAVED_EXP`, `SAME_VALUE`, GDB-internal `RA`, `CFA`, etc.).
  - `fn_prev_register`: callback type for custom previous-register computation.
  - `dwarf2_frame_state_reg`: per-register rule plus payload union (`offset`, `reg`, expression slice, or callback).
  - `dwarf2_frame_state_reg_info`: owns the dynamic register-rule table, CFA description (`cfa_reg`, `cfa_offset`, `cfa_exp`, `cfa_how`), and `prev` chain for `DW_CFA_remember_state`.
  - `dwarf2_frame_state`: live unwind state derived from a CIE/FDE, including producer quirks for ARM CFI interpretation.
  - Arch hooks: `dwarf2_frame_set_init_reg`, `dwarf2_frame_set_signal_frame_p`, `dwarf2_frame_set_adjust_regnum`, `dwarf2_append_unwinders`.
- Dependencies: `gdbarch`, frame APIs, `gdb::array_view`, DWARF per-CU data, and CIE/frame-base abstractions. Compile-time behavior pivots on `DWARF_FORMAT_AVAILABLE`.
- Integration role: this is the seam between DWARF CFI decoding and the generic frame-unwinder stack. Architectures install policy via hook setters; consumers call `dwarf2_frame_cfa`, `dwarf2_fetch_cfa_info`, and frame-base sniffers.
- Risks:
  - `dwarf2_frame_state_reg_info` copy constructor shallow-copies `prev`, while destructor deletes it; unless copies are tightly controlled elsewhere, ownership is non-obvious and potentially fragile.
  - The no-DWARF inline fallback for `dwarf2_fetch_cfa_info` has a visibly different signature shape than the DWARF-enabled declaration, suggesting compatibility debt in the disabled build path.
- Study notes: distinguish `UNSPECIFIED` vs `UNDEFINED`; the comments explicitly tie past GCC CFI issues to that semantic blur. The `memset(0)` assumption makes enum zero value significant.

## `sources/binutils-gdb/gdb/dwarf2/index-cache.c`
- Purpose: runtime cache manager for serialized `.gdb-index` files keyed by build ID, plus CLI plumbing for `set/show index-cache`.
- Important symbols:
  - `debug_index_cache` and `index_cache_debug(...)`: gated tracing.
  - `index_cache_directory`: user-configurable cache location.
  - `global_index_cache`: singleton cache object.
  - `index_cache_store_context`: captures main-thread-only state needed to later write cache content from worker context.
  - `index_cache_resource_mmap`: `mmap`-backed holder for cached index contents on platforms with `sys/mman.h`.
  - CLI handlers: `show_index_cache_command`, `set_index_cache_enabled_command`, `set_index_cache_directory_command`, `show_index_cache_stats_command`.
- Dependencies: build IDs (`build-id.h`), DWZ side files, recursive directory creation, `write_dwarf_index`, CLI command registration, main-thread detection, and optionally `scoped_mmap`.
- Integration role:
  - Store path: `index_cache_store_context` snapshots build IDs and directory, validates prerequisites, then `store()` calls `write_dwarf_index(..., GDB_INDEX)`.
  - Lookup path: `index_cache::lookup_gdb_index` maps an on-disk cache file into memory and returns an `array_view`.
  - User control: `INIT_GDB_FILE(index_cache)` registers maintenance/UI commands and initializes default cache dir.
- Risks:
  - Cache writes are disabled if either objfile or DWZ file lacks a build ID; caching is all-or-nothing for that target.
  - Lookup only supports `.gdb-index` (`INDEX4_SUFFIX`), not `.debug_names`; cache policy is format-specific.
  - The store context depends on being constructed on the main thread; misuse elsewhere trips `gdb_assert`.
- Study notes: stats counters are not updated here; readers elsewhere must call `hit()` / `miss()`. The “show index-cache” path tweaks formatting via `in_show_index_cache_command`.

## `sources/binutils-gdb/gdb/dwarf2/index-cache.h`
- Purpose: declarations for DWARF index cache storage/lookup and the resource lifetime model for cached index blobs.
- Important symbols:
  - `index_cache_resource`: polymorphic RAII base for mapped/allocated cached index backing storage.
  - `index_cache_store_context`: captures `enabled`, directory, `dwarf2_per_bfd*`, objfile build ID, and optional DWZ build ID for deferred store.
  - `index_cache`: mutable cache manager with directory, enabled flag, lookup, and hit/miss counters.
  - `global_index_cache`: global instance.
- Dependencies: `gdb::array_view`, `std::unique_ptr`, `std::optional`, `bfd_build_id`, and `dwarf2_per_bfd`.
- Integration role: separates main-thread capture from later background write execution; also provides a uniform lookup API returning memory plus its owner object.
- Risks:
  - `lookup_gdb_index` returns a view whose lifetime depends entirely on `index_cache_resource_up`; callers must preserve that object.
  - Hit/miss accounting is manual and conditional on `enabled()`, so disabled-cache behavior can mask read attempts.
- Study notes: `index_cache` befriends `index_cache_store_context`, so the context directly snapshots otherwise-private state instead of using a stable immutable config object.

## `sources/binutils-gdb/gdb/dwarf2/index-common.c`
- Purpose: shared hashing helpers for both reading and writing index formats.
- Important symbols:
  - `mapped_index_string_hash(int index_version, const void *p)`: GDB index string hash; lowercases only for version `>= 5`.
  - `dwarf5_djb_hash(const char *)` and overload for `std::string_view`: DWARF-5 `.debug_names` hash.
- Dependencies: `c_tolower`, `hashval_t`, and fixed-width integer types from the included header stack.
- Integration role: stabilizes on-disk hash semantics independent of any generic symbol hash macro changes elsewhere in GDB.
- Risks:
  - Both DWARF-5 hash functions explicitly ignore UTF-8 case-folding correctness; non-ASCII names may hash non-compliantly.
- Study notes: `mapped_index_string_hash` is intentionally version-sensitive because index v5 canonicalizes case differently.

## `sources/binutils-gdb/gdb/dwarf2/index-common.h`
- Purpose: shared constants and function declarations for DWARF/GDB index handling.
- Important symbols/configuration:
  - File suffixes: `INDEX4_SUFFIX` (`.gdb-index`), `INDEX5_SUFFIX` (`.debug_names`), `DEBUG_STR_SUFFIX` (`.debug_str`).
  - `offset_type = uint32_t`: all index offsets are fixed 32-bit, architecture-independent.
  - Hash declarations for mapped index strings and DWARF-5 DJB hashing.
- Dependencies: `hashtab.h`.
- Integration role: centralizes format-level constants used by cache lookup, index writing, and presumably readers.
- Risks:
  - `offset_type` hard-limits `.gdb-index` size; downstream writers must detect overflow explicitly.
- Study notes: the comment makes format compatibility the reason hashing cannot simply reuse generic symbol hash helpers.

## `sources/binutils-gdb/gdb/dwarf2/index-write.c`
- Purpose: full DWARF index writer for both legacy `.gdb-index` and DWARF-5 `.debug_names`/`.debug_str`, plus the `save gdb-index` CLI command and a self-test.
- Important symbols:
  - `data_buf`: append/write abstraction for binary section construction, with ULEB128 and endian-aware integer emission.
  - `mapped_symtab` / `symtab_index_entry`: deduplicating hash table for `.gdb-index` symbol-to-CU mappings, with deterministic re-sort to make output stable across thread counts.
  - `write_hash_table`, `write_address_map`, `write_shortcuts_table`, `write_gdbindex_1`: `.gdb-index` serialization pipeline.
  - `debug_names`: DWARF-5 name index builder, including abbreviation synthesis, entry pool construction, parent offset patching, and `.debug_str` augmentation via `debug_str_lookup`.
  - `index_wip_file`: temp-file + rename wrapper for crash-safe output.
  - Top-level `write_dwarf_index(...)`: validates prerequisites, chooses format, emits main and optional DWZ side index files.
  - CLI path: `save_gdb_index_command`, option parsing for `-dwarf-5`, completer, `INIT_GDB_FILE(dwarf_index_write)`.
- Dependencies: cooked index infrastructure, CU/type-unit metadata, DWZ support, address maps, DWARF tag helpers, Ada name encoding, option/CLI framework, file utilities, endian helpers, and selftest infrastructure.
- Integration role:
  - Consumes `dwarf2_per_bfd->index_table->index_for_writing()` as the canonical cooked symbol source.
  - Produces either cacheable/build-id-keyed files or user-requested files via `save gdb-index`.
  - Handles split DWARF/DWZ and foreign type units, with stricter support in `.debug_names` than `.gdb-index`.
- Risks:
  - `.gdb-index` generation hard-fails on foreign/skeletonless type units; users must switch to DWARF-5 output for such inputs.
  - Many correctness assumptions are enforced by `gdb_assert`, so malformed internal state may abort in debug builds rather than degrade gracefully.
  - `debug_names::index_key_hasher` hashes only `tag`, `flags`, and `lang`, omitting `kind` and `has_parent`; equality still disambiguates, so correctness is preserved, but collision rate can grow.
  - `file_write` error string `"couldn't data write to file"` looks malformed, suggesting long-lived copy text debt.
- Study notes:
  - Output determinism is a repeated design goal: symbol buckets are sorted, hash tables rebuilt, CU lists ordered, and `.debug_names` name buckets sorted by CU/DIE/flags.
  - `.debug_names` intentionally writes `bucket_count = 0`; comment says GDB does not use the standard hash table because canonicalization is broken.
  - Self-test only covers size overflow handling in `write_gdbindex_1`, not semantic output validation.

## `sources/binutils-gdb/gdb/dwarf2/index-write.h`
- Purpose: public declaration for DWARF index file generation.
- Important symbols:
  - `write_dwarf_index(dwarf2_per_bfd *, const char *dir, const char *basename, const char *dwz_basename, dw_index_kind index_kind)`.
- Dependencies: `dwarf2/read.h` for `dwarf2_per_bfd`, `dwarf2/public.h` for `dw_index_kind`.
- Integration role: used by cache code and the CLI command implementation to materialize on-disk index artifacts.
- Risks: the API expects basename-only naming inputs and a valid output directory; validation happens in the implementation, not at the type boundary.
- Study notes: `dw_index_kind` is the only format selector; the writer decides suffixes internally.

## `sources/binutils-gdb/gdb/dwarf2/leb.c`
- Purpose: low-level DWARF scalar decoding helpers for LEB128, initial unit length, and variable-size offsets.
- Important symbols:
  - `read_unsigned_leb128`, `read_signed_leb128`: sequential decoders returning value plus bytes consumed.
  - `read_initial_length`: handles standard 32-bit, DWARF64 escape (`0xffffffff`), and optional IRIX nonstandard 64-bit length encoding.
  - `read_offset`: reads 4- or 8-byte offsets and throws `internal_error` on unsupported sizes.
- Dependencies: BFD byte readers and GDB error machinery.
- Integration role: foundational parsing utilities reused by line-table parsing and broader DWARF section readers.
- Risks:
  - No explicit overflow checking in LEB decoding loops; behavior relies on `ULONGEST` width and producer sanity.
  - `read_offset` is intentionally strict; any unexpected `offset_size` is treated as an internal bug.
- Study notes: the IRIX compatibility path is preserved behind `handle_nonstd`, showing GDB still carries legacy producer support here.

## `sources/binutils-gdb/gdb/dwarf2/leb.h`
- Purpose: inline byte/offset/string readers and declarations for out-of-line LEB and length helpers.
- Important symbols:
  - Inline fixed-width readers: `read_1_byte`, `read_2_bytes`, `read_3_bytes`, `read_4_bytes`, `read_8_bytes`, and signed variants.
  - `read_initial_length`, `read_offset`, `read_signed_leb128`, `read_unsigned_leb128`.
  - `read_n_bytes`: currently just returns the original buffer under `HOST_CHAR_BIT == 8`.
  - `read_direct_string`: returns inline C-string pointer or `NULL` for empty string, reporting consumed bytes.
- Dependencies: BFD accessors, host char width assumption, string APIs.
- Integration role: compact parsing interface used heavily in DWARF readers like line-header and line-program decoding.
- Risks:
  - `read_direct_string` maps empty strings to `NULL`, so callers must distinguish “empty string” from absent data intentionally.
  - The code assumes 8-bit host chars via `gdb_assert`; nonstandard hosts are unsupported here.
- Study notes: comments document historical DWARF draft behavior and old SGI format support, which explains some otherwise unusual APIs.

## `sources/binutils-gdb/gdb/dwarf2/line-header.c`
- Purpose: parser and helper logic for DWARF `.debug_line` statement program headers and file/include directory tables.
- Important symbols:
  - `line_header::add_include_dir`, `add_file_name`, `file_file_name`: table population and path-resolution helpers.
  - `read_checked_initial_length_and_offset`: validates line-table header length format against the CU header and sets effective offset size.
  - `read_formatted_entries`: DWARF-5 parser for formatted directory/file tables using `DW_LNCT_*` content descriptors and `DW_FORM_*` payload forms.
  - `dwarf_decode_line_header(...)`: top-level decoder returning `line_header_up`.
  - `file_entry::symtab`: lazily creates/returns the `symtab` for a source file within a CU.
- Dependencies: unit header metadata, LEB readers, `dwarf2_per_objfile::read_line_string`, complaint/error framework, path helpers, and symbol-building APIs.
- Integration role:
  - Bridges raw `.debug_line` bytes into a structured `line_header`.
  - Supplies file path resolution and per-file symtab creation used later by the line program decoder and CU builder.
- Risks:
  - DWARF-5 formatted-entry parser ignores some forms/content types beyond current needs; unknown content types only trigger complaints.
  - Header integrity is strict: if parsed bytes do not match advertised `header_length`, decoding errors out.
  - Segment selector sizes other than zero are rejected outright.
- Study notes:
  - Indexing semantics are version-sensitive throughout: directories/files are 1-based before DWARF 5 and 0-based in DWARF 5+.
  - `file_file_name` resolves relative paths in stages: file entry dir, then CU `comp_dir`.

## `sources/binutils-gdb/gdb/dwarf2/line-header.h`
- Purpose: declarations for parsed `.debug_line` header state and file table entries.
- Important symbols:
  - `dir_index`, `file_name_index`: explicitly document DWARF version-dependent base indexing.
  - `file_entry`: stores path/name metadata, source timestamps/length, and lazy symtab association.
  - `line_header`: owns version/config fields, directory/file tables, opcode metadata, statement-program bounds, and comp_dir context.
  - Helpers: `include_dir_at`, `file_name_at`, `is_valid_file_index`, `file_file_name`, `comp_dir`.
  - `dwarf_decode_line_header(...)`: parser entry point.
- Dependencies: `dwarf2/section.h`, `std::unique_ptr`, section/offset types, and forward declarations for CU/objectfile types.
- Integration role: the decoded header is the shared context consumed by `dwarf_decode_lines` and file/symtab management.
- Risks:
  - `file_entry::name` and include-dir pointers are observing only; lifetime depends on the backing `.debug_line` buffer staying valid.
  - Indexing helper correctness depends on callers respecting DWARF-version-aware APIs instead of directly indexing vectors.
- Study notes: `file_names()` is exposed only for version-agnostic iteration; random access should go through `file_name_at`.

## `sources/binutils-gdb/gdb/dwarf2/line-program.c`
- Purpose: interpreter for DWARF line number programs that records source line mappings into GDB’s symbol/build structures.
- Important symbols:
  - `lnp_state_machine`: encapsulates DWARF line-state registers (`address`, `file`, `line`, `op_index`, flags, discriminator) plus GDB-specific tracking for coalescing and file transitions.
  - Opcode handlers: `handle_set_address`, `handle_advance_pc`, `handle_special_opcode`, `handle_set_file`, `handle_const_add_pc`, `handle_fixed_advance_pc`, `handle_copy`, `handle_end_sequence`, `handle_set_prologue_end`, `handle_set_epilogue_begin`.
  - Recording helpers: `record_line_p`, `record_line_1`, `finish_line`, `record_line`.
  - `dwarf_find_and_extend_inline_block_range`: post-processes inline block end ranges using line-table transitions.
  - `dwarf_decode_lines(...)`: main bytecode loop over standard and extended opcodes.
- Dependencies: parsed `line_header`, CU/buildsym machinery, architecture hook `gdbarch_adjust_dwarf2_line`, complaints, filename formatting, block/inline metadata.
- Integration role:
  - Converts `.debug_line` programs into actual line table entries on the CU’s builder.
  - Uses architecture callbacks for address adjustment and producer heuristics (`producer_is_gcc`, `producer_is_codewarrior`) for behavior quirks.
  - Interacts with inline-block range bookkeeping to refine block ends.
- Risks:
  - Line coalescing is heuristic, especially around discriminators and prologue detection; comments acknowledge tradeoffs tied to PR 17276 and GCC behavior.
  - Some malformed or GC-affected line programs are tolerated by suppressing recording until `DW_LNE_end_sequence`; this avoids noise but can drop mappings.
  - Unknown standard opcodes are skipped based on `standard_opcode_lengths`; bad headers can desynchronize parsing.
- Study notes:
  - The decoder preserves compatibility by still calling `record_line(true)` when a sequence ends abnormally.
  - Address `0`, `-1`, or `-2` after relocation handling is treated as linker-GC fallout in certain cases and disables recording for that sequence.
  - Same-address, cross-file `is_stmt` handling is explicitly optimized to avoid losing useful breakpoint sites.

## `sources/binutils-gdb/gdb/dwarf2/line-program.h`
- Purpose: declaration for DWARF line program decoding.
- Important symbols:
  - `dwarf_decode_lines(struct dwarf2_cu *cu, unrelocated_addr lowpc)`.
- Dependencies: `dwarf2_cu` and `unrelocated_addr`.
- Integration role: public entry used after `line_header` parsing to populate CU line tables from the statement program.
- Risks: the API assumes `cu->line_header` is already decoded and valid; that precondition is only documented in comments.
- Study notes: `lowpc` is only advisory and may be `0`; the implementation uses it for GC-address sanity checks.
