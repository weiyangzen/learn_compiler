## `sources/elfutils/libelf/elf32_updatefile.c`
- Purpose: emits modified 32-bit ELF state back to disk, either through an mmap-backed path (`__elf32_updatemmap`) or `pwrite` path (`__elf32_updatefile`), after layout has already been computed.
- Important symbols: `compare_sections`/`sort_sections` order sections by `sh_offset`, `sh_size`, then index; `fill_mmap` and `fill` write `__libelf_fill_byte` into gaps; `__elf_xfctstom[...]` performs host/file byte-order conversion when `change_bo` is set.
- Dependencies/integration: relies on `Elf`, `Elf_Scn`, `Elf_Data_List`, dirty flags, `__elf_getphdrnum_rdlock`, `elf_typesize`, `__libelf_type_align`, `pwrite_retry`, `msync`, and the section/header state assembled by `elf_update` + `elf32_updatenull`.
- Risks/study notes: overlap handling is intentionally permissive and may overwrite earlier section data; many branches depend on subtle ownership rules (`ELF_F_MALLOCED`, copied shdr/data buffers); mmap mode has extra hazards around in-place moves, alignment, and preserving section headers before writes.

## `sources/elfutils/libelf/elf32_updatenull.c`
- Purpose: recomputes canonical ELF layout and metadata without writing anything, returning final file size for 32-bit objects via `__elf32_updatenull_wrlock`.
- Important symbols: `default_ehdr` normalizes ELF ident/version/class/data fields and sets `change_bop`; section iteration fixes `sh_entsize`, `sh_addralign`, `d_off`, `sh_offset`, `sh_size`, and extended-count encodings (`e_shnum == 0`, section 0 `sh_size`).
- Dependencies/integration: uses `elf-knowledge.h` (`SH_ENTSIZE_HASH`), `update_if_changed`, `elf_typesize`, `__libelf_set_rawdata_wrlock`, `__elf_getdata_rdlock`, `__elfw2(...get*hdr_wrlock)` helpers, and `ELF_F_LAYOUT` to switch between caller-specified and library-generated layout.
- Risks/study notes: this is the layout authority for later write paths, so any bug here propagates to both mmap and file writes; compressed-section handling forces `sh_addralign` to `ELF_T_CHDR` alignment; validation is strict unless `ELF_F_PERMISSIVE` is set.

## `sources/elfutils/libelf/elf32_xlatetof.c`
- Purpose: public conversion entrypoint from in-memory to on-file representation for 32-bit ELF data (`elf32_xlatetof`).
- Important symbols: validates `src/dest`, `d_type`, record sizing from `__libelf_type_sizes`, destination capacity, and `encode`; uses `memmove` for same-endian copies and `__elf_xfctstom[...]` for byte swapping/conversion.
- Dependencies/integration: note records (`ELF_T_NHDR`, `ELF_T_NHDR8`) are treated specially because they are not fixed-record arrays; exported via `INTDEF`.
- Risks/study notes: assumes memory and file sizes are identical for all supported types; callers must pre-size `dest` correctly.

## `sources/elfutils/libelf/elf32_xlatetom.c`
- Purpose: inverse of `elf32_xlatetof`, converting file representation into native in-memory representation for 32-bit data.
- Important symbols: same validation structure as `xlatetof`; calls `__elf_xfctstom[...]` with the last argument `0` to indicate file-to-memory conversion.
- Dependencies/integration: shares the same type-size table and same-endian fast path; exported as `elf32_xlatetom`.
- Risks/study notes: same “memory size == file size” assumption underpins overlap safety and single-function conversion reuse.

## `sources/elfutils/libelf/elf64_checksum.c`
- Purpose: 64-bit instantiation wrapper for shared checksum logic.
- Important symbols/config: sets `LIBELFBITS 64` and includes `elf32_checksum.c`; the actual algorithm is not visible in this prompt.
- Dependencies/integration: build-time macro templating is the mechanism for 32/64-bit reuse.
- Risks/study notes: any checksum behavior differences must come from macro expansion or included shared code, not this wrapper itself.

