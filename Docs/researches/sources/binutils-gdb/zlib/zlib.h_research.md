# Research: sources/binutils-gdb/zlib/zlib.h

Source group: `group-000674-84d5309eada2`
Grouped report: `Docs/researches/groups/group-000674-84d5309eada2_research.md`

## `sources/binutils-gdb/zlib/zlib.h`
Purpose: public API and ABI contract for zlib 1.3.1. It defines the stream model, gzip file interface, checksums, feature macros, version checks, and compatibility macros used by all callers.

- Important symbols:
  `ZLIB_VERSION`/`ZLIB_VERNUM`; `z_stream` and `gz_header`; status/flush/strategy constants such as `Z_OK`, `Z_STREAM_END`, `Z_FINISH`, `Z_DEFAULT_COMPRESSION`; allocator hooks `alloc_func`/`free_func`; opaque gzip handle `gzFile`.
- Dependencies:
  Includes `zconf.h` for platform types/macros like `Bytef`, `uLong`, `ZEXTERN`, `ZEXPORT`, `z_off_t`, `z_size_t`, `FAR`, and large-file controls.
- Integration role:
  This is the sole intended application-facing header. Internal code must match its struct layout, version macros, and exported function signatures. The `deflateInit*`/`inflateInit*` macros route through underscored entry points with version and `sizeof(z_stream)` checks, making header/library mismatch detection part of the ABI.
- ABI/binary-tooling relevance:
  Exported names, calling conventions, struct field order, and macro-based symbol renaming (`Z_PREFIX_SET`, `Z_WANT64`, `Z_LARGE64`) are ABI-sensitive. `struct gzFile_s` is partially exposed only to support the `gzgetc` macro, so even “semi-opaque” layout details matter for binary compatibility.
- Risks:
  Heavy macro indirection can change bound symbols at compile time; misuse of `z_stream` fields or custom allocators can corrupt state; large-file aliasing can silently redirect `gzopen`/`gzseek`/`gztell`; some APIs are explicitly undocumented or compatibility-only.
- Study notes:
  Read this header as the zlib capability map: streaming deflate/inflate, dictionary support, gzip stdio-like wrappers, checksum utilities, and symbol/version compatibility shims.
