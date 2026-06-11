## `sources/elfutils/lib/dynamicsizehash_concurrent.c`
Purpose: macro-instantiated concurrent, dynamically resizing open-addressed hash table with lock-assisted reads/inserts. Important symbols: `lookup`, `insert_helper`, resize state machine bits (`NO_RESIZING`, `ALLOCATING_MEMORY`, `MOVING_DATA`, `CLEANING`), `resize_coordinator`, `resize_worker`, and generated `NAME##_init/free/insert/find`. Dependencies: C11 atomics, `pthread_rwlock_*`, `next_prime`, and a struct layout supplied by `dynamicsizehash_concurrent.h`. Integration role: low-level shared container for pointer-valued tables that need concurrent insert/find and cooperative resize. Risks/study notes: empty slots are encoded by `hashval == 0`, but `insert` never normalizes a zero hash while `find` does (`hval = hval ?: 1`), so zero-hash callers can corrupt lookup semantics; resizing uses busy-wait loops and subtle acquire/release ordering; there is no delete path, and table occupancy is only decremented on duplicate insert failure.

## `sources/elfutils/lib/dynamicsizehash_concurrent.h`
Purpose: macro header that declares the concurrent dynamic hash table entry type, table type, and generated API. Important symbols/config: required macros `NAME`, `TYPE`; optional `HASHTYPE`; struct fields like `filled`, `resizing_state`, block counters, and `resize_rwl`; exported functions `name##_init/free/insert/find`. Dependencies: `pthread.h`, `stdatomic.h`, and external `next_prime`. Integration role: the contract file that other subsystems include repeatedly to materialize typed concurrent tables. Risks/study notes: it hardcodes pointer storage through `atomic_uintptr_t val_ptr`, so `TYPE` is effectively pointer-like; `RESIZE_BLOCK_SIZE` is defined here but not used by the visible C implementation, which instead hardcodes block sizes.

## `sources/elfutils/lib/error.c`
Purpose: fallback implementation of GNU `error()` when `<error.h>` is absent but BSD `<err.h>` exists. Important symbols: global `error_message_count` and `error(int status, int errnum, const char *format, ...)`. Dependencies: configuration macros `HAVE_ERROR_H`/`HAVE_ERR_H`, stdio/errno/varargs, and BSD `verr`/`vwarn` family. Integration role: preserves expected libc-like error reporting for shared utility code and build tools. Risks/study notes: semantics depend on `err.h` behavior, and the function restores `errno` after reporting, matching caller expectations.

## `sources/elfutils/lib/eu-config.h`
Purpose: central compile-time configuration and ABI/visibility macro header for elfutils internals. Important symbols/config: gettext helpers `_`/`N_`, alias helpers (`strong_alias`, `INTUSE`/`INTDEF`), calling-convention markers, visibility/packing attributes, branch prediction macros, symbol-versioning macros, `used_in_asm`, and `FALLTHROUGH`. Dependencies: `locks.h`, `libintl.h`, many configure-time macros (`HAVE_VISIBILITY`, `PIC`, `SYMBOL_VERSIONING`, etc.). Integration role: defines portability and binary-interface conventions used throughout libasm/libcpu/libeu. Risks/study notes: many macros affect symbol names and linkage directly, so this header is ABI-relevant; debug prediction and symbol-versioning paths are architecture/compiler sensitive.

## `sources/elfutils/lib/eu-search.c`
Purpose: thin thread-safe wrappers around libc `tsearch`/`tfind`/`tdelete` plus tree init/fini helpers. Important symbols: `eu_tsearch`, `eu_tfind`, `eu_tdelete`, `eu_tdestroy`, `eu_search_tree_init`, `eu_search_tree_fini`. Dependencies: `eu-search.h`, `locks.h` read/write lock macros, libc search tree APIs. Integration role: provides a standardized synchronized search tree primitive for elfutils code without exposing locking boilerplate. Risks/study notes: locking granularity is coarse around each tree call; correctness depends on callers not mixing `_nolock` and locked APIs unsafely.

## `sources/elfutils/lib/eu-search.h`
Purpose: public/internal declaration header for the synchronized `search_tree` wrapper. Important symbols/config: `search_tree` struct (`root` plus `rwlock_define`), locked APIs and inline `_nolock` variants. Dependencies: `<search.h>`, `<stdlib.h>`, `locks.h`. Integration role: lets subsystems choose between external synchronization and built-in locking using one tree representation. Risks/study notes: `_nolock` helpers mutate the same `root` field directly, so call sites must establish a clear locking discipline.