## `sources/elfutils/libelf/elf64_fsize.c`
- Purpose: 64-bit wrapper for shared file-size computation logic.
- Important symbols/config: only defines `LIBELFBITS 64` and includes `elf32_fsize.c`; the implementation body is outside this prompt.
- Dependencies/integration: participates in the library’s “single source + bitness macro” pattern.
- Risks/study notes: no standalone logic here; study the included shared source for actual behavior.

## `sources/elfutils/libelf/elf64_getchdr.c`
- Purpose: 64-bit wrapper for shared compressed-section-header access logic.
- Important symbols/config: `#define LIBELFBITS 64` + include of `elf32_getchdr.c`.
- Dependencies/integration: exposes the 64-bit specialization of code shared with 32-bit builds.
- Risks/study notes: behavior is entirely inherited from the included template.

## `sources/elfutils/libelf/elf64_getehdr.c`
- Purpose: 64-bit wrapper for ELF-header access logic.
- Important symbols/config: `LIBELFBITS 64` + include of `elf32_getehdr.c`.
- Dependencies/integration: macro-templated export for 64-bit APIs.
- Risks/study notes: standalone file contributes no additional checks or policy.

## `sources/elfutils/libelf/elf64_getphdr.c`
- Purpose: 64-bit wrapper for program-header access logic.
- Important symbols/config: `LIBELFBITS 64` + include of `elf32_getphdr.c`.
- Dependencies/integration: part of the bitness-template system.
- Risks/study notes: no unique logic visible here.

## `sources/elfutils/libelf/elf64_getshdr.c`
- Purpose: 64-bit wrapper for section-header access logic.
- Important symbols/config: `LIBELFBITS 64` + include of `elf32_getshdr.c`.
- Dependencies/integration: shared implementation reuse.
- Risks/study notes: actual semantics are in the included 32-bit template file.

## `sources/elfutils/libelf/elf64_newehdr.c`
- Purpose: 64-bit wrapper for new-ELF-header creation logic.
- Important symbols/config: `LIBELFBITS 64` + include of `elf32_newehdr.c`.
- Dependencies/integration: builds the 64-bit API surface from shared source.
- Risks/study notes: this file itself is only a template instantiation point.

## `sources/elfutils/libelf/elf64_newphdr.c`
- Purpose: 64-bit wrapper for new-program-header creation logic.
- Important symbols/config: `LIBELFBITS 64` + include of `elf32_newphdr.c`.
- Dependencies/integration: shared-source specialization.
- Risks/study notes: no standalone behavior.

## `sources/elfutils/libelf/elf64_offscn.c`
- Purpose: 64-bit wrapper for offset-to-section lookup logic.
- Important symbols/config: `LIBELFBITS 64` + include of `elf32_offscn.c`.
- Dependencies/integration: part of the shared templated codebase.
- Risks/study notes: actual algorithm is not visible here.

## `sources/elfutils/libelf/elf64_updatefile.c`
- Purpose: 64-bit wrapper for the shared update/write implementation.
- Important symbols/config: `LIBELFBITS 64` + include of `elf32_updatefile.c`.
- Dependencies/integration: the large write-path logic in `elf32_updatefile.c` is reused for ELF64 through macros.
- Risks/study notes: 64-bit behavior is mostly governed by macro-expanded field/type names in the shared file.

## `sources/elfutils/libelf/elf64_updatenull.c`
- Purpose: 64-bit wrapper for shared layout recomputation logic.
- Important symbols/config: `LIBELFBITS 64` + include of `elf32_updatenull.c`.
- Dependencies/integration: provides the 64-bit version of `updatenull`.
- Risks/study notes: no logic beyond macro instantiation.

