# Research: sources/gcc/contrib/unicode/gen_wcwidth.py

## Purpose
This script generates the compact width tables used by GCC's `cpp_wcwidth` implementation, reusing glibc's `utf8_gen.py` instead of re-implementing width derivation logic locally.

## Important APIs/data structures
Its main helpers are `parse_ucn(s)` for `<UXXXX>` parsing and `process_width(line)` for decoding `WIDTH` section records. The main in-memory structure is the dense `widths` array spanning the full Unicode range, later condensed into `wcwidth_range_ends[]` and `wcwidth_widths[]`.

## Control flow
The script requires one CLI argument, the Unicode version string. It shells out to `from_glibc/utf8_gen.py --unicode_version ...`, opens the generated `UTF-8` file, toggles a `processing` flag on `WIDTH`/`END WIDTH` sentinels, parses each width line into the dense array, forces byte-sized code points to width 1, coalesces contiguous equal-width runs, and prints a C include fragment to stdout.

## Dependencies
It depends on `sys`, `os`, the sibling `from_glibc/utf8_gen.py` script, and the Unicode input files expected by that script in the current working directory. The coupling is intentionally loose: the handoff contract is just the textual `UTF-8` file format.

## Integration points
The generated output feeds GCC's `generated_cpp_wcwidth.h` tables. This file is effectively an adapter between glibc's charmap width generation and GCC's range-table format.

## Risks
The script uses `os.system` and a hard-coded output filename, so parallel runs can clobber each other and failures from the subprocess are not robustly surfaced. The exception handler in the width parser references `e` without binding it, which means an unexpected width line will raise a secondary `NameError` instead of a warning. The post-processing comment says "All bytes < 256" but the slice `widths[0:255]` only resets `0..254`, leaving `U+00FF` untreated by that override.

## Test/build signals
A good run produces two C arrays and a banner naming the Unicode version used. The dependency on `utf8_gen.py` means that the presence of a valid `UTF-8` file with a parsable `WIDTH` section is the main intermediate build signal.