## `sources/elfutils/lib/fixedsizehash.h`
Purpose: macro-generated fixed-size open-addressed hash table with double hashing and optional pointer storage. Important symbols/config: required macros `TYPE`, `HASHFCT`, `COMPARE`, optional `STORE_POINTER`, `INSERT_HASH`, `PREFIX`, `CLASS`; generated `fshash_init`, `fshash_insert`, `fshash_overwrite`, `fshash_find`. Dependencies: `system.h`, libc allocation/string functions, external `next_prime`. Integration role: lightweight non-resizing hash container for compile-time-specialized tables. Risks/study notes: slot emptiness is encoded by `hval == 0`, so a hash function returning zero is problematic; there is no growth path, so sizing at init time is critical.

## `sources/elfutils/lib/libeu.h`
Purpose: declaration header for common allocation and CRC helpers in `libeu`. Important symbols: `xmalloc`, `xcalloc`, `xrealloc`, `xstrdup`, `xstrndup`, `xasprintf`, `crc32`, `crc32_file`. Dependencies: standard integer/size headers; implementations live elsewhere. Integration role: shared utility API used by build tools and libraries for fail-fast allocation and CRC operations. Risks/study notes: allocator APIs are documented only by signatures here; callers must know they are fatal-on-error rather than NULL-returning.

## `sources/elfutils/lib/list.h`
Purpose: intrusive list macro helpers for circular doubly linked, singly linked, and circular singly linked lists. Important symbols: `CDBL_LIST_ADD_REAR`, `CDBL_LIST_DEL`, `SNGL_LIST_PUSH`, `CSNGL_LIST_ADD_REAR`. Dependencies: implicit `assert` and `unlikely` support from includers, and node fields named `next`/`previous`. Integration role: reusable low-overhead list manipulation in internal data structures. Risks/study notes: macro-only API gives no type safety; headers do not include their own prerequisites, so includer order matters.

## `sources/elfutils/lib/locks.h`
Purpose: compile-time abstraction over pthread locks, mutexes, and one-time initialization. Important symbols/config: `USE_LOCKS` switch, `rwlock_define`, `mutex_define`, `once_define`, and the various init/lock/unlock macros. Dependencies: when enabled, `pthread.h` and `assert_perror`; otherwise everything compiles to no-ops. Integration role: allows the same sources to build with or without locking support. Risks/study notes: `USE_LOCKS` changes real concurrency semantics at compile time; no-op mode assumes callers tolerate unsynchronized mutation.

## `sources/elfutils/lib/next_prime.c`
Purpose: helper to choose prime table sizes for hash tables. Important symbols: `is_prime`, `next_prime`. Dependencies: only `<stddef.h>` and optional config include. Integration role: shared sizing logic for fixed and dynamic hash implementations. Risks/study notes: simple trial-division approach is fine for moderate sizes but not optimized for very large seeds; overflow in the square progression is treated as “probably prime” by returning early.

## `sources/elfutils/lib/printversion.c`
Purpose: shared `argp` version-print hook for elfutils tools. Important symbols: `print_version(FILE *stream, struct argp_state *state)`. Dependencies: `printversion.h`, configure-provided `PACKAGE_NAME`, `PACKAGE_VERSION`, `PACKAGE_URL`, and gettext `_`. Integration role: centralizes consistent CLI version/banner output. Risks/study notes: copyright year is hardcoded to `"2026"` in the format string rather than derived.

## `sources/elfutils/lib/printversion.h`
Purpose: declarations and aliasing macros for version-print integration with GNU `argp`. Important symbols/config: `print_version`, `ARGP_PROGRAM_VERSION_HOOK_DEF`, `ARGP_PROGRAM_BUG_ADDRESS_DEF`, and the aliased const symbols `apvh`/`apba__`. Dependencies: `<argp.h>`, `<stdio.h>`, C/C++ linkage guards. Integration role: lets each program define `argp_program_version_hook` and `argp_program_bug_address` in read-only storage via asm aliases. Risks/study notes: uses symbol alias tricks that are toolchain-sensitive but ABI-relevant for final binaries.