## `sources/elfutils/libelf/elf64_xlatetof.c`
- Purpose: 64-bit wrapper for memory-to-file translation logic.
- Important symbols/config: `LIBELFBITS 64` + include of `elf32_xlatetof.c`.
- Dependencies/integration: shared translator template.
- Risks/study notes: all semantics live in the included source.

## `sources/elfutils/libelf/elf64_xlatetom.c`
- Purpose: 64-bit wrapper for file-to-memory translation logic.
- Important symbols/config: `LIBELFBITS 64` + include of `elf32_xlatetom.c`.
- Dependencies/integration: shared translator template.
- Risks/study notes: no local behavior.

## `sources/elfutils/libelf/elf_begin.c`
- Purpose: central descriptor-construction path for ELF files, archives, clones of archive members, and empty writable descriptors.
- Important symbols: `file_read_elf`, `file_read_ar`, `read_file`, `read_unmmaped_file`, `dup_elf`, `write_file`, `elf_begin`; `get_shnum` handles normal and extended section counts directly from file data with endian/alignment fixes.
- Dependencies/integration: depends heavily on `allocate_elf`, `determine_kind`, `pread_retry`, `mmap`, `rwlock_*`, archive header parsing, and shared struct layout assumptions between `elf`, `elf32`, and `elf64`.
- Risks/study notes: this file encodes most lifetime/ownership policy; archive support is stateful and lock-sensitive; direct mmap use is conditional on host endianness/alignment and writable mode, otherwise headers are copied and converted.

## `sources/elfutils/libelf/elf_clone.c`
- Purpose: allocates a shallow “empty” clone descriptor for an existing `Elf`.
- Important symbols: only `ELF_C_EMPTY` is supported; `allocate_elf` is called with the original descriptor’s file/mapping metadata and section-capacity size.
- Dependencies/integration: preserves class/kind/parent references structurally, but does not copy sections, headers, or data; marks the new descriptor dirty and sets a default section growth increment.
- Risks/study notes: the `// XXX TODO handle ELF_C_READ/WRITE etc` comment shows the API is intentionally incomplete; callers expecting a deep semantic clone will not get one.

## `sources/elfutils/libelf/elf_cntl.c`
- Purpose: control hook for forcing file contents resident (`ELF_C_FDREAD`) or disabling further fd use (`ELF_C_FDDONE`).
- Important symbols: `elf_cntl`, `__libelf_readall`; `ELF_C_FDREAD` intentionally falls through into `ELF_C_FDDONE`.
- Dependencies/integration: mutates `elf->fildes` under write lock, which changes later behavior in read/write paths.
- Risks/study notes: after `ELF_C_FDDONE`, lazy readers must rely on already-loaded or mmapped data; invalid commands set `ELF_E_INVALID_CMD`.

## `sources/elfutils/libelf/elf_compress.c`
- Purpose: implements modern ELF section compression/decompression using ELF `Chdr` headers, with zlib always and zstd conditionally available.
- Important symbols/config: `__libelf_compress`, `__libelf_decompress`, `__libelf_decompress_elf`, `__libelf_reset_rawdata`, `elf_compress`; build flags `USE_ZSTD`/`USE_ZSTD_COMPRESS`; zlib uses streaming `deflate`/`inflate`, zstd uses `ZSTD_*Ctx`.
- Dependencies/integration: works on section `Elf_Data` streams via `elf_getdata`, `gelf_getehdr`, `gelf_getchdr`, `gelf_xlatetof`, `__libelf_data_type`; updates `sh_size`, `sh_addralign`, `SHF_COMPRESSED`, rawdata/data-list caches, and `zdata_base`.
- Risks/study notes: operation is forbidden for `SHF_ALLOC`, `SHT_NULL`, and `SHT_NOBITS`; compression may bail out with `(void *) -1` when not worth it; `__libelf_reset_rawdata` invalidates prior converted data structures and is a key state-reset point to understand.

