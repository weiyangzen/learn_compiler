## `sources/elfutils/libelf/elf-knowledge.h`
Purpose: internal “ELF policy” header collecting non-ABI rules and compatibility exceptions that libelf code can query while processing files.

Important symbols/configuration:
- `SECTION_STRIP_P(shdr, name, remove_comment)` encodes strip eligibility: rejects `SHF_ALLOC`, preserves `SHT_NOTE`, preserves `.gnu.warning.*`, and only strips `.comment` when explicitly allowed.
- `SH_INFO_LINK_P(Shdr)` centralizes when `sh_info` should be interpreted as a section index.
- `SH_ENTSIZE_HASH(Ehdr)` captures ABI quirks for `SHT_HASH` entry size on Alpha and 64-bit s390.
- GNU annobin/build-attribute note constants define owner prefix, note kinds, and attribute tag/type values.
- Hexagon-specific flags, special section indices, and a large relocation table extend the generic ABI definitions in `elf.h`.

Dependencies:
- Uses ELF constants/types such as `SHF_ALLOC`, `SHT_*`, `EM_*`, `EI_CLASS`, `ELFCLASS64`, so it depends on inclusion alongside ELF ABI headers.
- Uses libc string helpers in macros (`strncmp`, `strcmp`), so callers must have those declarations in scope.

Integration role:
- Shared decision table for stripping/checksum/section-interpretation logic elsewhere in libelf.
- Supplements `elf.h` with project-local knowledge not appropriate for the public ABI header.

Risks:
- Macro arguments may be evaluated multiple times; callers should avoid side effects.
- String-based strip policy is brittle if a caller passes unresolved or noncanonical section names.
- Architecture quirks are hardcoded; missing future exceptions would produce subtly wrong behavior.

Study notes:
- Treat this as “operational semantics” for libelf, not canonical ELF ABI.
- `SECTION_STRIP_P` is especially important because higher-level behavior depends on it.

## `sources/elfutils/libelf/elf.h`
Purpose: public ELF ABI definition header providing core types, file/section/program header structs, symbol/relocation macros, dynamic table tags, note formats, and a very large set of machine-specific constants.

Important symbols/configuration:
- Fundamental typedef families: `Elf32_*` / `Elf64_*`.
- Core structs: `Elf{32,64}_Ehdr`, `Shdr`, `Phdr`, `Sym`, `Rel`, `Rela`, `Dyn`, versioning structs, auxv structs, note headers, compression headers.
- Field extraction/packing macros: `ELF{32,64}_ST_*`, `ELF{32,64}_R_*`, `ELF{32,64}_M_*`.
- Global ELF constants: `EI_*`, `ELFCLASS*`, `ELFDATA*`, `ET_*`, `EM_*`, `SHT_*`, `SHF_*`, `PT_*`, `DT_*`, `NT_*`, `AT_*`.
- The visible subset includes extensive per-architecture relocations/flags for Hexagon, m68k, i386, SPARC, MIPS, HPPA, Alpha, PPC, ARM/AArch64, x86-64, RISC-V, LoongArch, ARC, and more.

Dependencies:
- Only depends on `<stdint.h>` in this file.
- Serves as the base contract for the rest of libelf and any ELF-parsing/writing code.

Integration role:
- Canonical layout source for all file-format parsing and serialization paths.
- ABI/binary-tooling critical: structure sizes, field order, and constant values must match external ELF consumers and producers.

Risks:
- Any accidental value/layout change is ABI-breaking and corrupts interoperability.
- Architecture-specific blocks are easy to desynchronize from evolving psABI specs.
- Consumers must handle class/endianness differences correctly; this header only defines shapes and constants.

Study notes:
- The file mixes generic ELF core with GNU/Solaris/Linux extensions and many processor supplements.
- For libelf internals, this is the raw schema; behavior comes from surrounding code such as converters/loaders.

## `sources/elfutils/libelf/elf32_checksum.c`
Purpose: computes a checksum over the “permanent” parts of an ELF file by iterating non-strippable sections and CRC32-ing their external-format bytes.

Important symbols/configuration:
- `elfw2(LIBELFBITS,checksum)` is the exported 32/64-bit-templated implementation.
- `process_block(crc, data)` wraps `__libelf_crc32`.
- Uses `SECTION_STRIP_P` from `elf-knowledge.h` to exclude removable sections.
- Determines `same_byte_order` from `e_ident[EI_DATA]` vs host `BYTE_ORDER`.
- Falls back from `elf_rawdata` to `elf_getdata`; when host/file endianness differ, it temporarily converts via `elfw2(...,xlatetof)` and restores with `elfw2(...,xlatetom)`.

