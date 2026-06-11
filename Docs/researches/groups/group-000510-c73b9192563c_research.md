## `sources/binutils-gdb/libbacktrace/elf.c`
- Purpose: primary ELF backend for `libbacktrace`. It opens the main executable and shared objects, discovers symbol tables and DWARF sections, resolves separate debug files via build-id/debuglink/altlink, handles PowerPC64 ELFv1 `.opd`, and installs callbacks used by `backtrace_pcinfo` and `backtrace_syminfo`.
- Important symbols/configuration: `BACKTRACE_ELF_SIZE` selects 32/64-bit layouts; local ELF typedefs/structs mirror `Elf_*`; `dwarf_section_names` maps `enum dwarf_section` to section names; `elf_add` is the central loader; `elf_initialize_syminfo`, `elf_syminfo`, and `elf_add_syminfo_data` build/query sorted symbol tables; `backtrace_initialize` drives module discovery with `dl_iterate_phdr`.
- Compression/tooling-relevant implementation: this file embeds full decompression paths for old `.zdebug` (`elf_uncompress_zdebug`), ELF `SHF_COMPRESSED` sections via zlib/zstd (`elf_uncompress_chdr`, `elf_zlib_inflate*`, `elf_zstd_*`), and `.gnu_debugdata` LZMA/XZ minidebug handling (`elf_uncompress_lzma*`). Test hooks are exported as `backtrace_uncompress_zdebug`, `backtrace_uncompress_zstd`, and `backtrace_uncompress_lzma`.
- Dependencies: relies on `internal.h` services (`backtrace_open/get_view/release_view/close`, `backtrace_alloc/free`, atomic helpers, `backtrace_dwarf_add`, `backtrace_qsort`), system file APIs, and optionally `dl_iterate_phdr` / `link.h`.
- Integration role: this is the ELF-side implementation of `backtrace_initialize`; it populates `state->syminfo_fn`, appends module-local symbol data to `state->syminfo_data`, and passes assembled DWARF buffers to `backtrace_dwarf_add`.
- Risks: very large parsing surface with many custom decompressors and hand-rolled bitstream decoders; many failure paths intentionally “carry on” after decompression failure, which improves robustness but can silently drop file/line data; endianness/alignment handling is delicate; concurrent initialization uses lock-free append/CAS and comments admit potential leaks/races during parallel setup.
- Study notes: start from `backtrace_initialize -> elf_add`; then trace the debug-file search order (`build-id`, `debuglink`, `debugaltlink`, `.gnu_debugdata`); finally inspect how compressed sections are converted into `struct dwarf_sections` before `backtrace_dwarf_add`.

## `sources/binutils-gdb/libbacktrace/fileline.c`
- Purpose: lazy, cross-platform bootstrap for file/line and symbol lookup. It finds the current executable, opens it, calls the platform-specific `backtrace_initialize`, and exposes the public `backtrace_pcinfo` / `backtrace_syminfo` entry points.
- Important symbols/configuration: `fileline_initialize` is the key once-only initializer; it tries up to 10 executable-name sources (`state->filename`, `getexecname`, `/proc/*`, sysctl variants, Mach-O dyld path, Windows APIs); `backtrace_syminfo_to_full_callback` and its paired error callback adapt symbol-only results into full backtrace callbacks.
- Dependencies: depends on `internal.h` state layout and initialization hooks, plus OS-specific facilities such as `sysctl`, `_NSGetExecutablePath`, `_pgmptr`, and `GetModuleFileNameA`.
- Integration role: sits above the object-format backends. It does not parse debug formats itself; it ensures `state->fileline_fn` and `state->syminfo_fn` are installed before any public lookup call.
- Risks: initialization is intentionally racy in threaded mode and may leak one of two concurrently created data sets; executable path discovery is heuristic and platform-fragile; once `fileline_initialization_failed` is set, all later lookups fail fast.
- Study notes: read this with `internal.h` and one backend (`elf.c` or `macho.c`) to see the full call chain from public API to format-specific loader.

## `sources/binutils-gdb/libbacktrace/filetype.awk`
- Purpose: tiny build/helper script that classifies a file by magic bytes and prints a backend tag such as `elf32`, `elf64`, `pecoff`, `xcoff32`, `xcoff64`, or `macho`.
- Important symbols/configuration: each pattern matches only on `NR == 1`, so it assumes the first input record contains the file header bytes; magic constants are encoded as octal escapes.
- Dependencies: pure `awk`; no repository-local code dependencies.
- Integration role: likely used by configure/build/test plumbing to choose the matching object-format backend or test path.
- Risks: behavior depends on how binary data is fed into `awk`; it only checks prefixes and does not validate the rest of the header; there is no fallback output for unknown formats.
- Study notes: this is classification-only logic, not parsing logic. Backend-specific validation still happens in C (`elf.c`, `macho.c`, etc.).