## `sources/elfutils/libelf/elf_compress_gnu.c`
- Purpose: supports legacy GNU-style `"ZLIB"` section compression format, separate from ELF `SHF_COMPRESSED`.
- Important symbols: `elf_compress_gnu`; the on-disk header is `"ZLIB"` plus an 8-byte big-endian uncompressed size; compression always delegates to zlib through `__libelf_compress`.
- Dependencies/integration: reuses `__libelf_decompress`, `__libelf_reset_rawdata`, `__libelf_data_type`; unlike standard ELF compression it does not set `SHF_COMPRESSED` or preserve explicit compression metadata beyond `sh_size`.
- Risks/study notes: detection is heuristic on inflate path; GNU-compressed sections cannot coexist with `SHF_ALLOC` or already-standard-compressed sections; alignment/type recovery on decompression is weaker than the standard ELF `Chdr` path.

## `sources/elfutils/libelf/elf_end.c`
- Purpose: final destructor/reference-release path for `Elf` descriptors, including archive-child relationships, section data, mapped memory, and cached raw chunks.
- Important symbols: `elf_end`, `free_chunk`; handles refcounts, archive child unlinking, `eu_search_tree_fini`, section-list traversal, `ELF_F_MALLOCED` ownership, `munmap`, and recursive parent cleanup.
- Dependencies/integration: relies on consistent ownership flags across nearly every other file; archive descriptors retain long-name tables until children are gone.
- Risks/study notes: lock choreography is delicate because child teardown may need parent mutation; freeing rules differ for mmap-backed buffers, decompressed buffers, copied headers, and user-owned `Elf_Data` payloads.

## `sources/elfutils/libelf/elf_error.c`
- Purpose: thread-local libelf error storage and message lookup.
- Important symbols: `global_error` (`__thread`), `elf_errno` (read-and-clear), `__libelf_seterrno`, `elf_errmsg`; message strings are stored in one packed table with manual index constants.
- Dependencies/integration: every other file reports failures through `__libelf_seterrno`; `_()`/`N_()` indicate localization hooks.
- Risks/study notes: manual offset maintenance is easy to break when adding errors; `elf_errno` clearing semantics matter for callers that expect persistent errors.

## `sources/elfutils/libelf/elf_fill.c`
- Purpose: sets the global fill byte used when libelf creates padding/gaps in output files.
- Important symbols: global `__libelf_fill_byte`, public `elf_fill`.
- Dependencies/integration: used by update/write paths (`fill_mmap`, `fill`) to materialize holes.
- Risks/study notes: global mutable state is process-wide and unsynchronized.

## `sources/elfutils/libelf/elf_flagdata.c`
- Purpose: mutates dirty state associated with an `Elf_Data`.
- Important symbols: `elf_flagdata`; accepts only `ELF_C_SET`/`ELF_C_CLR`, and only toggles `ELF_F_DIRTY`.
- Dependencies/integration: casts to internal `Elf_Data_Scn` to recover the owning section.
- Risks/study notes: it updates `data_scn->s->flags` (the section flags), not a per-data-list dirty bit; that is an important behavioral detail when tracing update propagation.

## `sources/elfutils/libelf/elf_flagehdr.c`
- Purpose: toggles dirty state on the ELF header.
- Important symbols: `elf_flagehdr`, `elf->state.elf.ehdr_flags`.
- Dependencies/integration: write/layout code checks `ehdr_flags | elf->flags` to decide whether to rewrite the ELF header.
- Risks/study notes: only `ELF_F_DIRTY` is honored; invalid handles/commands are rejected.

## `sources/elfutils/libelf/elf_flagelf.c`
- Purpose: toggles file-wide flags on an `Elf` descriptor.
- Important symbols: `elf_flagelf`; supports `ELF_F_DIRTY`, `ELF_F_LAYOUT`, and `ELF_F_PERMISSIVE`.
- Dependencies/integration: `ELF_F_LAYOUT` changes whether `updatenull` computes offsets; `ELF_F_PERMISSIVE` relaxes some structural checks; `ELF_F_DIRTY` influences write-back and gap filling.
- Risks/study notes: this is broader than the other flag setters and materially changes layout/validation policy.