## `sources/elfutils/lib/system.h`
Purpose: umbrella portability header for common includes, endian helpers, error wrappers, string/file I/O helpers, and small utility inlines. Important symbols/config: `error_exit`, `LE32/BE32`, `MAX/MIN`, `reallocarray` fallback, `startswith`, `validate_str`, retrying `pread/write/pwrite`, `eu_static_assert`, `xbasename`, and `#pragma GCC poison basename`. Dependencies: config/eu-config, system headers, either `<error.h>` or fallback `error()`. Integration role: foundational header consumed across lib/, libasm/, and libcpu/. Risks/study notes: it intentionally poisons plain `basename`, which can break third-party code included afterward; many helpers assume GNU/POSIX availability.

## `sources/elfutils/lib/xasprintf.c`
Purpose: fail-fast wrapper around `vasprintf`. Important symbols: `xasprintf`. Dependencies: `libeu.h`, `system.h`, libc varargs/stdio/stdlib. Integration role: shared string-format allocator with uniform OOM handling via `error(EXIT_FAILURE, ...)`. Risks/study notes: allocation failure terminates the process; callers cannot recover.

## `sources/elfutils/lib/xmalloc.c`
Purpose: fail-fast allocation wrappers for malloc/calloc/realloc. Important symbols: `xmalloc`, `xcalloc`, `xrealloc`. Dependencies: `system.h` for `error` and gettext `_`. Integration role: shared memory allocation policy used throughout elfutils utilities and libraries. Risks/study notes: these wrappers exit on failure rather than returning NULL, which simplifies callers but is inappropriate for recoverable library APIs unless carefully isolated.

## `sources/elfutils/lib/xstrdup.c`
Purpose: fail-fast string duplication helper. Important symbols: `xstrdup`. Dependencies: `libeu.h` for `xmalloc`, `<string.h>`. Integration role: convenience wrapper for internal code wanting fatal-on-OOM string copies. Risks/study notes: extremely small wrapper; behavior inherits `xmalloc`’s exit-on-failure contract.

## `sources/elfutils/lib/xstrndup.c`
Purpose: bounded fail-fast string duplication helper. Important symbols: `xstrndup`. Dependencies: `libeu.h`, `system.h` for `mempcpy`, `<string.h>`. Integration role: internal utility for copying possibly unterminated byte ranges into new C strings. Risks/study notes: depends on `strnlen` and `mempcpy` portability shims from `system.h`.

## `sources/elfutils/libasm/Makefile.am`
Purpose: Automake recipe for building `libasm` static, PIC, and shared artifacts plus headers and export map. Important configuration: `VERSION = 1`, `libasm_a_SOURCES`, shared-library link recipe using `libasm.map`, conditional `-lpthread` under `USE_LOCKS`, and manifest generation. Dependencies: `../lib/libeu.a`, `libebl`, `libelf`, `libdw`, `config/eu.am`. Integration role: defines how assembler/disassembler sources become `libasm.so` with symbol versioning and the installed public header. Risks/study notes: shared build depends on whole-archive linking of the PIC archive; export control comes from `libasm.map`, so that file is ABI-critical.

## `sources/elfutils/libasm/asm_abort.c`
Purpose: abort-and-cleanup path for an assembler session. Important symbols: `asm_abort`. Dependencies: `libasmP.h`, `libelf.h`, `__libasm_finictx`, `elf_end`, `unlink`. Integration role: lets callers discard a partially built textual or ELF output context. Risks/study notes: it conditionally calls `elf_end` only for binary mode and always unlinks the temp file if `fd != -1`; ownership cleanup is delegated to `__libasm_finictx`.

## `sources/elfutils/libasm/asm_addint16.c`
Purpose: 16-bit signed integer emission entry point generated by specializing `asm_addint8.c`. Important config: `#define SIZE 16` before inclusion. Dependencies: inherits all logic from `asm_addint8.c`. Integration role: public `asm_addint16` API surface with zero duplicated logic. Risks/study notes: any bug in the template file affects all size-specialized variants.

## `sources/elfutils/libasm/asm_addint32.c`
Purpose: 32-bit signed integer emission specialization of the integer template. Important config: `SIZE 32`. Dependencies/integration/risk: same template-based pattern as `asm_addint16.c`; behavior and hazards come from `asm_addint8.c`.

