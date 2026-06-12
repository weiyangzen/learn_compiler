# Research: sources/ccache/unittest/test_util_path.cpp

## Purpose
This file tests path-manipulation helpers for suffixing, normalization, classification, relative-path generation, prefix checks, and extension replacement.

## Important APIs/data structures
- `util::add_exe_suffix`, `add_extension`, `with_extension`.
- `util::is_full_path`, `is_dev_null_path`, `lexically_normal`.
- `util::make_relative_path` and `path_starts_with`.
- Filesystem helpers and `PWD` environment manipulation.

## Control flow
The suite first checks simple string/path helpers, then builds a real current-working-directory vs apparent-working-directory scenario using a symlink and `PWD`. `make_relative_path` is exercised against matching and non-matching roots, trailing separators, Windows backslashes, and case-insensitive drive-letter matching on Windows. `path_starts_with` is then validated against positive and negative cases across slash styles and case normalization.

## Dependencies
It depends on `ccache/util/path.hpp`, environment/filesystem/format/string helpers, doctest, and `testutil.hpp`.

## Integration points
These helpers influence diagnostic rewriting, config path handling, cache path relativization, and compiler path normalization. The apparent-vs-actual CWD logic matters when users build through symlinked directories.

## Risks
The tests encode several portability assumptions, especially around Windows case insensitivity and symlink behavior on POSIX. Changes in normalization policy can have broad downstream effects.

## Test/build signals
The path suite is a solid regression signal that ccache’s path normalization and relative-path logic remain stable across platform conventions.
