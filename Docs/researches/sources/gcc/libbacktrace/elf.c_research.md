# Research: sources/gcc/libbacktrace/elf.c

## Purpose
`elf.c` is the ELF-format backend for `libbacktrace`. It discovers symbol tables and DWARF sections for the main executable and loaded shared objects, resolves split-debug side files, decompresses compressed debug payloads, and installs the file/line and symbol lookup callbacks that `backtrace_pcinfo` and `backtrace_syminfo` use through `struct backtrace_state`.

## Important APIs/Data Structures
- `backtrace_initialize(...)`: ELF-specific initialization entrypoint declared in `internal.h`. It populates `state->syminfo_fn` and returns the effective file/line resolver through `fileline_fn`.
- `elf_add(...)`: core worker that parses one ELF image or in-memory mini-debug blob, discovers symbols/DWARF, and hands DWARF payloads to `backtrace_dwarf_add(...)`.
- `elf_initialize_syminfo(...)`, `elf_add_syminfo_data(...)`, `elf_syminfo(...)`: build and query sorted symbol arrays for address-to-symbol lookup.
- `struct elf_syminfo_data`: per-module symbol metadata chained through `state->syminfo_data`.
- `struct elf_symbol`: sorted symbol entries used by `bsearch`.
- `struct debug_section_info`: local metadata for DWARF sections, including offsets, sizes, view-backed data pointers, and compression flags.
- `struct phdr_data` and `phdr_callback(...)`: glue for `dl_iterate_phdr`, used to load debug data from DSOs and PIE executables with their actual load addresses.
- ELF local type definitions such as `b_elf_ehdr`, `b_elf_shdr`, `b_elf_sym`, `b_elf_note`, and `struct libbacktrace_base_address`: these avoid depending on system `<elf.h>` layout details and let the file compile in either 32-bit or 64-bit mode selected by `BACKTRACE_ELF_SIZE`.
- Test hooks `backtrace_uncompress_zdebug`, `backtrace_uncompress_zstd`, and `backtrace_uncompress_lzma`: exported wrappers around the local decompression implementations.

## Control Flow
`backtrace_initialize(...)` starts by calling `elf_add(...)` on the main executable when a zero base address is safe. If the file is ET_DYN or FDPIC handling requires runtime base addresses, final module enumeration is deferred to `dl_iterate_phdr(...)`. The `phdr_callback(...)` function then re-opens each mapped object, computes its base address from `dlpi_addr`, and reuses `elf_add(...)` so every module contributes optional DWARF and symbol metadata.

Inside `elf_add(...)`, the file first validates the ELF header, endian/class fields, and section-table metadata. It scans section headers once to find symbol tables, locate target DWARF sections, and recognize side channels such as `.note.gnu.build-id`, `.gnu_debuglink`, `.gnu_debugaltlink`, `.gnu_debugdata`, and PowerPC64 ELFv1 `.opd`. If a symbol table exists, the code maps the symbol and string tables, filters to defined function/object symbols, adjusts addresses for module base address and `.opd` descriptors, sorts them, and appends the resulting `elf_syminfo_data` node to `state->syminfo_data`.

For debug info, `elf_add(...)` first prefers external debug files. It follows the GNU build-id cache, then `.gnu_debuglink`, then `.gnu_debugaltlink`, recursively calling `elf_add(...)` on the resolved file. If `.gnu_debugdata` is present, it LZMA-decompresses the embedded mini-debug ELF image and recursively parses that in-memory copy. Only after those fallbacks does it map local DWARF sections, either in one large shared view or as split per-section views when the address range is too sparse.

Compressed debug sections are normalized in two passes: old `.zdebug_*` sections are inflated with the zlib-gnu path, and official ELF `SHF_COMPRESSED` sections are decompressed via `elf_uncompress_chdr(...)`, which supports zlib and zstd. Once all requested sections are materialized, the file builds a `struct dwarf_sections` table and passes it to `backtrace_dwarf_add(...)`, which is the handoff into the DWARF line-program/parser layer. On any error path, mapped views, temporary allocations, descriptors, and decompression buffers are released before returning failure.

## Dependencies
- Internal library contracts from `internal.h`: `backtrace_state`, `fileline`, `backtrace_dwarf_add`, `backtrace_alloc/free`, `backtrace_get_view/release_view`, `backtrace_close`, atomics, and `libbacktrace_base_address`.
- Public callbacks/types from `backtrace.h`.
- Platform/runtime features from `config.h`, notably `HAVE_DL_ITERATE_PHDR`, `HAVE_LINK_H`, `HAVE_READLINK`, `HAVE_LSTAT`, and the configured `BACKTRACE_ELF_SIZE`.
- OS facilities such as `dl_iterate_phdr`, `stat`/`lstat`, `readlink`, and file descriptors.
- Standard library helpers: `memcmp`, `strcmp`, `strncmp`, `bsearch`, and `abort`.

## Integration Points
- Called indirectly by `fileline.c:fileline_initialize(...)` through the format-agnostic `backtrace_initialize(...)` declaration in `internal.h`.
- Supplies `state->syminfo_fn = elf_syminfo` when at least one module contributes symbols; otherwise installs `elf_nosyms`.
- Supplies `fileline_fn` either from `backtrace_dwarf_add(...)` or leaves `elf_nodebug` so higher layers can degrade gracefully.
- Shares `state->syminfo_data` across multiple ELF modules, so main executable and DSOs participate in one lookup chain.
- Uses `backtrace_syminfo_to_full_callback(...)` in the no-DWARF path so symbol-only images can still satisfy full backtrace requests with function names but no file/line.
- Exposes decompression helpers as test-only hooks consumed by dedicated unit tests elsewhere in the libbacktrace subtree.

## Risks
- `elf.c` is large and implements multiple binary parsers plus zlib, zstd, and LZMA decompressors in one file, so memory-safety and integer-overflow edges are a primary maintenance risk.
- Correct symbol resolution depends on many ABI-specific details: PIE vs ET_DYN, FDPIC relocation, PowerPC64 ELFv1 `.opd` descriptors, and separate-debug file conventions.
- Recursive fallback into build-id/debuglink/altlink/gnu_debugdata means partial corruption can trigger deep, hard-to-reason failure paths.
- Threaded initialization is intentionally lossy: concurrent initializations can leak one of the generated data sets, matching the broader library design but still relevant for long-lived processes.
- Some lookup heuristics intentionally mirror GNU toolchain behavior, such as the legacy section-index adjustment for old binutils. Those compatibility branches are fragile and easy to regress.

## Test/Build Signals
- Compile-time gating is significant: the file only works when configure provides a consistent `BACKTRACE_ELF_SIZE` and optional feature macros.
- The exported decompression wrappers are explicitly documented in `internal.h` as test hooks, indicating direct coverage expectations for zlib/zstd/LZMA support.
- Failure messages are specific (`"executable file is not ELF"`, `"symbol string index out of range"`, `"ELF symbol table strtab link out of range"`), which is useful for integration tests that assert parser behavior.
- Successful builds must link against the rest of libbacktrace’s allocation, view-management, and DWARF parsing layers; `elf.c` is not independently useful without those collaborators.
