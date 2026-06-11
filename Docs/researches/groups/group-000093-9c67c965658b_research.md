## `sources/binutils-gdb/bfd/coffgen.c`
Purpose: generic COFF object-file support shared across BFD backends, with explicit separation from target-specific behavior. It covers COFF object recognition/loading, section creation, symbol/relocation/lineno I/O, symbol normalization/mangling for output, debug-line lookup, cached-info cleanup, and COFF-specific section GC.

Important symbols and flows:
- `make_a_section_from_file` maps `internal_scnhdr` to `asection`, resolves long section names, applies `bfd_coff_*_hook` callbacks, and optionally compresses/decompresses DWARF-like debug sections.
- `coff_object_p` and `coff_real_object_p` read headers, validate optional header size, set file flags, install `tdata`, swap section headers, and build BFD sections.
- Symbol-table APIs: `coff_get_symtab_upper_bound`, `coff_canonicalize_symtab`, `_bfd_coff_internal_syment_name`, `coff_get_normalized_symtab`, `_bfd_coff_get_external_symbols`, `_bfd_coff_read_string_table`, `_bfd_coff_free_symbols`.
- Output-side symbol rewriting: `coff_renumber_symbols`, `coff_mangle_symbols`, `coff_write_symbol`, `coff_write_alien_symbol`, `coff_write_native_symbol`, `coff_write_symbols`, `coff_write_linenumbers`.
- Relocation helpers: `bfd_coff_read_internal_relocs`, `coff_get_reloc_upper_bound`.
- Debug lookup: `coff_find_nearest_line_with_names`, `coff_find_nearest_line`, `coff_find_inliner_info`.
- GC/link support: `_bfd_coff_gc_sections`, mark/sweep helpers, `_bfd_coff_section_already_linked`, `_bfd_coff_group_name`.

Dependencies and integration:
- Heavy use of BFD core allocation/I/O/error APIs, COFF backend hooks (`bfd_coff_*`), ELF/DWARF helpers, stab helpers, hash tables, PE-specific COMDAT handling, and compression helpers from `compress.c`.
- Integration point between raw COFF disk data and normalized in-memory BFD sections/symbols; backends customize behavior through hooks rather than editing this file.

Risks:
- Many correctness branches depend on target hooks; wrong hook behavior can silently corrupt symbol values, section flags, or relocation interpretation.
- Several legacy-format edge cases are defended with ad hoc checks; malformed aux counts, string offsets, `.debug` offsets, and relocation indices remain high-risk fuzzing surfaces.
- Symbol rewriting is stateful and order-sensitive (`C_FILE`, `.bf`, weak externals, section symbols), so subtle reordering bugs can break output symbol tables.
- GC and nearest-line logic mix COFF, DWARF, stabs, and rebasing heuristics; easy area for stale-cache or off-by-one issues.

Study notes:
- Read this as the COFF “orchestration” layer: parse file -> normalize sections/symbols -> link/write -> query debug info.
- The long-name handling has two encodings: classic decimal `/123` and LLVM base64 `//...`.
- Compression support is opt-in and limited to debug-like sections named `.debug_*`, `.zdebug_*`, `.gnu.debuglto_.debug_*`, `.gnu.linkonce.wi.*`.

## `sources/binutils-gdb/bfd/cofflink.c`
Purpose: COFF backend linker implementation. It adds COFF object/archive symbols to the linker hash table, performs final COFF output emission, relocates input sections, handles PE-specific directives, and writes global/local symbol tables plus relocations/line numbers.

Important symbols and flows:
- Hash-table setup: `_bfd_coff_link_hash_newfunc`, `_decoration_hash_newfunc`, `_bfd_coff_link_hash_table_init`, `_bfd_coff_link_hash_table_create`, `_bfd_coff_debug_merge_hash_newfunc`.
- Symbol ingestion: `_bfd_coff_link_add_symbols`, `coff_link_add_object_symbols`, `coff_link_check_archive_element`, `coff_link_add_symbols`.
- Final link driver: `_bfd_coff_final_link` computes file positions, counts relocs/linenos, allocates work buffers, streams input BFDS through `_bfd_coff_link_input_bfd`, then writes globals, relocs, stabs strings, and final string table.
- Input-object integration: `_bfd_coff_link_input_bfd` filters/rewrites symbols, fixes aux references, relocates line numbers, relocates contents, and records reloc symbol fixups for later global-symbol emission.
- Global symbol output: `_bfd_coff_write_global_sym`, `_bfd_coff_write_task_globals`.
- Reloc-only link orders: `_bfd_coff_reloc_link_order`.
- Generic relocation engine: `_bfd_coff_generic_relocate_section`.
- PE `.drectve` processing: `process_embedded_commands`, with `-attr`, `-heap`, `-stack`, `-aligncomm`.

