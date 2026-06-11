## `sources/binutils-gdb/libiberty/rust-demangle.c`
- Purpose: libiberty Rust symbol demangler supporting legacy `_ZN...E` and v0 `_R...` encodings, exposed via `rust_demangle_callback` and `rust_demangle`.
- Important symbols: `struct rust_demangler` carries parser state, callback output, version, recursion limit, and lifetime depth; parsing helpers include `parse_integer_62`, `parse_ident`, `parse_hex_nibbles`; main printers/parsers are `print_ident`, `demangle_path`, `demangle_type`, `demangle_const`, `demangle_dyn_trait`.
- Dependencies/integration: uses `safe-ctype.h` character macros, `demangle.h` callback ABI, and `libiberty.h`; integrates as the Rust-specific demangler backend for libiberty clients.
- Risks/study notes: explicit recursion limiting and lifetime-count cap mitigate hostile symbols; backreferences (`B`) and punycode decoding make control flow nontrivial; legacy escape handling is intentionally permissive on unknown escapes; dynamic allocation is localized to punycode output and final growable buffer.

## `sources/binutils-gdb/libiberty/safe-ctype.c`
- Purpose: locale-independent `ctype` replacement tables backing `safe-ctype.h` macros with defined behavior for all `char` values and `EOF`.
- Important symbols/config: `_sch_istable`, `_sch_tolower`, `_sch_toupper`; mask macros (`L`, `XL`, `U`, `D`, `P`, etc.); compile-time requirement `EOF == -1`; `HOST_CHARSET` gates ASCII vs EBCDIC handling.
- Dependencies/integration: depends on `ansidecl.h`, `safe-ctype.h`, and `stdio.h`; this is foundational infrastructure for parsers/lexers elsewhere in libiberty, including Rust demangling.
- Risks/study notes: only ASCII tables are implemented; EBCDIC and unknown host charsets hard-fail at compile time; bytes 128-255 are deliberately classified as false in ASCII mode, which is safe but intentionally non-locale-aware.

## `sources/binutils-gdb/libiberty/setenv.c`
- Purpose: fallback `setenv`/`unsetenv` implementation built around direct manipulation of `__environ`.
- Important symbols/config: `last_environ` tracks whether libiberty owns the current environment array; `LOCK`/`UNLOCK` are no-ops, explicitly making the implementation MT-Unsafe.
- Dependencies/integration: includes `config.h`, standard C headers, `environ.h`, and errno plumbing; serves as a portability layer when the platform lacks reliable environment mutation APIs.
- Risks/study notes: no validation of `name` contents is visible; `unsetenv` assumes `__environ` is non-NULL; replacing a too-short entry allocates a new string but does not free the old one, so repeated overwrites can leak memory.

## `sources/binutils-gdb/libiberty/setproctitle.c`
- Purpose: minimal compatibility stub for `setproctitle`.
- Important symbols/config: single `setproctitle(const char *name, ...)`; actual behavior is compiled only when `PR_SET_NAME` is available and simply calls `prctl(PR_SET_NAME, name)`.
- Dependencies/integration: guarded by `HAVE_SYS_PRCTL_H` and `PR_SET_NAME`; intended as a convenience API inside libiberty consumers.
- Risks/study notes: varargs are ignored despite BSD-compatible signature; behavior is Linux-specific and only updates the kernel thread name/`comm`, not necessarily the full process title shown by all `ps` variants.

## `sources/binutils-gdb/libiberty/sha1.c`
- Purpose: SHA-1 implementation for streaming, buffer hashing, and optional x86 SHA-extension acceleration.
- Important symbols/config: public API includes `sha1_init_ctx`, `sha1_read_ctx`, `sha1_finish_ctx`, `sha1_stream`, `sha1_buffer`, `sha1_process_bytes`, `sha1_choose_process_bytes`; core compression is `sha1_process_block`; hardware path is `sha1_hw_process_bytes`/`sha1_hw_process_block` under `HAVE_X86_SHA1_HW_SUPPORT`.
- Dependencies/integration: uses `sha1.h`, `config.h`, optional `x86intrin.h`/`cpuid.h`, and `unlocked-io.h`; consumers can select a processing function at runtime based on CPU features.
- Risks/study notes: SHA-1 is cryptographically obsolete for collision resistance; code is careful about endian conversion and some unaligned inputs, but relies on alignment guarantees in result buffers; software and hardware byte-processing paths are duplicated, so maintenance drift is a concern.

