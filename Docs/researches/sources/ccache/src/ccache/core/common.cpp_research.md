# Research: sources/ccache/src/ccache/core/common.cpp

## Purpose
`common.cpp` implements shared core helpers for directory creation, base-dir-relative path rewriting, diagnostic path normalization, ANSI CSI stripping, and safe console output. These utilities support user-visible output cleanup and path canonicalization across compiler families.

## Important APIs/data structures
- `ensure_dir_exists`
- `make_relative_path` overloads
- `rewrite_stderr_to_absolute_paths`
- `send_to_console`
- `strip_ansi_csi_seqs`
- `get_diagnostics_path_length`
- Internal helpers:
  - `find_first_ansi_csi_seq`
  - `parse_inlined_from_msg`
  - `parse_in_file_included_from_msg`

## Control flow
- `ensure_dir_exists` wraps `fs::create_directories` and throws `core::Fatal` on failure.
- `make_relative_path` rewrites an absolute path relative to configured base dirs and either explicit dirs or actual/apparent CWD.
- `rewrite_stderr_to_absolute_paths` tokenizes stderr by line, preserves recognized “inlined from” and “included from” prefixes, strips leading ANSI CSI sequences temporarily, locates path prefixes in diagnostic forms, canonicalizes them if possible, and rebuilds the text.
- `send_to_console` optionally:
  - switches Windows fds to binary mode;
  - strips ANSI CSI sequences if `ctx.args_info.strip_diagnostics_colors` is set;
  - rewrites relative diagnostic paths to absolute if configured;
  - writes the final bytes via `util::write_fd`, throwing `core::Error` on failure.
- `strip_ansi_csi_seqs` repeatedly finds and removes CSI sequences from a string.
- `get_diagnostics_path_length` recognizes Unix and MSVC path forms such as `path:`, `path(line,col):`, and `path(line,col) :`.

## Dependencies
- Internal: `context.hpp`, `core/exceptions.hpp`.
- Utilities: defer, expected/error wrappers, file/filesystem/path helpers, tokenizer, and path/string predicates.
- Platform-specific Windows mode switching via `_setmode`/`_O_BINARY`.

## Integration points
- `ccache.cpp` uses `send_to_console` when replaying cached or fresh compiler stdout/stderr.
- Config-driven behavior (`absolute_paths_in_stderr`, stripping colors) is interpreted here, not at higher layers.
- `config.cpp:set_value_in_file` uses `ensure_dir_exists` to create parent directories safely.

## Risks
- Diagnostic parsing is heuristic and format-sensitive. Compiler output changes can cause missed rewrites or accidental rewriting of non-path text.
- The ANSI stripping code intentionally avoids regex dependencies, but its manual parser must track escape-sequence grammar correctly.
- On Windows, incorrect fd mode restoration could affect later output if future changes disrupt the `DEFER` path.

## Test/build signals
- This file is well-suited for pure string-transformation tests covering GCC/Clang/MSVC diagnostics and ANSI-colored output.
- Regression tests should include path forms with spaces, Windows drive letters, and included-from chains.
