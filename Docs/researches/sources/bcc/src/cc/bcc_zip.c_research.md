# Research: sources/bcc/src/cc/bcc_zip.c

Source group: `group-000072-200bd83a6944`
Grouped report: `Docs/researches/groups/group-000072-200bd83a6944_research.md`

## `sources/bcc/src/cc/bcc_zip.c`
- Purpose: minimal ZIP reader for locating entries inside APK/JAR-style archives without full decompression support.
- Important symbols/configuration: internal structs mirror ZIP EOCD, central-directory, and local-file headers using `unaligned_uint16_t` / `unaligned_uint32_t`; only single-file, non-ZIP64, non-encrypted, non-streaming archives are accepted.
- Dependencies/integration: uses `open`, `lseek`, `mmap`, `munmap`; `bcc_zip_archive_open_and_find()` supports Android-style `"archive.zip!/entry"` paths.
- Risks: returns raw compressed entry bytes plus `compression` method, so callers must decompress themselves; unsupported features are rejected; arithmetic on `void *` (`archive->data + offset`) depends on GNU C extensions; close helpers assume non-null archive.
- Study notes: the parser searches backward for EOCD because of the variable-length comment; `find_entry_at_offset()` maps an arbitrary archive offset back to its containing entry, which is useful for embedded binary/source lookups.