## `sources/binutils-gdb/libiberty/sigsetmask.c`
- Purpose: compatibility wrapper for old BSD-style `sigsetmask`.
- Important symbols/config: only compiled when `SIG_SETMASK` exists; `sigsetmask(int set)` translates only the all-clear case via `sigprocmask`.
- Dependencies/integration: depends on `signal.h` and `ansidecl.h`; fills a portability gap for legacy callers.
- Risks/study notes: this is not a full emulation: any nonzero `set` aborts, and the function always returns `1` instead of the real previous mask. Treat it as a narrow compatibility stub, not a faithful implementation.

## `sources/binutils-gdb/libiberty/simple-object-coff.c`
- Purpose: COFF/PE object backend for the generic simple-object layer, including Microsoft BigObj support.
- Important symbols/config: on-disk structs `external_filehdr`, `external_filehdr_bigobj`, `external_scnhdr`, `external_syment`; state structs `simple_object_coff_read` and `simple_object_coff_attributes`; backend entry table `simple_object_coff_functions`; key operations are `simple_object_coff_match`, `*_find_sections`, and `*_write_to_file`.
- Dependencies/integration: relies on `simple-object-common.h` endian helpers and `simple-object.c` vtable dispatch; string-table lookups resolve long section names and writing emits minimal section/file symbols.
- Risks/study notes: BigObj detection is GUID-based and regular COFF matching rejects non-relocatable flags; section alignment in `simple_object_coff_write_to_file` appears wrong because `new_offset` is derived from `offset & mask` instead of rounding up `offset`, so padding may never be written; writer only emits a minimal symbol table, suitable for debug-container style output rather than full assembler fidelity.

## `sources/binutils-gdb/libiberty/simple-object-common.h`
- Purpose: shared ABI/contracts for simple-object backends plus endian load/store helpers.
- Important symbols/config: `simple_object_read_struct`, `simple_object_attributes_struct`, `simple_object_write_struct`, section/buffer linked-list nodes, `SIMPLE_OBJECT_MATCH_HEADER_LEN`, and the `simple_object_functions` backend vtable; inline `simple_object_fetch_*` / `simple_object_set_*` cover 16/32/64-bit big- and little-endian access.
- Dependencies/integration: included by all format backends and the generic dispatcher; references public `simple-object.h` types and allocation helpers from libiberty.
- Risks/study notes: `ulong_type` falls back to `unsigned long` when no explicit 64-bit type is configured, so large-file/object support depends on build configuration; this header provides raw conversions only, leaving bounds validation to callers.

## `sources/binutils-gdb/libiberty/simple-object-elf.c`
- Purpose: ELF backend for simple-object, supporting format matching, section enumeration, minimal object writing, and LTO debug-section extraction/copy.
- Important symbols/config: external ELF header/section/symbol structs, `elf_type_functions` dispatch tables, `ELF_FETCH_*`/`ELF_SET_*` macros, state structs `simple_object_elf_read`/`_attributes`/`_write`, and backend table `simple_object_elf_functions`; standout routine is `simple_object_elf_copy_lto_debug_sections`.
- Dependencies/integration: depends heavily on `simple-object-common.h` for endian access, and plugs into `simple-object.c` for generic open/read/write flows; handles extended section counts (`SHN_XINDEX`) and a historical GNU binutils large-index quirk.
- Risks/study notes: `copy_lto_debug_sections` is the most complex path here, rewriting section mappings, symbol tables, group sections, relocations, and optional `SHT_SYMTAB_SHNDX`; writing path creates a minimal `ET_REL` with section headers and `.shstrtab`, not a full linker-produced object; careful study should focus on section remapping and symbol discard rules.

