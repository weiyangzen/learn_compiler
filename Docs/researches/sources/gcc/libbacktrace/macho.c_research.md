# Research: sources/gcc/libbacktrace/macho.c

## Purpose
`macho.c` is the Mach-O backend for `libbacktrace`. It parses Mach-O executables, dylibs, fat/universal binaries, symbol tables, and `__DWARF` segments; it optionally follows `.dSYM` bundles by UUID; and it installs the file/line and symbol lookup callbacks used by the generic front end in `fileline.c`.

## Important APIs/Data Structures
- `backtrace_initialize(...)`: Mach-O-specific initialization entrypoint, with separate implementations depending on whether dyld APIs are available.
- `macho_add(...)`: core parser for one Mach-O image, including fat-binary dispatch, load-command scanning, symbol loading, DWARF collection, and `.dSYM` fallback.
- `macho_add_fat(...)`: selects the architecture-specific subimage from a universal binary.
- `macho_add_symtab(...)`, `macho_syminfo(...)`: build and query sorted symbol arrays for address-to-symbol lookup.
- `macho_add_dwarf_section(...)` and `macho_add_dwarf_segment(...)`: collect relevant DWARF sections from `__DWARF` segments into `struct dwarf_sections`.
- `macho_add_dsym(...)`: constructs the conventional `foo.dSYM/Contents/Resources/DWARF/foo` path and loads a matching UUID-bearing debug companion.
- `struct macho_syminfo_data` and `struct macho_symbol`: per-module symbol storage linked through `state->syminfo_data`.
- Local header structs for Mach-O file headers, fat-arch headers, load commands, segment commands, sections, UUID commands, and symbol table entries.

## Control Flow
At the top level, `backtrace_initialize(...)` either uses dyld enumeration (`_dyld_image_count`, `_dyld_get_image_name`, `_dyld_get_image_vmaddr_slide`) or a single direct-file parse, depending on build configuration. In dyld mode it iterates every loaded image, opens each file, computes its slide/base address, and calls `macho_add(...)` so DSOs contribute both symbols and DWARF info.

`macho_add(...)` starts by mapping the Mach-O header and distinguishing between thin 32-bit, thin 64-bit, and fat/universal binaries. Fat binaries are delegated to `macho_add_fat(...)`, which chooses the subimage whose CPU type matches the current build target and recursively re-enters `macho_add(...)` at the selected offset. For thin files, `macho_add(...)` verifies the file type, maps the load-command block, and scans each command.

During the load-command scan, `LC_SEGMENT` and `LC_SEGMENT_64` commands named `__DWARF` are unpacked section-by-section by `macho_add_dwarf_segment(...)`; `LC_SYMTAB` optionally feeds `macho_add_symtab(...)`; and `LC_UUID` records the UUID for later matching. After closing the descriptor, the function rejects UUID mismatches when parsing a `.dSYM` candidate, passes any collected DWARF section table to `backtrace_dwarf_add(...)`, and if no DWARF was found but a UUID exists, tries `macho_add_dsym(...)` to load external debug information from the conventional bundle path.

`macho_add_symtab(...)` maps the raw symbol and string tables, filters for defined non-stab symbols, strips a leading underscore from symbol names, adds base-address slides, sorts the entries, appends a sentinel, and links the resulting module into `state->syminfo_data`. `macho_syminfo(...)` later walks that module chain and uses `bsearch` to locate the symbol whose address range contains the requested PC.

## Dependencies
- `internal.h` for `backtrace_state`, atomics, `struct dwarf_sections`, `backtrace_dwarf_add`, allocation helpers, and base-address handling.
- `backtrace.h` for public callback types.
- `config.h` and optional `<mach-o/dyld.h>` for runtime image enumeration on Darwin.
- File/view helpers `backtrace_open`, `backtrace_get_view`, `backtrace_release_view`, and `backtrace_close`.
- Standard C library functions such as `memcmp`, `memcpy`, `strcmp`, `strrchr`, `strlen`, `bsearch`, and `abort`.

## Integration Points
- Called from `fileline.c:fileline_initialize(...)` through the common `backtrace_initialize(...)` contract.
- Hands collected DWARF sections to `backtrace_dwarf_add(...)`, so the actual line-table decoding is shared with the ELF backend.
- Populates `state->syminfo_fn` with `macho_syminfo` when any module supplies symbols, otherwise installs `macho_nosyms`.
- Uses `state->syminfo_data` as a shared per-module chain, similar to the ELF backend.
- Relies on Darwin `.dSYM` bundle layout conventions and Mach-O UUID matching to associate stripped binaries with separate debug info.

## Risks
- The fat-binary selector only matches CPU type and explicitly leaves CPU subtype as a `FIXME`, so architecture variants may be mis-selected on unusual platforms.
- DWARF sections are mapped one section at a time rather than coalesced, which is simpler but may cost more view bookkeeping and resource retention.
- `.dSYM` discovery is convention-based; nonstandard bundle locations or renamed debug files will not be found.
- Symbol-range lookup depends on sentinel ordering and adjacent-address comparisons, so malformed symbol tables can produce brittle edge cases.
- Like `elf.c`, threaded initialization can leak one module’s symbol list if multiple threads populate the state concurrently.

## Test/Build Signals
- Build behavior changes when `HAVE_MACH_O_DYLD_H` is enabled, so Darwin and non-Darwin configurations exercise distinct initialization paths.
- Clear parser diagnostics such as `"executable file is not in Mach-O format"`, `"executable file is not an executable"`, `"could not find executable in fat file"`, and `"symbol string index out of range"` are useful failure-path signals.
- The file’s heavy use of binary structure copies and per-command dispatch makes it a good target for fixture-based parser tests using thin, fat, stripped, and `.dSYM`-backed Mach-O samples.
