# Research: sources/binutils-gdb/bfd/config.in

Source group: `group-000093-9c67c965658b`
Grouped report: `Docs/researches/groups/group-000093-9c67c965658b_research.md`

## `sources/binutils-gdb/bfd/config.in`
Purpose: autoheader-generated template for `config.h` in BFD. It defines feature-test macros and build-time capability toggles, but contains no executable logic.

Important configuration:
- Host/library capabilities: many `HAVE_*` and `HAVE_DECL_*` probes for libc/system calls, headers, `/proc` structures, `mmap`, visibility, `iconv`, `zstd`, Windows headers, large-file support.
- Package/build toggles: `ENABLE_NLS`, `ENABLE_CHECKING`, `DEFAULT_LD_Z_SEPARATE_CODE`, `USE_MMAP`, `USE_BINARY_FOPEN`, `USE_64_BIT_ARCHIVE`, `USE_SECUREPLT`, `USE_MINGW64_LEADING_UNDERSCORES`.
- Type/ABI sizing: `SIZEOF_INT`, `SIZEOF_LONG`, `SIZEOF_LONG_LONG`, `SIZEOF_OFF_T`, `SIZEOF_VOID_P`, `WORDS_BIGENDIAN`.
- Feature-test namespace macros: `_GNU_SOURCE`, `_ALL_SOURCE`, `_POSIX_PTHREAD_SEMANTICS`, `__EXTENSIONS__`, `_DARWIN_USE_64_BIT_INODE`, `_FILE_OFFSET_BITS`, `_LARGE_FILES`.

Dependencies and integration:
- Included before system headers; it explicitly errors on glibc if `config.h` inclusion order is wrong.
- Downstream files like `compress.c` rely on toggles such as `HAVE_ZSTD`; platform-specific BFD code will depend on many other probes.

Risks:
- Since this is a template, actual behavior depends entirely on generated `config.h`; reading this file alone does not reveal enabled features.
- Incorrect configure results can materially change ABI assumptions, compression support, and file-offset handling across BFD.

Study notes:
- This file is useful as a map of portability axes, not as a source of runtime behavior.
- For this work item, the most relevant visible coupling is `HAVE_ZSTD` for `compress.c` and the early-include contract for all C sources.