## `sources/elfutils/libasm/asm_addint64.c`
Purpose: 64-bit signed integer emission specialization of the integer template. Important config: `SIZE 64`. Dependencies/integration/risk: same template-based pattern as the other sized signed emitters; especially relevant because the 64-bit text path in the template emits two `.long` directives.

## `sources/elfutils/libasm/asm_addint8.c`
Purpose: core implementation for emitting signed integers into a section, reused for 8/16/32/64-bit APIs. Important symbols/config: macros `FCT`, `TYPE`, `BSWAP`, size-sensitive text directives, endian fixups using `elf_getident`, and internal alias export via `INTDEF`. Dependencies: `libasmP.h`, `gelf`/ELF constants, `__libasm_ensure_section_space`, `system.h` byte-order macros. Integration role: central binary/text emission primitive for numeric constants in libasm. Risks/study notes: the binary copy branch uses `if (likely (asmscn->type == SHT_NOBITS)) memcpy(...)`, which looks inverted versus the surrounding logic and versus the LEB128/string writers; if intentional it is non-obvious, and if not it would suppress data writes for normal sections.

## `sources/elfutils/libasm/asm_addsleb128.c`
Purpose: emits signed LEB128 values to a section or textual assembly stream. Important symbols: `asm_addsleb128`, temporary encoding buffer, sign-extension termination logic. Dependencies: `libasmP.h`, `__libasm_ensure_section_space`, ELF section type checks. Integration role: DWARF/compact integer emission helper for assemblable content. Risks/study notes: binary path correctly avoids copying into `SHT_NOBITS`; encoding logic is compact but easy to misread because it handles zero as a special fast path.

## `sources/elfutils/libasm/asm_addstrz.c`
Purpose: emits zero-terminated string content. Important symbols: `asm_addstrz`; text-mode escaping for NUL, non-ASCII, backslash, and newline. Dependencies: `libasmP.h`, libc string/ctype/stdio. Integration role: section content builder for string tables or other textual data. Risks/study notes: `SHT_NOBITS` input is validated to be all zero bytes, but the binary branch still unconditionally `memcpy`s the bytes, so study whether `SHT_NOBITS` sections are expected to carry an in-memory backing buffer during construction.

## `sources/elfutils/libasm/asm_adduint16.c`
Purpose: 16-bit unsigned integer emission specialization using the unsigned wrapper template. Important config: `SIZE 16`. Dependencies: inherits implementation from `asm_adduint8.c` and ultimately `asm_addint8.c`. Integration role: public unsigned API. Risks/study notes: semantics are just signed emission of the same bit pattern after a cast.

## `sources/elfutils/libasm/asm_adduint32.c`
Purpose: 32-bit unsigned integer emission specialization. Important config: `SIZE 32`. Dependencies/integration/risk: same template chaining as other unsigned variants.

## `sources/elfutils/libasm/asm_adduint64.c`
Purpose: 64-bit unsigned integer emission specialization. Important config: `SIZE 64`. Dependencies/integration/risk: same as the other unsigned wrappers; inherits the 64-bit text-output split from the signed template.

## `sources/elfutils/libasm/asm_adduint8.c`
Purpose: thin unsigned wrapper that forwards to the signed integer emitter of the same width. Important symbols/config: `UFCT`, `FCT`, type-cast from `uintN_t` to `intN_t`, `INTUSE` internal aliasing. Dependencies: `libasmP.h` and the internal aliases defined in the signed template. Integration role: avoids duplicating endian/output logic for signed vs unsigned fixed-width values. Risks/study notes: relies on two’s-complement bit preservation through the cast; numerically the value changes for large unsigned inputs, but emitted bytes remain the same.

## `sources/elfutils/libasm/asm_adduleb128.c`
Purpose: emits unsigned LEB128 values. Important symbols: `asm_adduleb128`, loop that emits continuation bits into a stack buffer. Dependencies: `libasmP.h`, `__libasm_ensure_section_space`. Integration role: compact integer writer parallel to `asm_addsleb128`. Risks/study notes: unlike the signed variant, termination is simpler; same `SHT_NOBITS` policy applies.

## `sources/elfutils/libasm/asm_align.c`
Purpose: handles section alignment and owns the internal buffer-growth helper. Important symbols: `asm_align`, `__libasm_ensure_section_space`, fill-pattern application, parent-subsection alignment propagation. Dependencies: `libasmP.h`, `system.h`, rwlock macros, allocation routines. Integration role: core section layout primitive used before final ELF emission. Risks/study notes: content blocks are stored as a circular singly linked list; alignment updates take locks on section and possibly parent section, so callers must not create conflicting lock orders elsewhere.