## `sources/binutils-gdb/libiberty/simple-object-mach-o.c`
- Purpose: Mach-O backend for simple-object, with GNU extensions for long section names and logical-section wrapping inside a single Mach-O section.
- Important symbols/config: Mach-O header/load-command/section structs; magic/filetype constants; GNU extension markers `GNU_SECTION_NAMES`, `GNU_WRAPPER_SECTS`, `GNU_WRAPPER_INDEX`, `GNU_WRAPPER_NAMES`; main routines are `simple_object_mach_o_match`, `simple_object_mach_o_segment`, and `simple_object_mach_o_write_segment`.
- Dependencies/integration: requires caller-provided `segment_name` during read matching; integrates through the shared vtable and uses common endian helpers for both 32-bit and 64-bit Mach-O.
- Risks/study notes: interoperability depends on GNU-specific conventions, not plain Mach-O alone; without wrapper mode, names are split on `segment,section` syntax and truncated to Mach-O’s 16-byte fields; 64-bit support is conditional on `UNSIGNED_64BIT_TYPE`.

## `sources/binutils-gdb/libiberty/simple-object-xcoff.c`
- Purpose: XCOFF backend for AIX-style objects, including special discovery of `.go_export` data encoded as an XCOFF csect.
- Important symbols/config: XCOFF32/64 file and section headers, `external_syment`/`external_auxent`, magic constants `U802TOCMAGIC` and `U64_TOCMAGIC`, backend table `simple_object_xcoff_functions`; notable routines are `simple_object_xcoff_match`, `*_find_sections`, and `*_write_to_file`.
- Dependencies/integration: big-endian only, built on `simple-object-common.h`; `find_sections` can enumerate normal sections and then inspect the symbol table to synthesize a `.go_export` callback from csect metadata.
- Risks/study notes: writer logic looks fragile: `simple_object_xcoff_write_scnhdr` and `*_write_to_file` cast `sobj->data` to `simple_object_xcoff_read *` even though `start_write` stores attributes, and 64-bit setters in `write_scnhdr` are wired to 32-bit functions; like COFF, alignment rounding appears incorrect in the section-writing loop.

## `sources/binutils-gdb/libiberty/simple-object.c`
- Purpose: format-agnostic façade for opening object files, enumerating sections, copying LTO debug sections, and creating/writing minimal object containers.
- Important symbols/config: `format_functions[]` orders backend probing as ELF, Mach-O, COFF, XCOFF; core APIs are `simple_object_start_read`, `simple_object_find_sections`, `simple_object_find_section`, `simple_object_fetch_attributes`, `simple_object_start_write`, `simple_object_write_create_section`, `simple_object_write_add_data`, and `simple_object_copy_lto_debug_sections`.
- Dependencies/integration: depends on every backend vtable plus `simple-object-common.h`; `simple_object_internal_read`/`write` centralize `lseek` + `read`/`write` error handling.
- Risks/study notes: all I/O is positional and repeated `lseek`-based, which is simple but not optimized; `simple_object_copy_lto_debug_sections` opens destination with mode `00777`; LTO-section selection/renaming is string-pattern-based in `handle_lto_debug_sections`, so behavior is intentionally convention-driven rather than schema-driven.

## `sources/binutils-gdb/libiberty/snprintf.c`
- Purpose: tiny portability wrapper providing `snprintf` in terms of `vsnprintf`.
- Important symbols/config: only exported symbol is `snprintf`; local prototype declares `vsnprintf`.
- Dependencies/integration: depends on `stdarg.h`, `stddef.h`, and an external/system `vsnprintf`; useful on targets that have `vsnprintf` but not `snprintf`.
- Risks/study notes: correctness and C99 return-value semantics are entirely delegated to the platform `vsnprintf`; there is no fallback formatting engine here.