## `sources/elfutils/libelf/elf_flagphdr.c`
- Purpose: toggles dirty state on the program-header table.
- Important symbols: `elf_flagphdr`, `elf->state.elf.phdr_flags`.
- Dependencies/integration: checked by update/write paths before rewriting phdr data.
- Risks/study notes: only dirty state is mutable here.

## `sources/elfutils/libelf/elf_flagscn.c`
- Purpose: toggles dirty state on a section.
- Important symbols: `elf_flagscn`, `scn->flags`.
- Dependencies/integration: section/data write loops test section flags together with data-list and file flags.
- Risks/study notes: dirtying a section can cause gap filling and data rewrite even if individual data blocks were not independently marked.

## `sources/elfutils/libelf/elf_flagshdr.c`
- Purpose: toggles dirty state on a section header.
- Important symbols: `elf_flagshdr`, `scn->shdr_flags`.
- Dependencies/integration: later consumed by the section-header emission portion of update/write paths.
- Risks/study notes: header dirtiness is tracked independently from section payload dirtiness.

## `sources/elfutils/libelf/elf_getarhdr.c`
- Purpose: returns the cached archive-member header for a child descriptor.
- Important symbols: `elf_getarhdr`.
- Dependencies/integration: only valid for descriptors whose `parent` exists and is `ELF_K_AR`; archive header contents are populated during `elf_begin`/`dup_elf`.
- Risks/study notes: returns internal cached state, not a fresh parse.

## `sources/elfutils/libelf/elf_getaroff.c`
- Purpose: reports a child member’s offset within its parent archive.
- Important symbols: `elf_getaroff`; computes `start_offset - sizeof(struct ar_hdr) - parent->start_offset`.
- Dependencies/integration: assumes `parent->kind == ELF_K_AR`.
- Risks/study notes: returns `-1` for non-archive or top-level descriptors.

## `sources/elfutils/libelf/elf_getarsym.c`
- Purpose: lazily parses an archive symbol table (`/` or `/SYM64/`) into an `Elf_Arsym[]`.
- Important symbols: `read_number_entries`, `elf_getarsym`; supports 32-bit and 64-bit archive indexes, computes `_dl_elf_hash` for names, appends a sentinel entry, and caches results on `elf->state.ar.ar_sym`.
- Dependencies/integration: uses mmap or `pread_retry`, archive header parsing, manual endianness conversion, and internal locking for one-time initialization.
- Risks/study notes: many sanity checks defend against truncated or malformed indexes; the parser uses fixed-width header fields and ad hoc size arithmetic, so this is a good file to study for archive format edge handling.

## `sources/elfutils/libelf/elf_getbase.c`
- Purpose: returns the base file offset represented by an `Elf` descriptor.
- Important symbols: `elf_getbase`.
- Dependencies/integration: just exposes `elf->start_offset`, which matters for archive members and remapped descendants.
- Risks/study notes: returns `-1` on `NULL`; no validation beyond that.

## `sources/elfutils/libelf/elf_getdata.c`
- Purpose: core lazy-loading and conversion path for section payloads, plus section-type-to-`Elf_Type` classification.
- Important symbols: `shtype_map`, `__libelf_type_aligns`, `__libelf_data_type`, `convert_data`, `__libelf_set_rawdata_wrlock`, `__libelf_set_data_list_rdlock`, `__elf_getdata_rdlock`, `elf_getdata`.
- Dependencies/integration: interacts with shdr getters, `pread_retry`, mmap-backed raw bytes, `__elf_xfctstom`, compression flags, note alignment special-cases, and dirty/list state used by `elf_newdata`, `elf_update`, `elf_strptr`, and compression code.
- Risks/study notes: this file owns the “rawdata vs converted data_list vs user-added data blocks” state machine; alignment clamping for suspicious `sh_addralign` is intentionally forgiving to keep malformed files usable.

