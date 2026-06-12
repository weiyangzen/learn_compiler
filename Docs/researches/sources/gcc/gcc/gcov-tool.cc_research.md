# Research: sources/gcc/gcc/gcov-tool.cc

## Purpose
`gcov-tool.cc` implements `gcov-tool`, an offline profile-processing CLI. It does not decode coverage files itself; instead it orchestrates subcommands that merge, rewrite, stream-merge, dump, and compare gcov profiles via external profile-manipulation routines.

## Important APIs/Data Structures
- External profile operations:
  `gcov_profile_merge`, `gcov_profile_merge_stream`, `gcov_profile_overlap`,
  `gcov_profile_normalize`, `gcov_profile_scale`, `gcov_read_profile_dir`,
  `gcov_do_dump`, `gcov_get_filename`, `gcov_set_verbose`.
- Subcommand drivers:
  `do_merge`, `do_merge_stream`, `do_rewrite`, `do_overlap`.
- Filesystem helpers:
  `unlink_gcda_file`, `unlink_profile_dir`, `gcov_output_files`.
- Global overlap/reporting controls:
  `verbose`, `overlap_func_level`, `overlap_obj_level`, `overlap_hot_only`,
  `overlap_use_fullname`, and `overlap_hot_threshold`.

## Control Flow
`main` initializes GCC support code, expands response files, parses top-level options, and dispatches on a subcommand string.

- `merge` reads two profile directories, merges them with optional integer weights, and writes the merged profile tree to an output directory.
- `merge-stream` merges a streamed profile input (file or stdin) with existing coverage contents and dumps the result.
- `rewrite` reads a profile directory and either normalizes counters to a maximum value or scales them by a float/fraction, then writes a rewritten tree.
- `overlap` reads two profile directories and delegates overlap computation/reporting to external logic.

`gcov_output_files` is the common sink: it creates the output directory if needed, recursively removes existing `.gcda` files there, `chdir`s into the destination, verifies the output filename is absent, and calls `gcov_do_dump`.

## Dependencies
- GCC diagnostics and option processing support
- `gcov-io.h` for shared suffix constants
- POSIX filesystem APIs such as `mkdir`, `access`, `chdir`, `remove`, and optionally `nftw`
- The real profile algorithms live in other modules and are only declared here

## Integration Points
- Acts as the command-line front end for the wider gcov profile library.
- Shares gcov suffix/path conventions with the rest of the coverage stack.
- Uses `expandargv`, so response-file behavior matches other GCC tools.

## Risks
- Output generation is destructive inside the target directory because existing `.gcda` files are recursively removed before writing.
- `gcov_output_files` changes the process working directory, which makes failure paths sensitive to cleanup correctness.
- Weight and scale parsing uses `sscanf`/`atof`, so malformed input can degrade into default-like behavior unless explicitly rejected.
- Almost all substantive profile semantics are delegated externally, so this file is only as safe as the contracts it assumes from those helpers.

## Test/Build Signals
- Built-in usage printers for each subcommand make CLI parsing straightforward to smoke-test.
- Distinct exit paths exist for bad subcommands, invalid argument counts, negative weights, bad scaling, and filesystem failures.
- Good integration tests would cover merge output directory cleanup, stdin-driven `merge-stream`, normalization/scaling exclusivity, and overlap flag propagation.
