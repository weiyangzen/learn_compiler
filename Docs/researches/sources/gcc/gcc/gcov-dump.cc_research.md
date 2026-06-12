# Research: sources/gcc/gcc/gcov-dump.cc

## Purpose
`gcov-dump.cc` implements the `gcov-dump` utility, a debugging-oriented reader for `.gcno` and `.gcda` files. It prints file headers, record tags, and optionally raw record contents in a stable text form suitable for inspection and comparison.

## Important APIs/Data Structures
- Global flags control output shape:
  `flag_dump_contents`, `flag_dump_positions`, `flag_dump_raw`, and `flag_dump_stable`.
- `tag_format_t` maps a gcov tag to its printable name and record-specific printer.
- `tag_table` dispatches known tags such as `FUNCTION`, `BLOCKS`, `ARCS`, `CONDITIONS`, `PATHS`, `LINES`, and `OBJECT_SUMMARY`.
- Record printers include `tag_function`, `tag_blocks`, `tag_arcs`, `tag_conditions`, `tag_paths`, `tag_lines`, `tag_counters`, and `tag_summary`.
- The file directly includes `gcov-io.cc`, so it embeds the shared gcov binary I/O implementation rather than linking against a separate object.

## Control Flow
`main` initializes GCC runtime support, parses long options, and calls `dump_gcov_file` for each path argument. `dump_gcov_file` opens the file, validates magic/version, prints the fixed header fields, and then iterates record-by-record until it sees tag `0`. For each record it:
1. reads the tag and encoded length
2. computes nesting depth from `GCOV_TAG_MASK`
3. selects a handler from `tag_table` or falls back to a generic counter/unknown entry
4. prints the prefix and high-level record description
5. optionally lets the tag-specific printer decode record contents
6. verifies consumed length against declared length
7. seeks to the next record via `gcov_sync`
8. stops on read/counter-overflow errors

The specialized printers mostly decode record-local payloads. `tag_counters` also normalizes TOP-N counter ordering when `--stable` is enabled so textual diffs are deterministic.

## Dependencies
- GCC host initialization and diagnostics: `system.h`, `intl.h`, `diagnostic.h`, `version.h`
- command-line parsing via `<getopt.h>`
- gcov format definitions and I/O from `gcov-io.h` and `gcov-io.cc`
- counter-name generation from `gcov-counter.def`

## Integration Points
- Consumes the gcov binary format defined in `gcov-io.h`.
- Reuses the exact shared I/O implementation used by other gcov tools.
- Depends on `gcov-counter.def` to keep textual counter names aligned with the format enum values.

## Risks
- The tool trusts tag-specific length formulas and shared format constants; if those drift from producer behavior the dump can become misleading.
- Stable sorting only rewrites the in-memory presentation for TOP-N style counters; it is a comparison aid, not a validation mechanism.
- Nesting checks and size checks detect malformed files, but partial decoding still depends on the file not being adversarially structured.

## Test/Build Signals
- `--help` and `--version` are built-in smoke-test paths.
- `--positions`, `--long`, `--raw`, and `--stable` expose distinct output modes that are natural golden-file test targets.
- The utility emits explicit messages for bad magic, version mismatch, nesting errors, size mismatches, and counter overflow, providing clear negative-path signals.