## `sources/elfutils/libelf/elf_getdata_rawchunk.c`
- Purpose: exposes arbitrary converted chunks of the underlying ELF file, independent of section boundaries, with caching.
- Important symbols: `chunk_compare`, `elf_getdata_rawchunk`; cache is a search tree keyed by `(offset, size, type)` and stores `Elf_Data_Chunk` nodes with a dummy section owner.
- Dependencies/integration: uses `__libelf_type_align`, `pread_retry`, `__elf_xfctstom`, `eu_tsearch_nolock`, and the descriptor’s `rawchunk_tree`; cleanup is handled later by `elf_end`.
- Risks/study notes: this is a low-level escape hatch for binary-tooling consumers; correctness depends on proper alignment/copy decisions and cache lifetime management.

## `sources/elfutils/libelf/elf_getident.c`
- Purpose: returns the ELF identification bytes (`e_ident`) and length.
- Important symbols: `elf_getident`, `EI_NIDENT`.
- Dependencies/integration: depends on already having an ELF descriptor with loaded header state.
- Risks/study notes: returns a direct pointer into stored header memory, which may be mapped file data or copied header memory.

## `sources/elfutils/libelf/elf_getphdrnum.c`
- Purpose: reports program-header count, including extended `PN_XNUM` handling and light truncation checks.
- Important symbols: `__elf_getphdrnum_rdlock`, `__elf_getphdrnum_chk_rdlock`, `elf_getphdrnum`; when `e_phnum == PN_XNUM`, section 0 `sh_info` is consulted.
- Dependencies/integration: depends on loaded ELF headers and possibly section-header accessors; `chk_rdlock` also validates `e_phoff`/file size if phdrs are not yet loaded.
- Risks/study notes: caller-visible count may be reduced if the file is truncated; missing ELF headers produce `ELF_E_WRONG_ORDER_EHDR`.

## `sources/elfutils/libelf/elf_getscn.c`
- Purpose: returns a section descriptor by index, lazily synthesizing section 0 for writable empty descriptors.
- Important symbols: `elf_getscn`; traverses linked `Elf_ScnList` blocks.
- Dependencies/integration: section 0 creation allocates a zeroed shdr, marks it dirty/malloced, and bumps list count so overflow metadata can later be stored there.
- Risks/study notes: index 0 is special even when the original file had no section table; invalid indexes are reported against list capacity/count, not just final `shnum`.

## `sources/elfutils/libelf/elf_getshdrnum.c`
- Purpose: reports the number of sections currently represented in memory.
- Important symbols: `__elf_getshdrnum_rdlock`, `elf_getshdrnum`, alias `elf_getshnum`.
- Dependencies/integration: uses `scns_last` plus the last section’s `index`, so it reflects appended sections even across multiple `Elf_ScnList` blocks.
- Risks/study notes: this is an in-memory structural count, not a fresh parse from file headers.

## `sources/elfutils/libelf/elf_getshdrstrndx.c`
- Purpose: returns the section-header string-table index, including extended-index decoding via section 0 `sh_link`.
- Important symbols: `elf_getshdrstrndx`; uses direct mmap access or a targeted `pread_retry` of the first section header when necessary.
- Dependencies/integration: relies on loaded ELF header state and `SHN_XINDEX` conventions.
- Risks/study notes: avoids loading the full shdr table just to recover the extended string-table index; malformed or missing section 0 data is treated as invalid.

## `sources/elfutils/libelf/elf_gnu_hash.c`
- Purpose: exposes GNU-style symbol hashing.
- Important symbols: `elf_gnu_hash`; implements the standard djb2-like loop and truncates to 32 bits.
- Dependencies/integration: includes `<dl-hash.h>` but does not use it here; this is a standalone implementation.
- Risks/study notes: output type is `unsigned long int`, but the effective hash is 32-bit.