Dependencies:
- `gelf.h`, `libelfP.h`, `elf-knowledge.h`.
- Internal APIs: `elf_getshdrstrndx`, `elf_nextscn`, `gelf_getshdr`, `elf_strptr`, `elf_rawdata`, `elf_getdata`, translation helpers, lock helpers, error setters.

Integration role:
- Internal checksum facility for libelf callers needing stable content checks over semantically retained sections.
- Relies on libelf’s raw-data and converted-data abstractions rather than direct file parsing.

Risks:
- The function mutates data buffers temporarily during endian conversion; it mitigates this by taking a write lock when byte order differs.
- Checksum semantics depend on `SECTION_STRIP_P`, so policy changes alter output compatibility.
- User-added data reachable only via `elf_getdata` is included; raw file bytes and reconstructed bytes may differ for synthesized sections.

Study notes:
- “Repeatable results” here means hashing external/file representation, not in-memory native layout.
- `SHT_NOBITS` is skipped because it has no file payload.

## `sources/elfutils/libelf/elf32_fsize.c`
Purpose: returns the serialized size of `count` objects of a given ELF data type for the current ELF version.

Important symbols/configuration:
- `elfw2(LIBELFBITS, fsize)(Elf_Type type, size_t count, unsigned int version)`.
- Validates `version == EV_CURRENT`.
- Validates `type < ELF_T_NUM`.
- Computes size as `count * __libelf_type_sizes[ELFW(ELFCLASS,LIBELFBITS) - 1][type]`.

Dependencies:
- Public `libelf.h` and internal `libelfP.h`.
- Internal size table `__libelf_type_sizes`.

Integration role:
- Low-level sizing helper used when allocating/writing typed ELF structures.
- Encodes the project assumption that file and memory sizes do not differ.

Risks:
- No overflow guard on `count * element_size`; oversized counts can wrap `size_t`.
- Tied to `EV_CURRENT` only; older or future versions are rejected rather than adapted.

Study notes:
- The comment explicitly states libelf expects file and memory sizes to match so `mmap` workflows remain viable.
- This is a pure table lookup after validation.

## `sources/elfutils/libelf/elf32_getchdr.c`
Purpose: instantiates compression-header accessors from the template implementation in `elf32_getchdr.h`.

Important symbols/configuration:
- Includes `elf32_getchdr.h` twice:
  - once with `ELF_WRLOCK_HELD 1`
  - once with `ELF_WRLOCK_HELD 0`
- This generates both internal write-lock-held and public/no-lock-held variants.

Dependencies:
- `libelf.h`, `libelfP.h`, `common.h`, and the template header.
- Relies on macro-based code generation via `LIBELFBITS`, `ELF_WRLOCK_HELD`, `ADD_ROUTINE_PREFIX`, `ADD_ROUTINE_SUFFIX`.

Integration role:
- Thin compilation unit bridging the generic template to concrete 32-bit libelf entry points.
- Keeps lock-discipline variants synchronized by sharing one implementation body.

Risks:
- Macro/template inclusion is easy to break with naming or include-order changes.
- Debugging symbol names can be less obvious because final function names are macro-generated.

Study notes:
- The actual logic lives in `elf32_getchdr.h`; this file is an instantiation wrapper.

## `sources/elfutils/libelf/elf32_getchdr.h`
Purpose: template implementation for retrieving a section compression header (`Elf{32,64}_Chdr`) from a section.

Important symbols/configuration:
- Macro machinery chooses function names and linkage based on `ELF_WRLOCK_HELD`.
- Core function calls `getshdr`, validates section constraints, fetches first data block, and returns `d_buf` cast to `ElfW2(...,Chdr) *`.
- Validation rules:
  - reject `SHF_ALLOC`
  - reject `SHT_NULL` and `SHT_NOBITS`
  - require `SHF_COMPRESSED`
  - require data size at least `sizeof(Chdr)` and non-null buffer

Dependencies:
- Depends on companion `getshdr` and `elf_getdata` variants emitted by other libelf code.
- Uses internal error codes: `ELF_E_INVALID_SECTION_FLAGS`, `ELF_E_INVALID_SECTION_TYPE`, `ELF_E_NOT_COMPRESSED`, `ELF_E_INVALID_DATA`.

Integration role:
- Shared implementation for public and internal compression-header access.
- Assumes `elf_getdata` normalizes byte order so callers can read fields directly.