## `sources/elfutils/libasm/asm_begin.c`
Purpose: creates an assembler context for text or binary output and sets up temp-file-backed output. Important symbols: `asm_begin`, `prepare_text_output`, `prepare_binary_output`; initialization of ELF header, section/symbol string tables, and symbol hash. Dependencies: `libasmP.h`, `gelf.h`, `libelf`, `libebl` backend queries, `dwelf_strtab_*`, temp-file and stdio APIs. Integration role: entry point that seeds all later section/symbol operations. Risks/study notes: temp files are created adjacent to the target path; binary mode uses `ELF_C_WRITE_MMAP`; lock initialization happens before later failures, so cleanup paths must be consistent.

## `sources/elfutils/libasm/asm_end.c`
Purpose: finalizes a libasm context by materializing ELF sections/symbol tables/groups or flushing text output, then renaming the temp file into place. Important symbols: `binary_end`, `text_end`, `asm_end`, `free_section`, `__libasm_finictx`; ELF section/symbol construction including `.symtab`, `.strtab`, `.shstrtab`, and optional `SHT_SYMTAB_SHNDX`. Dependencies: `libasmP.h`, `libelf`, `dwelf_strtab`, filesystem APIs (`fchmod`, `rename`). Integration role: the main object-file serialization pipeline for libasm. Risks/study notes: this is the most ABI-sensitive code in libasm; it handles extended section indices and group headers manually. `free_section` appears suspicious for circular content lists because the `while (data != scnp->content)` loop starts at `data == scnp->content`, which would only free the head block and leak later blocks.

## `sources/elfutils/libasm/asm_error.c`
Purpose: thread-local error state and message translation for libasm. Important symbols: `global_error` (`__thread`), `asm_errno`, `__libasm_seterrno`, `asm_errmsg`, and the `msgs[]` table. Dependencies: `libasmP.h`, gettext `_`, `elf_errmsg` for `ASM_E_LIBELF`. Integration role: gives libasm a per-thread errno-style API independent of libc `errno`. Risks/study notes: `asm_errno` clears the stored error on read; `asm_errmsg` checks negative values but not positive out-of-range values, so invalid caller input could index beyond `msgs[]`.

## `sources/elfutils/libasm/asm_fill.c`
Purpose: sets or replaces the fill pattern used by `asm_align`. Important symbols: `asm_fill`, `__libasm_default_pattern`. Dependencies: `libasmP.h`, `system.h`, allocation and memcpy. Integration role: customization hook for padding bytes in generated sections. Risks/study notes: it mutates `asmscn->pattern` without visible locking, so concurrent writers would race.

## `sources/elfutils/libasm/asm_getelf.c`
Purpose: trivial accessor returning the ELF descriptor from an assembler context. Important symbols: `asm_getelf`. Dependencies: `libasmP.h`. Integration role: lets callers integrate with raw libelf APIs after `asm_begin`. Risks/study notes: returns NULL only if `ctx == NULL`; it does not validate mode, so text-mode callers could observe the inactive union member if misused.

## `sources/elfutils/libasm/asm_newabssym.c`
Purpose: defines absolute symbols with explicit value, size, type, and binding. Important symbols: static sentinel section `__libasm_abs_scn`, `asm_newabssym`, duplicate detection via `asm_symbol_tab_insert`, text-mode directive emission. Dependencies: `libasmP.h`, `system.h`, `dwelf_strtab`, `elf_hash`. Integration role: builds absolute-symbol entries for relocation-free constants and section group signatures. Risks/study notes: after taking `ctx->lock`, a `malloc` failure returns NULL without unlocking, which is a lock leak; symbol emission filtering uses `asm_emit_symbol_p` to exclude private `.L*` names from table counts.

## `sources/elfutils/libasm/asm_newcomsym.c`
Purpose: defines COMMON symbols with size and alignment. Important symbols: sentinel section `__libasm_com_scn`, `asm_newcomsym`. Dependencies: same pattern as `asm_newabssym.c`. Integration role: supports uninitialized common storage semantics in emitted objects or text assembly. Risks/study notes: it has the same lock-leak-on-`malloc`-failure pattern as `asm_newabssym`; binding/type are hardcoded to global object symbols.

