# Research: sources/ccache/src/ccache/hashutil.cpp
## Purpose
Provides higher-level hashing utilities: source-file hashing with temporal-macro detection, binary-file hashing with inode-cache acceleration, and command-output hashing for compiler checks.

## Important APIs/Data Structures
- `check_for_temporal_macros`, `hash_source_code_file`, `hash_binary_file` overloads, `hash_command_output`, and `hash_multicommand_output`.
- Internal helpers include `check_for_temporal_macros_helper`, Boyer-Moore-Horspool and optional AVX2 scanners, and `do_hash_file`.
- Returns `HashSourceCodeResult`, a bitset of `HashSourceCode` flags such as `found_date`, `found_time`, `found_timestamp`, and `error`.

## Control Flow
- `do_hash_file` first consults `InodeCache` when enabled, otherwise reads the file, optionally scans for temporal macros, hashes the bytes, and stores the result back in the inode cache.
- `hash_source_code_file` treats `__TIME__` as a direct-mode blocker and folds current date or source-file timestamp data into the digest when `__DATE__` or `__TIMESTAMP__` may affect compiler output.
- Command-output hashing tokenizes command strings, substitutes `%compiler%`, executes commands without a shell, and hashes stdout.

## Dependencies
- Depends on `Config`, `Context`, `Hash`, `execute.hpp`, `macroskip.hpp`, path/file/environment/time helpers, optional AVX2 intrinsics, and `InodeCache` when supported.

## Integration Points
- Manifest matching and source-key generation both rely on source hashing here.
- Compiler-check configuration can point at shell-like command strings, which this file executes and folds into cache keys.
- Sloppiness settings from config directly change whether time macros are scanned.

## Risks
- Temporal-macro handling deliberately trades precision for safety: detection is lexical and assumes the macro may affect output even if the program path never expands it.
- Source hashing depends on current local time and optionally `SOURCE_DATE_EPOCH`; cache hits can therefore vary with environment and clock.
- The AVX2 fast path must remain semantically identical to the scalar search to avoid architecture-dependent cache keys.

## Test/Build Signals
- The presence of both BMH and AVX2 scanners and a testing-only inode-cache age override indicates dedicated correctness tests around macro detection and cache reuse.
- Command hashing relies on `util::Args::from_string`, so quoting and argument-splitting behavior are important compatibility surfaces.