Risks:
- The comment and check are slightly inconsistent: it says “Must have SHF_COMPRESSED flag set. Allocated or no bits sections can never be compressed,” but the first branch reports invalid flags specifically for `SHF_ALLOC`, not missing compression.
- Returns a pointer into section data storage; callers must not outlive or corrupt the underlying `Elf_Data`.
- No deeper validation of compression payload contents beyond header presence.

Study notes:
- This is a good example of libelf’s lock-aware templating pattern.
- The function is a typed view over already-loaded section data, not a decompressor.

## `sources/elfutils/libelf/elf32_getehdr.c`
Purpose: fetches the ELF header, lazily fixing the ELF class on first access and providing both public and internal write-lock-held paths.

Important symbols/configuration:
- `getehdr_impl(Elf *elf, int wrlock)` contains shared logic.
- `__elfw2(...,getehdr_wrlock)` is the internal variant for callers already holding a write lock.
- `elfw2(...,getehdr)` acquires/release a read lock around the shared logic.
- If `elf->class == 0`, the code upgrades from read lock to write lock before setting class.

Dependencies:
- `libelf.h`, `stddef.h`, `libelfP.h`.
- Uses `rwlock_rdlock`, `rwlock_wrlock`, `rwlock_unlock`, `__libelf_seterrno`.
- Reads `elf->kind`, `elf->class`, and `elf->state...ehdr`.

Integration role:
- Entry point for obtaining typed ELF headers while enforcing handle kind and class consistency.
- Supports lazy initialization of class for newly created or partially initialized handles.

Risks:
- Lock upgrade is implemented by dropping the read lock and reacquiring write lock, so callers must tolerate the brief race and recheck state (`goto again` does this).
- Returns the stored header pointer directly; mutation safety depends on caller discipline and lock usage.

Study notes:
- The class assignment pattern here recurs in other accessors.
- Invalid class is reported only after lazy initialization opportunity is exhausted.

## `sources/elfutils/libelf/elf32_getphdr.c`
Purpose: loads or returns the program header table, handling mmap-backed files, fd-backed files, endianness conversion, alignment constraints, and lazy allocation.

Important symbols/configuration:
- `__elfw2(...,getphdr_wrlock)` is the real loader; public `elfw2(...,getphdr)` wraps it with a write lock.
- Fast path returns cached `elf->state...phdr`.
- Validates class and uses `__elf_getphdrnum_rdlock` plus `ehdr->e_phoff` to determine existence and bounds.
- For mapped files:
  - uses mapped data directly when byte order matches and alignment is acceptable
  - otherwise allocates, copies, and/or converts fields with `CONVERT_TO`
- For fd-backed files:
  - allocates buffer, reads via `pread_retry`, converts in place with `CONVERT`
- Sets `ELF_F_MALLOCED` and sometimes `ELF_F_DIRTY` on allocated program-header buffers.

Dependencies:
- `libelfP.h`, `common.h`, plus libc allocation/assert headers.
- Internal helpers/macros: `ELFW`, `MY_ELFDATA`, `ALLOW_UNALIGNED`, `CONVERT`, `CONVERT_TO`, `pread_retry`.

Integration role:
- Core lazy materialization path for `Phdr` access across read and write modes.
- Centralizes byte-order and alignment adaptation for program headers.

Risks:
- The `ELF_F_DIRTY` flag is set when mmap data is copied because of conversion/alignment; callers need to understand that cached in-memory headers may now diverge from original backing storage.
- Multiple validity checks guard offset arithmetic, but failures collapse to generic invalid-data/error codes.
- Behavior differs depending on mmap/fd path and host alignment support.

Study notes:
- Direct mapped-data reuse is an optimization; conversion forces ownership transfer into libelf-managed memory.
- This file is a good reference for libelf’s “use mapped bytes if safe, else copy/convert” pattern.

## `sources/elfutils/libelf/elf32_getshdr.c`
Purpose: loads section headers lazily, assigns each `Elf_Scn` its header pointer, and provides read-lock/write-lock/public accessors.

Important symbols/configuration:
- `load_shdr_wrlock(Elf_Scn *scn)` performs allocation, loading, conversion, and per-section pointer hookup.
- `scn_valid` enforces non-null section, existing ELF header (`ELF_E_WRONG_ORDER_EHDR`), and matching class.
- `__elfw2(...,getshdr_rdlock)` upgrades from read lock to write lock when headers are not yet loaded.
- `__elfw2(...,getshdr_wrlock)` assumes write lock already held.
- Public `elfw2(...,getshdr)` wraps the rdlock path.

Dependencies:
- `libelfP.h`, `common.h`, libc allocation/error/assert headers.
- Internal helpers: `__elf_getshdrnum_rdlock`, `pread_retry`, `CONVERT`, `CONVERT_TO`, lock helpers, error setters.