## `sources/elfutils/libasm/asm_newscn.c`
Purpose: creates new sections, with separate text and binary setup paths. Important symbols: `__libasm_default_pattern`, `text_newscn`, `binary_newscn`, `asm_newscn`, `INTDEF(asm_newscn)`. Dependencies: `libasmP.h`, `libelf`, `dwelf_strtab`, `system.h`. Integration role: foundational section constructor used before writing content and groups. Risks/study notes: the public header comment says “return handle for the named section; if it was not used before create it”, but this implementation always allocates a new section and does not look up an existing one; text mode only prints a `.section` directive and does not track ELF metadata.

## `sources/elfutils/libasm/asm_newscn_ingrp.c`
Purpose: creates a section and immediately links it into a section group. Important symbols: `asm_newscn_ingrp`, group member insertion logic, SHF_GROUP flag update. Dependencies: `libasmP.h`, internal `asm_newscn`, `gelf_getshdr`/`gelf_update_shdr` in binary mode. Integration role: convenience API layering grouping semantics on top of ordinary section creation. Risks/study notes: it assumes the returned section is subsection zero and uses intrusive group-member circular links.

## `sources/elfutils/libasm/asm_newscngrp.c`
Purpose: creates a new ELF section group descriptor. Important symbols: `asm_newscngrp`, `grpname` string-table entry, group ring insertion into `ctx->groups`. Dependencies: `libasmP.h`, `system.h`, `elf_newscn`, `dwelf_strtab`. Integration role: manages COMDAT/group metadata that `asm_end` later serializes as `SHT_GROUP`. Risks/study notes: text mode is explicitly unimplemented and calls `abort()`; there is no visible locking around context mutation here, unlike many other libasm APIs.

## `sources/elfutils/libasm/asm_newsubscn.c`
Purpose: creates or finds ordered subsections under a section. Important symbols: `asm_newsubscn`, linked-list insertion by `subsection_id`. Dependencies: `libasmP.h`, `system.h`. Integration role: supports finer-grained intra-section layout while sharing one ELF section header. Risks/study notes: returned subsection shares the parent fill-pattern pointer without refcounting, and there is no visible locking despite mutating the subsection chain.

## `sources/elfutils/libasm/asm_newsym.c`
Purpose: defines symbols at the current offset in a section, optionally synthesizing temporary local labels. Important symbols: `asm_newsym`, temp label format `.L%07u`, duplicate detection via `asm_symbol_tab_insert`, text-mode directive emission. Dependencies: `libasmP.h`, `system.h`, `dwelf_strtab`, `elf_hash`. Integration role: main symbol-definition API for libasm section content. Risks/study notes: temporary symbol counter increments under the context lock; only non-temp, non-private names contribute to `nsymbol_tab`.

## `sources/elfutils/libasm/asm_scngrp_newsignature.c`
Purpose: replaces the signature symbol associated with a section group. Important symbols: `asm_scngrp_newsignature`. Dependencies: `libasmP.h`. Integration role: small mutator used before final `SHT_GROUP` serialization. Risks/study notes: returns `1` on invalid input instead of the prevailing `0/-1` style and does not set libasm error state.

## `sources/elfutils/libasm/disasm_begin.c`
Purpose: constructs a disassembler context from an `Ebl` backend, optional ELF, and optional symbol callback. Important symbols: `disasm_begin`. Dependencies: `libasmP.h`, `libeblP.h`. Integration role: front door for libasm disassembly services. Risks/study notes: backend support is checked via `ebl->disasm`; failure is reported through libasm’s private error channel.

## `sources/elfutils/libasm/disasm_cb.c`
Purpose: callback-based disassembly driver that delegates to the backend disassembler and tries to mediate symbol lookup. Important symbols: `disasm_cb`, `default_elf_getsym`, `read_symtab`, `read_symtab_exec`, `null_elf_getsym`. Dependencies: `libasmP.h`, `libeblP.h`, libelf symbol APIs. Integration role: bridge between backend CPU disassemblers and higher-level symbolized output. Risks/study notes: ELF symbol ingestion is visibly unfinished (`// XXX` placeholders, no actual storage), so symbolization through the ELF path is only partially implemented; current behavior mostly falls back to user callbacks or no symbol names.

