# Research: sources/gcc/fixincludes/fixincl.c

## Purpose
`fixincl.c` is the main runtime engine for GCC `fixincludes`. It reads a list of header filenames, loads each candidate header, selects applicable fixes from generated metadata, runs those fixes through process pipelines or replacement output, writes modified headers into the destination tree, and emits quoted-include copy instructions when needed.

## Important APIs/Data Structures
- Global file-processing state:
  `pz_curr_file`
  `pz_curr_data`
  `curr_data_mapped`
  `data_map_fd`
  `data_map_size`
  `process_chain_head`
- Generated integration:
  `#include "fixincl.x"` provides `fixDescList`, `FIX_COUNT`, `REGEX_COUNT`, `apply_fix`, and generated patch metadata.
- Core functions:
  `initialize`
  `run_compiles`
  `load_file`
  `process`
  `fix_applies`
  `start_fixer` or `fix_with_system`
  `test_for_changes`
  `write_replacement`
- Regex state:
  `incl_quote_re` compiled from `incl_quote_pat` to find `#include "..."` forms.

## Control Flow
1. `main` initializes environment/options, reads newline-separated filenames from stdin, normalizes them, and calls `process` per file.
2. `initialize` parses `-v` or an alternate stdin file, loads environment variables, chooses verbosity, normalizes `FIND_BASE`, compiles regexes once, and installs ignored signal handlers.
3. `run_compiles` iterates generated fix descriptors, filters by machine, and precompiles regex tests.
4. `process` checks readability, loads the current file, then scans every generated fix descriptor.
5. `fix_applies` enforces filename filters and all test types:
   shell `test`
   regex match
   negated regex
   checksum
   custom function
6. For replacement fixes, `write_replacement` writes a complete replacement header immediately.
7. For filter-based fixes, `start_fixer`/`fix_with_system` builds a pipeline of child processes or shell commands.
8. `test_for_changes` streams the filtered output, compares it to the original, and only creates a destination file when a byte differs.
9. If the original header contains quoted includes, `extract_quoted_files` emits copy instructions for dependent local headers.

## Dependencies
- Includes `fixlib.h`, `fnmatch.h`, `sys/stat.h`, optional `sys/wait.h`, optional `sys/mman.h`, and `server.h` in the non-separate-process path.
- Depends critically on generated `fixincl.x`.
- Uses helper APIs from `fixlib.c`, `fixopts.c`, `fixtests.c`, `procopen.c`, and `server.c`.

## Integration Points
- Build-time generation from `inclhack.def` and `genfixes` feeds directly into the included `fixincl.x`.
- Launcher scripts provide environment variables such as `INPUT`, `DESTDIR`, `TARGET_MACHINE`, and `FIND_BASE`.
- `tests/base/...` fixtures represent expected output from this engine in test mode.
- Output format is standardized by `z_std_preamble`, so produced headers advertise their origin and fixed status.

## Risks
- This file combines generated metadata, process management, regex testing, mmap/file I/O, and shell execution; regressions can cross subsystem boundaries quickly.
- Replacement fixes bypass the normal byte-comparison pipeline, so descriptor mistakes can overwrite headers more aggressively.
- The quoted-include copier depends on stdout side-channel output and exact shell-driver expectations.
- Platform-specific branches (`SEPARATE_FIX_PROC`, MinGW/DJGPP, mmap availability) materially change execution behavior.

## Test/Build Signals
- `fixincl -v` is a built-in smoke test covering regex compilation, binary startup, and shell execution.
- Verbosity levels expose fix selection and progress diagnostics.
- Regression confidence comes from matching generated headers under `sources/gcc/fixincludes/tests/base/...`.
- Build failure of `fixincl.c` often signals stale or invalid generated `fixincl.x` content.
