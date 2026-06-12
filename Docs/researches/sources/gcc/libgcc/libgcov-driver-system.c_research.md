# Research: sources/gcc/libgcc/libgcov-driver-system.c

## Purpose
Provides the OS-facing support routines used by the gcov runtime driver: error-file routing, directory creation, filename variable expansion, and `GCOV_PREFIX` / `GCOV_PREFIX_STRIP` relocation logic before `.gcda` files are opened.

## Important APIs/data structures
- Error helpers: `get_gcov_error_file`, `gcov_error`, `gcov_error_exit`.
- Filesystem helpers: `create_file_directory`, `replace_filename_variables`.
- Filename state initializer: `allocate_filename_struct`.
- Open helper: `gcov_exit_open_gcda_file(struct gcov_info *, struct gcov_filename *, int mode)`.
- Uses `struct gcov_filename` from `libgcov-driver.c`.

## Control flow
The file lazily resolves the error stream, optionally honoring `GCOV_ERROR_FILE` and `GCOV_EXIT_AT_ERROR`. Filename preparation first records relocation settings, then `gcov_exit_open_gcda_file` strips leading source path components, prepends `GCOV_PREFIX`, expands `%p` and `%q{ENV}` placeholders, tries to open the target file, creates missing directories on failure, and retries.

## Dependencies
- Standard libc/file APIs such as `getenv`, `fopen`, `fprintf`, `mkdir`, `access`, `strcat`, `memcpy`.
- Target path macros like `HAS_DRIVE_SPEC` and `IS_DIR_SEPARATOR`.
- Allocator aliases from `libgcov.h` (`xmalloc`).

## Integration points
- Included directly into `libgcov-driver.c`.
- Called during `__gcov_exit`-triggered dumping and any other gcda write path.
- Environment variables let users relocate profile outputs without recompiling.

## Risks
- Path rewriting mixes platform-specific path handling, drive-letter logic, and in-place buffer edits.
- Errors are intentionally soft in many cases: gcov may skip a file and continue.
- Environment-driven expansion can produce surprising output locations if values are malformed.

## Test/build signals
- Build signal is portability across POSIX and Windows-like path models.
- Runtime signals include correct honoring of `GCOV_PREFIX`, `GCOV_PREFIX_STRIP`, `GCOV_ERROR_FILE`, and successful creation of missing output directories.