Dependencies and integration:
- Depends on `coffgen.c` services for reading external symbols/relocs/string tables and on backend hooks such as `_bfd_coff_adjust_symndx`, `bfd_coff_relocate_section`, `bfd_coff_rtype_to_howto`.
- Uses BFD generic linker/hash infrastructure, PE metadata (`pe_data`), stabs merging, and section/link-order machinery.
- Acts as the bridge from normalized per-object COFF data to final linked COFF output.

Risks:
- `_bfd_coff_link_input_bfd` is dense and highly stateful: symbol stripping, aux-index rewriting, `.bf` chaining, `C_FILE` fixing, and reloc symbol remapping all interact.
- Relocatable-link path keeps deferred global reloc indices via `rel_hashes`; bugs here can produce bad relocation symbol indices late in the link.
- PE special cases are embedded throughout: section symbols, weak externals, `.drectve`, COMDAT/string pooling, relocation overflow encoding.
- Debug-type deduplication for `C_ENTAG`/`C_STRTAG`/`C_UNTAG` is heuristic and only compares visible structure/element info from this file.

Study notes:
- Read in two passes: first symbol-table construction and bookkeeping, then section-content relocation/output.
- `h->indx` has sentinel meanings: `-1` unseen, `-2` must-write-later global, `-3` discarded/loaded-archive special case.
- The file is linker-policy heavy, unlike `coffgen.c`, which is more format-normalization heavy.

## `sources/binutils-gdb/bfd/coffswap.h`
Purpose: inline/headerized generic COFF swapping routines between external on-disk structs and internal BFD structs. It exists as a header because exact struct layout and field widths are CPU/backend dependent.

Important symbols/configuration:
- Overridable `GET_*`/`PUT_*` macros abstract field width/endian differences for file headers, optional headers, section headers, relocs, symbols, aux entries, and line numbers.
- Swap functions:
  - Relocs: `coff_swap_reloc_in`, `coff_swap_reloc_out`, plus TICOFF v0 variants.
  - File header: `coff_swap_filehdr_in/out`.
  - Symbols and aux entries: `coff_swap_sym_in/out`, `coff_swap_aux_in/out`.
  - Line numbers: `coff_swap_lineno_in/out`.
  - Optional header: `coff_swap_aouthdr_in/out`.
  - Section header: `coff_swap_scnhdr_in/out`.
- Hooks like `COFF_ADJUST_*_PRE/POST` let backends patch behavior around generic swapping.
- Overflow guards in `coff_swap_scnhdr_out` clamp section reloc/lineno counts to format maxima and emit errors/warnings.

Dependencies and integration:
- Requires prior inclusion of `coff/internal.h` and a CPU-specific COFF header so `FILHDR`, `SYMENT`, `AUXENT`, `SCNHDR`, `AOUTHDR`, `RELOC`, `LINENO` match the target.
- Used by readers/writers in `coffgen.c`, `cofflink.c`, and backend-specific COFF code to centralize byte-order and layout conversion.

Risks:
- This file assumes matching constant sizes (`SYMNMLEN == E_SYMNMLEN`, etc.); mismatches are compile-time hard errors, not recoverable behavior.
- Many semantics are class/type dependent (`C_FILE`, `C_STAT`, `ISFCN`, `ISTAG`), so bad symbol classification upstream propagates into wrong aux decoding.
- Section-header overflow handling can return `0` from `coff_swap_scnhdr_out`, signaling write failure after partially filling the external struct.

Study notes:
- Treat this as the ABI boundary for COFF structs.
- The generic routines are intentionally macro-driven; backend ports customize by overriding width/access macros or `COFF_ADJUST_*` hooks rather than duplicating swap code.

