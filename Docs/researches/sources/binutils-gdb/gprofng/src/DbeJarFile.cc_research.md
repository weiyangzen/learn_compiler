# Research: sources/binutils-gdb/gprofng/src/DbeJarFile.cc

Source group: `group-000465-6a3aeb6ff32d`
Grouped report: `Docs/researches/groups/group-000465-6a3aeb6ff32d_research.md`

## `sources/binutils-gdb/gprofng/src/DbeJarFile.cc`
Purpose: in-process ZIP/JAR reader used to locate and extract archived Java classes or sources.

Important symbols/configuration: parses end-of-central-directory, supports Zip64 locator/record, stores `ZipEntry` metadata in a sorted `Vector<ZipEntry*>`, and exposes lookup by entry name plus extraction via `copy()`. Compression handling uses zlib `inflateInit2(..., -MAX_WBITS)` for raw deflate streams.

Dependencies: `zlib`, `Data_window` for mapped/random file access, `vec.h` vector helpers, Unix file APIs (`open`, `write`, `unlink`, `close`), project error reporting via `DbeMessages`.

Integration role: backing store for `DbeFile::find_in_jar_file` and Java/classpath archive resolution.

Risks: decompression allocates `xmalloc(ze->size)` in one shot, so malicious or huge archives can cause large memory use. The inflate loop is simplistic and assumes one output buffer sized to final uncompressed size. Only entry-name sorting/search is visible; no path sanitization is needed here because extraction writes to a session-generated temp path, but archive trust still matters.

Study notes: follow three stages: central directory scan (`get_entries`), binary search (`get_entry`), then extraction (`copy`).
