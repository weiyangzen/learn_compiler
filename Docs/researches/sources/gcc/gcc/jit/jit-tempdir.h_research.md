# Research: sources/gcc/gcc/jit/jit-tempdir.h

## Purpose
This header declares `gcc::jit::tempdir`, the object responsible for tracking the temporary filesystem workspace used during JIT compilation and optional artifact preservation.

## Important APIs/data structures
- `class tempdir : public log_user`.
- Lifecycle:
  - constructor `tempdir(logger *, int keep_intermediates)`
  - destructor `~tempdir()`
  - `bool create()`
- Path accessors: `get_path`, `get_path_c_file`, `get_path_s_file`, `get_path_so_file`.
- `add_temp_file(char *path)`: registers extra owned temp files for unlinking and freeing.
- State:
  - `m_keep_intermediates`
  - path buffers `m_path_template`, `m_path_tempdir`, `m_path_c_file`, `m_path_s_file`, `m_path_so_file`
  - `auto_vec<char *> m_tempfiles`

## Control flow
The header documents the expected tempdir layout and ownership model, but leaves creation/destruction logic to `jit-tempdir.cc`. The high-level contract is that callers create the directory, use the canonical filenames, optionally register more files, and rely on the destructor for cleanup or preservation.

## Dependencies
- `jit-logging.h` for `log_user`.
- GCC `auto_vec` support supplied transitively by the GCC environment.

## Integration points
- Used by playback compilation, dumpfile handling, ahead-of-time output generation, and final result cleanup.
- The documented file layout (`fake.c`, `fake.s`, `fake.so`) encodes assumptions shared with other JIT modules.

## Risks
- The API exposes raw `char *` ownership via `add_temp_file`, so callers must transfer heap-allocated buffers correctly.
- The header depends on GCC container types and transitive includes rather than being fully standalone.
- File layout assumptions are embedded in comments and accessors, which can drift if other modules start generating new canonical artifact names.

## Test/build signals
- The detailed directory-layout comment is effectively part of the contract and is likely mirrored in integration expectations.
- No standalone test hooks are present; validation comes from end-to-end compile/cleanup behavior and the keep-intermediates option.
