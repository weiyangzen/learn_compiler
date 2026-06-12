# Research: sources/gcc/gcc/algol68/a68-imports.cc

## Purpose
This file resolves Algol 68 module imports, finds encoded export payloads in files/objects/archives, decodes them into frontend `MOIF_T` structures, and installs them into the current compilation job.

## Important APIs/data structures
- Resolution/front-door APIs: `a68_process_module_map` and `a68_open_packet`.
- File readers: `a68_read_export_data`, `a68_find_object_export_data`, `a68_find_export_data`, `a68_try_suffixes`, `a68_try_packet_in_directory`, `a68_get_packet_exports`.
- Decoding machinery: `encoded_mode`, `encoded_modes_map_t`, `complete_encoded_mode`, `a68_decode_modes`, `a68_decode_extracts`, and `a68_decode_moifs`.
- Uses module-file map `A68_MODULE_FILES`, import paths `A68_IMPORT_PATHS`, and job-global MOIF list `TOP_MOIF(&A68_JOB)`.

## Control flow
- Module-map parsing reads `filename=MODULE1,MODULE2:...` specifications, canonicalizes module indicants to uppercase, and stores filename overrides.
- Import resolution first checks already-decoded MOIFs, then resolves a filename from `basename`, module-map entries, or lowercase module naming heuristics.
- File discovery tries `.m68`, `lib<name>.so`, `lib<name>.a`, and `.o`, searching import paths unless the import is explicitly local/absolute.
- Export reading first looks for a named object section, then for a standalone raw export blob, then for archives via `a68_find_archive_export_data`.
- Decoding reads magic/version headers, reconstructs encoded modes transitively, decodes extract entries, and appends finished MOIFs to the job-global list.

## Dependencies
- Uses GCC simple-object readers, target byte-order/pointer-size macros, string/path helpers, and Algol68 frontend constructors such as `a68_create_mode` and `a68_add_mode_to_pack`.
- Depends on the binary format written by `a68-exports.cc`.
- Integrates with `a68-imports-archive.cc` for archive traversal.

## Integration points
- This is the consumer side of Algol68 module export/import.
- Imported MOIFs become available to semantic/frontend phases through `TOP_MOIF(&A68_JOB)`.
- Module maps and import paths let build systems control lookup without modifying source imports.

## Risks
- Export format compatibility is strict; any mismatch in mode or extract encoding causes decode failure.
- The decoder uses unchecked offsets into the encoded mode map after parsing, so malformed but partially plausible payloads could hit assertions or internal errors.
- Duplicate modules are only weakly handled; the code appends decoded MOIFs and leaves a `XXX` comment about duplicate detection.
- Search heuristics stop when a candidate file exists but lacks export data, which can mask later valid candidates on the path.

## Test/build signals
- No local tests are present; realistic validation requires end-to-end compile/import cases for raw `.m68` files, objects, shared libraries, and archives.
- The many defensive decode-size checks and explicit error strings are a good signal that malformed data paths were considered during implementation.