Integration role:
- Fundamental section-header loader used by many higher-level section APIs.
- Establishes the mapping from global section-header array storage to each `Elf_Scn` node.

Risks:
- Similar mmap/fd conversion complexity as `getphdr`; bugs here would corrupt every section-based API.
- The lock upgrade path drops the read lock before taking the write lock, requiring rechecks.
- Pointer hookup assumes `scns.data[cnt]` aligns with header-table order.

Study notes:
- Section 0 is not special here except as part of the header array; extended-index semantics are handled elsewhere.
- The code explicitly supports unaligned mapped input by copying before conversion when needed.

## `sources/elfutils/libelf/elf32_newehdr.c`
Purpose: creates or returns a writable in-memory ELF header for an ELF handle.

Important symbols/configuration:
- `elfw2(...,newehdr)` validates handle kind, sets class if unset, rejects class mismatches, and initializes `ehdr` from embedded storage `ehdr_mem`.
- Zeroes the header with `memset`.
- Marks `ehdr_flags |= ELF_F_DIRTY`.

Dependencies:
- `libelfP.h`, libc `stdlib.h`/`string.h`.
- Uses libelf lock and error infrastructure.

Integration role:
- Constructor path for building or editing ELF objects in memory.
- Uses in-descriptor storage rather than heap allocation for the header itself.

Risks:
- Silent reuse if a header already exists; callers expecting a fresh header get the existing one unchanged except for the initial creation case.
- Class becomes fixed on first creation and later mismatched accessors will fail.

Study notes:
- Unlike section/program-header creation, this header does not allocate dynamically.
- Dirty-flag propagation is local to the header here; broader file rewrite signaling is handled elsewhere.

## `sources/elfutils/libelf/elf32_newphdr.c`
Purpose: creates, resizes, clears, or removes the program header table for an ELF handle.

Important symbols/configuration:
- `elfw2(...,newphdr)(Elf *elf, size_t count)`.
- Validates handle kind, class, presence of an ELF header, and that `count` fits the 32-bit `Word` used for `e_phnum`/extended storage.
- `count == 0` removes the table, resets `e_phnum`, clears section-0 `sh_info` if present, and sets `e_phentsize`.
- Nonzero counts reallocate `phdr`, zero-fill it, set `e_phnum`, and when `count >= PN_XNUM` store the true count in section 0 `sh_info`.
- Marks `phdr_flags` dirty/malloced and marks the whole ELF handle dirty when layout changes.

Dependencies:
- `libelfP.h`, libc allocation/string/assert headers.
- Uses `elf_typesize`, `PN_XNUM`, section-list internals, and libelf error/lock helpers.

Integration role:
- Primary mutation API for program-header-table construction.
- Handles ELF extended program-header count encoding through section 0.

Risks:
- Requires section 0 header availability for extended counts; missing/corrupt section 0 blocks large tables.
- `realloc` preserves old contents on failure, but the code immediately zeroes the new buffer on success, so this is a destructive “replace contents” API.
- Dirty flags imply downstream rewrite requirements; callers must not assume incremental persistence.

Study notes:
- The comment about `count` fitting a 32-bit word is important: even on 64-bit hosts, ELF encoding limits matter.
- Extended-count support is tied directly to `PN_XNUM` semantics from `elf.h`.

## `sources/elfutils/libelf/elf32_offscn.c`
Purpose: finds a section by exact file offset.

Important symbols/configuration:
- `elfw2(...,offscn)(Elf *elf, ElfW2(...,Off) offset)`.
- Ensures section headers are loaded first if section nodes exist but header pointers are still null.
- Iterates linked `Elf_ScnList` blocks and scans `runp->data[i].shdr->sh_offset`.
- If multiple sections share an offset, it prefers a nonempty, non-`SHT_NOBITS` section.

Dependencies:
- `libelfP.h`, libc assert/stddef/stdlib.
- Uses `getshdr`, lock helpers, and `SHT_NOBITS`.

Integration role:
- Utility lookup for consumers mapping raw file offsets back to sections.
- Works over libelf’s internal chunked section-list representation rather than the raw header table alone.

Risks:
- Exact-offset match only; does not locate sections containing an offset range.
- Empty sections sharing an offset are intentionally skipped, which is convenient for many callers but may hide the exact zero-sized section a caller expected.
- Depends on section-list completeness across `runp->next` chains.

Study notes:
- The “prefer nonempty section” heuristic is the main semantic detail here.
- Failure is reported as `ELF_E_INVALID_OFFSET`, not “not found” via a distinct sentinel beyond `NULL`.