## `sources/binutils-gdb/bfd/compress.c`
Purpose: generic compressed-section support in BFD, especially for debug sections. It supports zlib everywhere and zstd when configured, plus both GNU `.zdebug_*` and ELF `SHF_COMPRESSED` styles.

Important symbols and flows:
- Compression type enums and name mapping: `bfd_get_compression_algorithm`, `bfd_get_compression_algorithm_name`.
- Header handling: `bfd_update_compression_header`, `bfd_check_compression_header`, `bfd_get_compression_header_size`.
- Objcopy-style section conversion helpers: `bfd_convert_section_setup`, `bfd_convert_section_contents`.
- Core compression/decompression paths: `decompress_contents`, `bfd_compress_section_contents`, `bfd_get_full_section_contents`.
- Status/metadata probes: `bfd_is_section_compressed_info`, `bfd_is_section_compressed`, `bfd_init_section_decompress_status`, `bfd_init_section_compress_status`, `bfd_compress_section`.

Dependencies and integration:
- Uses `zlib.h` unconditionally and `zstd.h` under `HAVE_ZSTD`.
- Integrates with BFD section metadata (`compress_status`, `compressed_size`, `size`, `alignment_power`, `SEC_IN_MEMORY`) and ELF-specific flags/headers when `OBJ_MAYBE_ELF` is enabled.
- `coffgen.c` calls into this layer when handling debug sections during section creation.

Risks:
- Compression is deliberately skipped if output would not be smaller; callers must not assume requested compression changes representation.
- The code mutates section metadata during read/decompress flows; misuse of `compress_status`, `size`, or `rawsize` would easily desynchronize contents vs. header state.
- GNU `.zdebug_*` and ELF `SHF_COMPRESSED` formats are both supported, with different headers and rename rules.
- Some safety checks are present for insane sizes, corrupt headers, and zlib size representability, but compressed input remains a classic attack surface.

Study notes:
- The central idea is “logical contents are always uncompressed when handed to consumers”; compression is mostly an I/O/storage concern.
- `bfd_get_full_section_contents` is the main consumer-facing API: it hides compressed vs. uncompressed storage.
- Name conversion helpers are part of the public compressed-debug-section behavior, not just cosmetic renaming.

## `sources/binutils-gdb/bfd/config.in`
Purpose: autoheader-generated template for `config.h` in BFD. It defines feature-test macros and build-time capability toggles, but contains no executable logic.

Important configuration:
- Host/library capabilities: many `HAVE_*` and `HAVE_DECL_*` probes for libc/system calls, headers, `/proc` structures, `mmap`, visibility, `iconv`, `zstd`, Windows headers, large-file support.
- Package/build toggles: `ENABLE_NLS`, `ENABLE_CHECKING`, `DEFAULT_LD_Z_SEPARATE_CODE`, `USE_MMAP`, `USE_BINARY_FOPEN`, `USE_64_BIT_ARCHIVE`, `USE_SECUREPLT`, `USE_MINGW64_LEADING_UNDERSCORES`.
- Type/ABI sizing: `SIZEOF_INT`, `SIZEOF_LONG`, `SIZEOF_LONG_LONG`, `SIZEOF_OFF_T`, `SIZEOF_VOID_P`, `WORDS_BIGENDIAN`.
- Feature-test namespace macros: `_GNU_SOURCE`, `_ALL_SOURCE`, `_POSIX_PTHREAD_SEMANTICS`, `__EXTENSIONS__`, `_DARWIN_USE_64_BIT_INODE`, `_FILE_OFFSET_BITS`, `_LARGE_FILES`.

Dependencies and integration:
- Included before system headers; it explicitly errors on glibc if `config.h` inclusion order is wrong.
- Downstream files like `compress.c` rely on toggles such as `HAVE_ZSTD`; platform-specific BFD code will depend on many other probes.

Risks:
- Since this is a template, actual behavior depends entirely on generated `config.h`; reading this file alone does not reveal enabled features.
- Incorrect configure results can materially change ABI assumptions, compression support, and file-offset handling across BFD.

Study notes:
- This file is useful as a map of portability axes, not as a source of runtime behavior.
- For this work item, the most relevant visible coupling is `HAVE_ZSTD` for `compress.c` and the early-include contract for all C sources.
