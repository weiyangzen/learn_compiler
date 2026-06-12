# Research: sources/gcc/libbacktrace/xcoff.c

## Purpose
Implements libbacktrace support for AIX XCOFF executables, archives, and shared libraries, including both DWARF-based and native line-number-based file/line lookup.

## Important APIs and Data Structures
- XCOFF layout structs for file headers, section headers, symbols, aux entries, and line-number records.
- Runtime lookup containers `xcoff_symbol`, `xcoff_syminfo_data`, `xcoff_func`, `xcoff_incl`, and `xcoff_fileline_data`.
- `xcoff_initialize_syminfo` builds sorted symbol tables for `xcoff_syminfo`.
- `xcoff_initialize_fileline`, `xcoff_lookup_pc`, and `xcoff_fileline` implement native line-table translation when DWARF is absent.
- `xcoff_add`, `xcoff_armem_add`, and `xcoff_add_shared_libs` load main executables, archive members, and dynamically loaded libraries.

## Control Flow
`xcoff_add` validates the header, locates `.text`, computes the load base adjustment, reads symbol and string tables, and installs symbol lookups if available. It then prefers DWARF: all recognized DWARF sections are mapped together and passed to `backtrace_dwarf_add`. If no DWARF view exists but line-number tables do, it walks symbols and aux entries to build function and include-file vectors, then uses bsearch-based lookup over PCs and line-number offsets at runtime. `backtrace_initialize` loads the main executable and optionally enumerates shared libraries with `loadquery`, including archive-member resolution on AIX big archives.

## Dependencies
Depends on file-view helpers, `backtrace_qsort`, vector allocation helpers, DWARF integration, and AIX-specific runtime loader APIs from `<sys/ldr.h>` when available.

## Integration Points
This is the AIX format backend that populates `state->syminfo_fn`, `state->syminfo_data`, `state->fileline_data`, and the selected fileline callback. It is one of the most complex bridges between raw object metadata and libbacktrace's platform-independent callback APIs.

## Risks
The code manages multiple binary layouts, endianness assumptions, archive traversal, section-relative addresses, and fallback line-number semantics, so small arithmetic mistakes can break symbolization badly. Some symbol-name paths duplicate strings while others borrow string-table storage, increasing lifetime complexity. The native line-number path is only taken when DWARF is absent, which means two substantially different debug pipelines must remain consistent.

## Test/Build Signals
No dedicated XCOFF test file is listed, so confidence comes mainly from source review and platform builds. The code has many compile-time switches (`BACKTRACE_XCOFF_SIZE`, `HAVE_LOADQUERY`) indicating distinct AIX runtime configurations that need coverage elsewhere.
