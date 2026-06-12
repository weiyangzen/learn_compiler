# Research: sources/coccinelle/extra/kbuild.ml

## Purpose
This module manages metadata describing groups of related C files, typically derived from Linux kernel kbuild structure. It supports parsing, writing, naive generation, consistency checks, and directory-to-group lookup.

## Important APIs/Data Structures
- `kbuild_info = directory list`, with `Directory of string * group list` and `Group of filename list`.
- Conversion helpers: `directories_to_assoc`, `directories_to_hash`, `files_of_groups`.
- Serialization helpers: `unparse_kbuild_info`, `parse_kbuild_info`.
- Generation helpers: `generate_naive_kbuild_info`, `generate_less_naive_kbuild_info`, `generate_kbuild_info_from_depcocci`.
- Validation and lookup: `check_up_to_date`, `files_in_dirs`, `adjust_dirs`.

## Control Flow
The parser reads a simple sectioned text format where non-indented lines name directories and indented lines name file groups. The naive generators scan directories for `.c` files, skipping `.mod.c` outputs. `generate_less_naive_kbuild_info` optionally consults directory `Makefile`s but currently only parses and prints findings rather than deriving richer grouping. `files_in_dirs` maps a list of directories to matching group entries, allowing prefix recovery when working under nested paths.

## Dependencies
It depends on `Common` for filesystem utilities, regex helpers, command execution, and file I/O. `parse_makefile` also relies on ad hoc regular-expression recognition of kbuild patterns.

## Integration Points
`enter.ml` uses `parse_kbuild_info` and `files_in_dirs` when `--kbuild-info` is supplied for directory-mode processing. The `.mli` notes that the module is used by `tools/meta_files`.

## Risks
`empty_makefile` is unimplemented and `parse_makefile` is mostly diagnostic, so the “less naive” path is incomplete. The text formats and Makefile parsing are heuristic and likely Linux-kernel-specific. Missing or ambiguous directory mappings are only reported with warnings and drop groups silently.

## Test/Build Signals
The main runtime signal is successful directory grouping through `--kbuild-info` in `enter.ml`. Build-wise, this module compiles as part of the `extra` library and is not obviously unit-tested in this subset.
