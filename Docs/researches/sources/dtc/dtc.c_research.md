# Research: sources/dtc/dtc.c

## Purpose
Implements the `dtc` command-line frontend: parses options, guesses input/output formats, loads a device tree from source/blob/filesystem forms, runs validation and fixups, optionally sorts and annotates, and writes the selected output format.

## Important APIs/Data Structures
- Global command-line state exported through `dtc.h`: `quiet`, `reservenum`, `minsize`, `padsize`, `alignsize`, `phandle_format`, `generate_symbols`, `generate_fixups`, `auto_label_aliases`, and `annotate`.
- Helper functions: `is_power_of_2()`, `fill_fullpaths()`, `guess_type_by_name()`, and `guess_input_format()`.
- CLI metadata arrays define short/long options and help text.
- `main()` orchestrates all format selection, parsing, checking, and output.

## Control Flow
- Parses CLI flags for input/output format, output filename, blob version, padding/alignment, phandle mode, warnings/errors, symbol/fixup generation, sorting, and annotation.
- Opens dependency output when requested and records the output target path.
- Guesses formats from filename suffixes, file type, and DTB magic when not specified explicitly.
- Loads the tree using `dt_from_source()`, `dt_from_fs()`, or `dt_from_blob()`.
- Fills node fullpaths, enables plugin fixups by default for plugin DTS, runs `process_checks()`, generates labels/fixups as requested, sorts if needed, and emits `dts`, `yaml`, `dtb`, `asm`, or `null`.

## Dependencies
- Standard C/POSIX headers plus `srcpos.h`.
- Core dtc APIs from `dtc.h` and all implementation units it declares.
- Optional YAML backend availability is gated by `NO_YAML`.

## Integration Points
- This file is the main consumer of `checks.c`, parser/blob/fs loaders, and output backends.
- The help text documents the warning/error toggles implemented in `checks.c`.
- Dependency-file handling writes escaped paths before parsing input, integrating with build-system dep generation.

## Risks
- Format guessing mixes suffix heuristics with content probing; ambiguous or unreadable files fall back silently.
- The CLI packs many global side effects into file-scope variables, so reentrancy or library-style reuse is not the design target.
- Annotation is restricted to `-I dts -O dts`; callers expecting it elsewhere fail hard.

## Test/Build Signals
- `Makefile.dtc` builds this as part of the main compiler binary.
- CI jobs compile and test dtc through both make and Meson, making this frontend the primary exercised path.
