# Research: sources/distcc/src/fix_debug_info.c

## Purpose
- Rewrites ELF debug sections so paths embedded by remote compilation are adjusted back to client-visible paths.

## Important APIs/Data Structures
- Main public entry point is `dcc_fix_debug_info(const char *path, const char *client_path, const char *server_path)`.
- Internal helpers include `FindElfSection`, `replace_string`, `update_section`, `update_debug_info`, `mmap_file`, and `munmap_file`.
- Operates directly on ELF headers/sections and memory-mapped file contents.

## Control Flow
- `dcc_fix_debug_info` validates the path-replacement length constraint, logs intent, and delegates to `update_debug_info`.
- `update_debug_info` mmaps the target file, updates `.debug_info` and `.debug_str` sections if present, then flushes/unmaps.
- `update_section` locates a named ELF section, scans for the old string, and replaces it in place.
- The standalone `main` function turns the file into a dedicated command-line repair utility.

## Dependencies
- Depends on `fix_debug_info.h` plus tracing/logging.
- Uses `mmap` when available, with a non-mmap fallback path.
- Requires `<elf.h>` support to do real work.

## Integration Points
- Fits after remote compilation when object files contain server-side source prefixes.
- Can be invoked as a library helper or as a standalone binary.

## Risks
- In-place replacement is only safe when client and server strings are exactly the same length.
- ELF parsing is architecture-sensitive and easy to break on malformed or unsupported binaries.
- Partial writes or mapping failures can leave repair incomplete.

## Test/Build Signals
- Contains its own `main`, which is a strong signal of standalone testability.
- Compile-time feature guards around ELF and mmap support imply platform-dependent behavior that should be covered explicitly.