## `sources/elfutils/libasm/disasm_end.c`
Purpose: frees a disassembler context. Important symbols: `disasm_end`. Dependencies: `libasmP.h`. Integration role: lifecycle terminator matching `disasm_begin`. Risks/study notes: intentionally trivial because the context itself owns little besides the struct allocation.

## `sources/elfutils/libasm/disasm_str.c`
Purpose: string-buffer-oriented wrapper over `disasm_cb`. Important symbols: `buffer_cb`, `disasm_str`, local `struct buffer`. Dependencies: `system.h`, `libasmP.h`, internal `disasm_cb`. Integration role: provides the public “write disassembly into caller buffer” API. Risks/study notes: `buffer_cb` can report required extra space, but `disasm_str` does not retry or resize itself, so the caller effectively has to interpret the backend return and possibly call again.

## `sources/elfutils/libasm/libasm.h`
Purpose: public API header for the assembler/disassembler library. Important symbols: opaque types (`AsmCtx_t`, `AsmScn_t`, `AsmScnGrp_t`, `AsmSym_t`, `DisasmCtx_t`), all exported `asm_*` and `disasm_*` functions, callback typedefs. Dependencies: `<gelf.h>`, `<stdint.h>`, `<stdbool.h>`. Integration role: installed consumer-facing contract for object construction and disassembly. Risks/study notes: API docs sometimes imply lookup/reuse behavior not matched by visible implementation (`asm_newscn`); threading guarantees are not documented here even though internal locks exist.

## `sources/elfutils/libasm/libasm.map`
Purpose: linker version script controlling the exported `libasm.so` ABI. Important symbols/config: version node `ELFUTILS_1.0`, global symbol whitelist, `local: *;`. Dependencies: consumed by the shared-library link recipe in `Makefile.am`. Integration role: the file that decides what remains public versus hidden in the final DSO. Risks/study notes: any symbol added here becomes ABI surface; everything omitted stays internal even if present in objects.

## `sources/elfutils/libasm/libasmP.h`
Purpose: internal libasm definitions for structs, error codes, helper prototypes, and internal symbol aliases. Important symbols/config: `AsmScn`, `AsmCtx`, `AsmSym`, `AsmScnGrp`, `DisasmCtx`, `ASM_E_*`, special section sentinels, `__libasm_default_pattern`, `__libasm_ensure_section_space`, `asm_emit_symbol_p`. Dependencies: `libasm.h`, `system.h`, `libebl.h`, `libdwelf.h`, generated `symbolhash.h`. Integration role: private backbone tying together all libasm compilation units. Risks/study notes: struct layout directly drives serialization in `asm_end`; `asm_emit_symbol_p` hardcodes `.L` as private-symbol syntax, with comments noting backend-specific behavior is still a TODO.

## `sources/elfutils/libasm/symbolhash.c`
Purpose: instantiates a dynamic symbol-name hash table specialized for `AsmSym_t *`. Important symbols/config: macro parameters `TYPE AsmSym_t *`, `NAME asm_symbol_tab`, `COMPARE` using `dwelf_strent_str`, inclusion of `dynamicsizehash.c`, hidden `__libasm_next_prime`. Dependencies: `libasmP.h`, `libebl.h`, generic hash templates from `../lib`. Integration role: internal symbol-table engine backing duplicate detection and iteration in libasm. Risks/study notes: behavior comes from template code not shown here (`dynamicsizehash.c`), so zero-hash and resize semantics must be studied in that generic implementation.

## `sources/elfutils/libasm/symbolhash.h`
Purpose: declaration-side instantiation of the symbol hash table type and API. Important symbols/config: same macro parameters as `symbolhash.c`, inclusion of `<dynamicsizehash.h>`. Dependencies: `AsmSym_t`, `dwelf_strent_str`, generic dynamic hash header. Integration role: gives libasm code typed access to `asm_symbol_tab_*` functions and structs. Risks/study notes: compare function is name-based only, so duplicate symbol detection is purely string-equality-driven.

## `sources/elfutils/libcpu/Makefile.am`
Purpose: Automake recipe for CPU-specific disassembler support and the x86 table generator. Important configuration: builds `libcpu.a`/`libcpu_pic.a`, maintainer-mode generation of `*_dis.h`, custom `LEX`/`YACC` prefixes, `-fdollars-in-identifiers`, and `i386_gendis` tooling. Dependencies: `libeu.a`, libasm/libebl/libdw includes, generated defs/mnemonics files. Integration role: turns backend disassemblers and generated x86 decode tables into a reusable internal library. Risks/study notes: non-maintainer builds require pre-generated headers; the build uses GNU extensions in identifiers, which is intentional for operand formatter names.