## `sources/elfutils/libelf/elf_hash.c`
- Purpose: exposes the traditional ELF hash function.
- Important symbols: `elf_hash`, delegated directly to `_dl_elf_hash`.
- Dependencies/integration: depends on the implementation supplied by `<dl-hash.h>`.
- Risks/study notes: unlike `elf_gnu_hash`, this file is just a thin wrapper.

## `sources/elfutils/libelf/elf_kind.c`
- Purpose: reports descriptor kind (`ELF_K_ELF`, `ELF_K_AR`, etc.).
- Important symbols: `elf_kind`.
- Dependencies/integration: trivial accessor over `elf->kind`.
- Risks/study notes: `NULL` maps to `ELF_K_NONE`.

## `sources/elfutils/libelf/elf_memory.c`
- Purpose: opens an ELF/archive directly from a caller-provided memory image.
- Important symbols: `elf_memory`; calls `__libelf_read_mmaped_file` with `ELF_C_READ_MMAP_PRIVATE`.
- Dependencies/integration: bypasses fd-based loading entirely and reuses the mmap-path parser.
- Risks/study notes: input buffer must remain valid for descriptor lifetime; `image == NULL` is rejected.

## `sources/elfutils/libelf/elf_ndxscn.c`
- Purpose: returns a section descriptor’s numeric index.
- Important symbols: `elf_ndxscn`.
- Dependencies/integration: just exposes `scn->index`.
- Risks/study notes: `NULL` yields `SHN_UNDEF`.

## `sources/elfutils/libelf/elf_newdata.c`
- Purpose: appends a new `Elf_Data` slot to a section, materializing existing raw data into the data list if needed.
- Important symbols: `elf_newdata`; handles the first-user-data case differently from subsequent appended nodes, marking new nodes `ELF_F_DIRTY`.
- Dependencies/integration: interacts tightly with `elf_newscn`, `__libelf_set_rawdata_wrlock`, `__libelf_set_data_list_rdlock`, and the update code that walks `data_list_rear`.
- Risks/study notes: calling this can force a read/convert of on-file data purely to maintain list invariants; section 0 is explicitly forbidden.

## `sources/elfutils/libelf/elf_newscn.c`
- Purpose: appends a new section descriptor, growing the linked section-list structure as needed.
- Important symbols: `elf_newscn`; allocates new `Elf_ScnList` blocks with doubling `scnincr`, allocates a fresh shdr for each new section, and marks sections dirty.
- Dependencies/integration: assumes common layout between generic/32/64 section-list fields; first call on an empty writable ELF manufactures section 0 and then loops to create the first real section.
- Risks/study notes: that “create section 0 first, then retry” flow is subtle but important for understanding why clients typically get a nonzero section back from the first call.

## `sources/elfutils/libelf/elf_next.c`
- Purpose: advances an archive parent to the next member after a child descriptor.
- Important symbols: `elf_next`; bumps `parent->state.ar.offset` by header + padded member size, then calls `__libelf_next_arhdr_wrlock`.
- Dependencies/integration: only meaningful for archive-member descriptors with a `parent`; returns `ELF_C_NULL` at end/error.
- Risks/study notes: state is stored on the parent archive descriptor, so iteration is inherently mutable and not independent across child handles.

## `sources/elfutils/libelf/elf_nextscn.c`
- Purpose: iterates to the next section descriptor.
- Important symbols: `elf_nextscn`; if `scn == NULL`, iteration starts at the first real section by seeding from section 0.
- Dependencies/integration: traverses within and across linked `Elf_ScnList` blocks.
- Risks/study notes: assumes later list blocks are non-empty if linked; section 0 is intentionally skipped for the `NULL` start case.