## `sources/binutils-gdb/libbacktrace/install-debuginfo-for-buildid.sh.in`
- Purpose: test helper that extracts an ELF build-id from a binary and installs a split-debug file in the GDB/libbacktrace build-id directory layout: `$build_id_dir/aa/bb... .debug`.
- Important symbols/configuration: tool placeholders `@SED@`, `@AWK@`, `@GREP@`, `@OBJCOPY@`, `@READELF@`, `@MKDIR_P@` are substituted by configure; `readelf -n` plus `grep "Build ID"` and `awk '{print $3}'` extracts the hex build-id.
- Dependencies: external binutils-style tools and POSIX shell; output path format matches `elf_open_debugfile_by_buildid` in `elf.c`.
- Integration role: supports tests for separate debuginfo lookup by populating the same directory convention that the ELF backend searches at runtime.
- Risks: parsing `readelf` text output is brittle across localization/format drift, though `LANG=C` reduces that risk; script assumes the input binary actually has a build-id note.
- Study notes: useful to compare directly with `SYSTEM_BUILD_ID_DIR` and `elf_open_debugfile_by_buildid` in `elf.c`.

## `sources/binutils-gdb/libbacktrace/instrumented_alloc.c`
- Purpose: test-only allocator shim that injects deterministic allocation failures into `alloc.c`.
- Important symbols/configuration: it includes `alloc.c` after redefining `malloc` and `realloc` to `instrumented_malloc` / `instrumented_realloc`; counters `nr_allocs` and `fail_at_alloc` drive failure injection; exported helpers are `at_fail_alloc_p`, `get_nr_allocs`, and `set_fail_at_alloc`.
- Dependencies: `alloc.c` implementation, `internal.h`, and standard allocation APIs.
- Integration role: lets tests exercise allocation-failure paths inside libbacktrace’s own allocator logic without modifying production code.
- Risks: global counters are process-wide and not thread-safe; only `malloc`/`realloc` inside included `alloc.c` are intercepted; allocation counting increments on successful `realloc` too, which tests must account for.
- Study notes: the include-time macro trick is the key design point here; it isolates instrumentation to one compilation unit.

## `sources/binutils-gdb/libbacktrace/internal.h`
- Purpose: central internal contract shared by all libbacktrace backends and support code.
- Important symbols/configuration: compiler-compat attribute macros; atomic abstraction layer (`backtrace_atomic_*`) with fallbacks over `__atomic` or `__sync`; core `struct backtrace_state`; `fileline` and `syminfo` callback typedefs; file-view API; allocator/vector APIs; DWARF section enum and `struct dwarf_sections`; test-only decompression hooks.
- Dependencies: assumes `sys/types.h` and public `backtrace.h` are already included; many declarations are implemented elsewhere (`alloc.c`, object-format backends, DWARF reader).
- Integration role: this is the glue between public API and per-format loaders. `elf.c`, `macho.c`, and `fileline.c` all depend on the state layout and helper declarations here.
- Risks: several fallback macros abort at runtime if atomic/sync support is unavailable but unexpectedly used; comments document intentional races/leaks in threaded initialization; ABI changes to `struct backtrace_state` would ripple across all backends.
- Study notes: understanding this header makes the rest of the subset much easier, especially the ownership model around `fileline_fn`, `syminfo_fn`, and persistent data pointers.

## `sources/binutils-gdb/libbacktrace/macho.c`
- Purpose: Mach-O backend mirroring ELF functionality at a smaller scope. It parses Mach-O headers/load commands, collects DWARF sections from `__DWARF`, loads symbol tables, handles fat binaries, and optionally resolves external dSYM bundles by UUID.
- Important symbols/configuration: local structs model Mach-O headers, fat headers, load commands, segments, sections, symbol tables, and UUIDs; `macho_add` is the central loader; `macho_add_fat` selects the right architecture slice; `macho_add_symtab` builds sorted `macho_symbol` arrays; `macho_add_dsym` searches `foo.dSYM/Contents/Resources/DWARF/foo`.
- Dependencies: `internal.h` helpers, Mach-O dyld APIs when available, standard directory/string APIs, and `backtrace_dwarf_add`.
- Integration role: provides the Mach-O implementation of `backtrace_initialize`; in dyld-enabled builds it iterates loaded images and installs a global `macho_syminfo` callback plus the best available fileline resolver.
- Risks: parser support is narrower than ELF support: no separate decompression logic here, limited section-name coverage, and architecture matching in fat binaries checks CPU type but not subtype; dSYM lookup is path-convention based and may miss nonstandard layouts.
- Study notes: compare `macho_add` with `elf_add` for the common pattern: parse container, build symbol index, gather DWARF buffers, then call `backtrace_dwarf_add`.
