# Research: sources/gcc/gcc/collect2-aix.cc

## Purpose
`collect2-aix.cc` is the cross-AIX object/archive reader used by `collect2` when native COFF/XCOFF inspection is needed but system `ldfcn` support is not available or not usable in a cross-build. It provides a minimal `ldopen`/`ldtbread`/`ldgetname`/`ldclose` compatibility layer backed by direct mmap-based parsing of big AIX archives and 32/64-bit XCOFF symbol tables.

## Important APIs/data structures
- Endian/object helpers: `read_value`, `READ_FIELD`, `READ_OBJECT`, `COPY_FIELD`, `OBJECT_FIELD`, and `FIELD_SIZE`.
- Safety helpers: `string_within_bounds_p`, `within_object_p`, and `PARSE_INTEGER`.
- Object/archive readers: `read_xcoff_object`, `read_archive_member`, `read_big_archive`, and `open_file`.
- Resource management helpers: `free_object` and `free_ldfile`.
- Public API implementation: `ldopen`, `ldtbread`, `ldgetname`, and `ldclose`.
- Core data structures come from `collect2-aix.h`: `LDFILE` (`internal_ldfile`), `SYMENT` (`internal_syment`), the parsed `internal_filehdr`, and the on-disk `external_*` archive/XCOFF layouts.

## Control flow
- `ldopen` is the main entry point. It allocates an `LDFILE` when needed, opens the named file, and first tries `read_big_archive`; if that fails, it falls back to treating the file as a plain XCOFF object via `read_xcoff_object`.
- `read_xcoff_object` mmaps the object region, validates that the header is within bounds, determines 32-bit vs 64-bit XCOFF from `f_magic`, and copies the external header fields into the internal representation.
- For archives, `read_big_archive` parses the archive header, discovers the first member offset, and delegates to `read_archive_member`, which parses member metadata and then maps the embedded object payload.
- `ldtbread` reads one symbol-table entry by index, converting the external 32-bit or 64-bit XCOFF symbol representation into the unified internal `SYMENT`.
- `ldgetname` resolves either an inline short symbol name or a string-table-backed long name after the symbol table.
- `ldclose` unmaps the current object; if the file is an archive with another member, it advances to that next member and returns `FAILURE` to let callers continue scanning, otherwise it frees the file structure and returns `SUCCESS`.

## Dependencies
- Enabled only under `CROSS_AIX_SUPPORT`, which requires `CROSS_DIRECTORY_STRUCTURE`, `TARGET_AIX_VERSION`, and `HAVE_MMAP`.
- Uses POSIX file and memory-mapping APIs: `open`, `close`, `read`, `lseek`, `fstat`, `mmap`, `munmap`, and `getpagesize`.
- Relies on macros/types defined in `collect2-aix.h`, plus GCC allocation helpers like `XCNEW` and `XDELETE`.

## Integration points
- `collect2.cc`'s COFF/XCOFF scanning path consumes this compatibility API via `ldopen`, `ldtbread`, `ldgetname`, and `ldclose`.
- The file lets generic `collect2` COFF logic work in cross-AIX configurations without depending on host system link-editor libraries.
- Archive iteration semantics in `ldclose` are designed specifically to match the way `collect2.cc` loops through AIX archive members.

## Risks
- The parser is intentionally narrow: it recognizes only specific AIX big-archive and XCOFF variants used by `collect2`. Unsupported or malformed files simply fail parsing.
- Correctness depends on careful bounds checks around mmapped data. A missed check would turn malformed object files into memory-safety issues.
- `ldclose`'s archive-iteration contract is unusual: returning `FAILURE` can mean "advanced to next member" rather than fatal failure. Callers must understand that convention.
- The code assumes big-endian on-disk encodings and exact external struct layouts; maintenance mistakes here would silently corrupt symbol parsing.

## Test/build signals
- Build activation itself is conditional; successful compilation indicates the target configuration exposes mmap-based cross-AIX support.
- Integration testing should cover plain XCOFF objects, big archives with multiple members, 32-bit and 64-bit symbol tables, and long-name string-table resolution.
- `collect2` symbol-scanning behavior on AIX is the main downstream signal that this compatibility layer is parsing headers and symbols correctly.