## `sources/elfutils/libcpu/bpf_disasm.c`
Purpose: eBPF instruction decoder/pretty-printer implementing the backend disassembler callback signature. Important symbols: `bpf_disasm`, `bswap_bpf_insn`, large opcode switch, formatting macros (`REG`, `LOAD`, `STORE`, `J64`, etc.). Dependencies: `bpf.h`, `common.h`, `libeblP.h`, `gelf.h`; uses `MY_ELFDATA` vs backend `ebl->data` for endianness. Integration role: one CPU backend plugged into libasm/libebl disassembly flow. Risks/study notes: symbol callback is unused; invalid or truncated double-word immediate instructions back up `*startp` carefully, so partial-buffer behavior matters for callers.

## `sources/elfutils/libcpu/i386_data.h`
Purpose: large helper header for x86/x86-64 operand decoding and textual formatting used by the table-driven disassembler. Important symbols/config: `struct instr_enc`, many `FCT_*` operand formatter functions, register tables, prefix helpers, and `$`-bearing function names enabled by build flags. Dependencies: compile-time macros from generated `*_dis.h`, `memory-access.h`, `libasm.h`, and `struct output_data` from `i386_disasm.c`. Integration role: shared formatting logic between generated decode tables and the runtime decoder. Risks/study notes: buffer accounting is manual and pervasive; many paths depend on subtle prefix bits and ModR/M/SIB interpretation, so it is a prime bug surface.

## `sources/elfutils/libcpu/i386_disasm.c`
Purpose: table-driven x86 disassembler implementation. Important symbols/config: prefix bit enums, mnemonic string tables, AMD 3DNow handling, `struct output_data`, `i386_disasm`, generated `DISFILE` inclusion, and a mini formatting language over `%m`, `%o.N`, `%l`, `%a`. Dependencies: `libeblP.h`, `memory-access.h`, generated `i386_dis.h`, `i386_mne.h`, and helpers from `i386_data.h`. Integration role: the main x86 backend invoked through libebl/libasm disassembly APIs. Risks/study notes: very complex control flow mixes prefix recognition, table matching, formatting, symbolic comments, and dynamic buffer growth; duplicated `#include <config.h>` is harmless but noticeable; correctness depends heavily on generated tables.

## `sources/elfutils/libcpu/i386_gendis.c`
Purpose: build-time generator front-end that parses x86 instruction definition files and emits generated decode tables. Important symbols: `main`, globals `i386_in`, `outfile`, `infname`, parser entry `i386_parse`. Dependencies: generated lexer/parser (`i386_lex.l`, `i386_parse.y`), `system.h` for `error`, and fallback `error_message_count`. Integration role: maintainer-mode tooling that produces `i386_dis.h`/related generated assets consumed at runtime. Risks/study notes: it exits successfully only if the parser emitted no `error()` diagnostics; runtime libraries do not depend on it directly once generated headers exist.

## `sources/elfutils/libcpu/i386_mne.h`
Purpose: generates the x86 mnemonic enum from the mnemonic list file. Important symbols/config: `MNEFILE` override, `MNE_*` enum constants, `MNE_INVALID`, `MNE_COUNT`. Dependencies: generated `i386.mnemonics`. Integration role: keeps the runtime mnemonic table and generated decode data in sync through a shared enum numbering. Risks/study notes: build correctness depends on the mnemonic file being regenerated consistently with the disassembler tables.

## `sources/elfutils/libcpu/memory-access.h`
Purpose: endianness-aware unaligned integer load helpers, with fast direct-load macros when the host permits unaligned access and packed-union fallbacks otherwise. Important symbols/config: required `MACHINE_ENCODING`, `ALLOW_UNALIGNED` gate, `read_{2,4,8}{u,s}byte_unaligned`, and `_inc` advancing variants. Dependencies: `system.h` for endian macros, `attribute_packed`, and `unlikely`. Integration role: shared binary decoding primitive for CPU disassemblers and any other byte-stream parsers. Risks/study notes: direct-cast mode assumes callers avoid aliasing issues; fallback packed-union mode is more portable but still compiler-extension-heavy.
