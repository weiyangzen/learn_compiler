# Research: sources/distcc/src/filename.c

## Purpose
- Provides filename and extension utilities used to classify source files, derive output names, and decide when compilation must stay local.

## Important APIs/Data Structures
- Key functions: `dcc_find_extension`, `dcc_find_basename`, `dcc_set_file_extension`, `dcc_preproc_exten`, `dcc_is_preprocessed`, `dcc_is_source`, `dcc_is_object`, `dcc_source_needs_local`, and `dcc_output_from_source`.
- The code is string-centric; there are no custom structs.
- `dcc_find_extension_const` wraps the mutable version to preserve const-correct callers.

## Control Flow
- Most helpers are linear scans around `strrchr`, extension comparisons, or string duplication.
- Classification paths first find the suffix, then map it to source/preprocessed/object categories.
- `dcc_source_needs_local` special-cases autoconf-style files and returns a distcc failure code to force local handling.
- `dcc_output_from_source` strips directories and rewrites extensions to `.o`.

## Dependencies
- Uses `exitcode.h` for failure returns and unlisted util helpers such as `str_startswith`.
- Depends on libc string and allocation routines.

## Integration Points
- Supports argument scanning, implicit compiler detection, and remote/local compile decisions.
- The autoconf local-only check is a policy hook with direct scheduling impact.

## Risks
- Extension-based heuristics can miss uncommon languages or toolchain conventions.
- String rewriting relies on caller-managed memory ownership.
- Returning `EXIT_DISTCC_FAILED` for policy cases can blur “unsupported” versus “actual error.”

## Test/Build Signals
- Several small exported helpers make this a good target for lightweight regression tests.
- Existing `h_exten.c` and `h_issource.c` helper programs are build-time signals that these utilities were meant to be probed directly.
