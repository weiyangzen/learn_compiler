# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_read_set_options.c

## Purpose
This file provides the option-routing layer for archive readers. It exposes public setters for format-specific, filter-specific, or generic reader options and dispatches them into registered format handlers using common option-parsing helpers from `archive_options_private.h`.

## Important APIs/data structures
- Public entry points: `archive_read_set_format_option()`, `archive_read_set_filter_option()`, `archive_read_set_option()`, and `archive_read_set_options()`.
- `_archive_set_option()` and `_archive_set_options()` are external helpers that validate archive magic/state and parse option strings.
- `archive_set_format_option()` iterates `struct archive_read.formats[]`, temporarily assigns `a->format`, and calls each descriptor's `options` callback.
- `archive_set_filter_option()` is effectively a stub in this file; it only returns a special warning code when a named filter module does not match.
- `archive_set_option()` composes the format and filter routes through `_archive_set_either_option()`.

## Control flow
1. Public APIs hand off to shared option helpers with `ARCHIVE_READ_MAGIC` and a function-name string for diagnostics.
2. Parsed option tuples eventually reach `archive_set_format_option()` or `archive_set_filter_option()`.
3. Format option routing scans all registered formats, optionally filters by module name, and records `ARCHIVE_OK` if any format accepts the option.
4. A named-but-unmatched module returns `ARCHIVE_WARN - 1`, which upstream parsers treat specially to distinguish "unknown module" from "known module rejected option".
5. Generic option setting delegates to `_archive_set_either_option()` so one option string can target either side.

## Dependencies
- Internal declarations from `archive_read_private.h`.
- Generic option-parsing utilities from `archive_options_private.h`.
- Registered format descriptors must populate the `options` callback to participate.

## Integration points
- This file is the read-side counterpart to libarchive's broader options infrastructure; it does not parse strings itself but supplies read-specific dispatch callbacks.
- It directly mutates `a->format` during option delivery so format modules can inspect the active descriptor context while processing options.

## Risks
- Filter options are not really implemented here, so reader filters cannot consume named options through a parallel mechanism yet.
- Temporarily setting `a->format` to each candidate descriptor can be surprising if a format option callback assumes persistent active-format state.
- The special `ARCHIVE_WARN - 1` contract is non-obvious and tightly coupled to helper behavior outside this file.

## Test/build signals
- Strong validation signals are named-module success, named-module miss, fatal option callbacks, and mixed option strings routed through `archive_read_set_options()`.
- Because filter routing is stubbed, regression tests should confirm that unsupported filter options degrade predictably rather than silently succeeding.
- Build variation is low; behavior depends more on which format modules register `options` callbacks than on preprocessor flags in this file.