## `sources/elfutils/libelf/elf_rand.c`
- Purpose: repositions an archive descriptor to a specific member offset and parses that member header.
- Important symbols: `elf_rand`; sets `elf->state.ar.offset = start_offset + offset` and reuses `__libelf_next_arhdr_wrlock`.
- Dependencies/integration: archive-only repositioning API, complementary to sequential `elf_next`.
- Risks/study notes: the visible error path returns `0` after setting `ar_name = NULL` but does not unlock `elf->lock`, which is a notable lock-handling hazard in the shown code.

## `sources/elfutils/libelf/elf_rawdata.c`
- Purpose: returns the raw on-file bytes for a section, without struct conversion.
- Important symbols: `elf_rawdata`; rejects non-file-backed appended data and only permits the initial file-originating payload.
- Dependencies/integration: delegates lazy loading to `__libelf_set_rawdata`; exported via `INTDEF`.
- Risks/study notes: once a section’s data state has been replaced by user-created data blocks, raw access is intentionally treated as a mismatch.

## `sources/elfutils/libelf/elf_rawfile.c`
- Purpose: returns the entire uninterpreted file image for a descriptor.
- Important symbols: `elf_rawfile`; uses `__libelf_readall` if the file is not already mapped/loaded, then returns `map_address + start_offset`.
- Dependencies/integration: works for top-level files and archive members because `start_offset` is preserved/adjusted by loader code.
- Risks/study notes: may force full-file allocation and read; invalid handles zero `*ptr`.

## `sources/elfutils/libelf/elf_readall.c`
- Purpose: eagerly reads the full file into memory when no mmap is present and propagates the new backing store to archive descendants.
- Important symbols: `__libelf_readall`, helper `set_address`; on success it marks `ELF_F_MALLOCED`, updates children’s `map_address`/offsets, and normalizes the top-level `start_offset` to zero.
- Dependencies/integration: used by `elf_cntl`, `elf_rawfile`, and any code needing full resident storage after fd detachment; child locking is coordinated through `libelf_acquire_all_children`/`release_all_children`.
- Risks/study notes: archive descendants have their offsets rewritten relative to the newly allocated buffer, so address/offset semantics change after this call.

## `sources/elfutils/libelf/elf_scnshndx.c`
- Purpose: finds the `SHT_SYMTAB_SHNDX` companion section for a `SHT_SYMTAB`.
- Important symbols: `elf_scnshndx`; first scans forward from the symtab section, then falls back to a full scan from the beginning.
- Dependencies/integration: uses `gelf_getshdr` and `elf_nextscn`; matches by `sh_type == SHT_SYMTAB_SHNDX` and `sh_link == scnndx`.
- Risks/study notes: returns `0` when not found and `-1` on error, so callers must distinguish those outcomes.

## `sources/elfutils/libelf/elf_strptr.c`
- Purpose: returns a string pointer from a string-table section, with optional on-demand decompression and validation.
- Important symbols: `elf_strptr`, helper `get_zdata`; handles compressed string tables via `__libelf_decompress_elf`, and validates NUL termination with `validate_str`.
- Dependencies/integration: uses direct raw bytes when possible, otherwise `data_list` for newly built files; interacts with `elf_getdata`, shdr getters, and cached `zdata_base`.
- Risks/study notes: this function mixes several backing-store modes (raw, decompressed cache, appended data blocks), making it a good study point for section-data lifetime semantics.

## `sources/elfutils/libelf/elf_update.c`
- Purpose: top-level update API that recomputes layout and optionally writes the resulting ELF image back to the file.
- Important symbols: `elf_update`, internal `write_file`; validates command, computes section count, calls `__elf32/64_updatenull_wrlock`, and then dispatches to `__elf32/64_updatemmap` or `__elf32/64_updatefile`.
- Dependencies/integration: coordinates file resizing (`ftruncate`), optional mmap setup, `posix_fallocate`, permission-bit restoration (`fchmod`), and dirty/readonly/fd-disabled checks.
- Risks/study notes: this is the bridge between in-memory mutation APIs and durable output; write behavior differs significantly for mmap vs `pwrite`, and parent archive members are explicitly excluded from standalone file resizing.
