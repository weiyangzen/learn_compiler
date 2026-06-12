# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_write_set_options.c

## Purpose
This file is the archive-write side of libarchive's generic option-dispatch layer. It exposes public APIs for setting one option or a parsed option string, then routes each option to either the active format writer or the configured output filters.

## Important APIs/Data Structures
- `archive_write_set_format_option`, `archive_write_set_filter_option`, `archive_write_set_option`, `archive_write_set_options`: public entry points.
- `_archive_set_option`, `_archive_set_options`, `_archive_set_either_option`: shared helpers declared in `archive_options_private.h` and invoked from this file.
- `archive_set_format_option`: private adapter that calls `a->format_options`.
- `archive_set_filter_option`: private adapter that iterates `struct archive_write_filter` nodes and calls `filter->options`.
- `struct archive_write`: expected to contain `format_name`, `format_options`, and the linked filter chain rooted at `filter_first`.

## Control Flow
1. Public setters validate magic/state indirectly by calling `_archive_set_option` or `_archive_set_options` with `ARCHIVE_WRITE_MAGIC` and a human-readable API name.
2. `archive_set_format_option` checks whether a format is registered, optionally matches the module name `m` against `a->format_name`, and then invokes `a->format_options` if available.
3. `archive_set_filter_option` walks the filter chain, skips filters without option callbacks, optionally matches `m` against `filter->name`, and applies the option to each matching filter.
4. `archive_set_option` delegates to `_archive_set_either_option`, which tries format and filter handlers according to shared option-dispatch semantics.
5. Both private handlers use `ARCHIVE_WARN - 1` as a sentinel for "module name did not match", allowing the shared option parser to distinguish "unknown module" from "known module rejected option".

## Dependencies
- `archive_write_private.h` for `struct archive_write` and filter structures.
- `archive_options_private.h` for shared option-parsing helpers and dispatch semantics.
- The active format and filters must supply function pointers with the expected signatures.

## Integration Points
- Every archive-write format module that exposes options through `a->format_options` relies on this dispatcher.
- Filter implementations participate by populating `filter->options` and `filter->name`.
- Callers can use a single generic API even when they do not know whether an option belongs to the format or a filter.

## Risks
- The sentinel return code `ARCHIVE_WARN - 1` is subtle; incorrect handling in shared helpers would blur "module mismatch" and "option unsupported".
- Format options are rejected when `a->format_name` is `NULL`, so callers that set options before choosing a format can see failures or warnings depending on the dispatch path.
- Filter dispatch short-circuits immediately when a named module is specified, but aggregates unnamed filter calls only loosely through `rv`, so mixed-success semantics depend on upstream helpers interpreting return values correctly.

## Test/Build Signals
- This file has minimal compile-time variability; the main test signal is behavioral.
- Good tests should cover named format matches, named filter matches, unnamed dispatch to both sides, missing format handlers, and `ARCHIVE_FATAL` propagation from a filter option callback.
- The existence of `archive_write_set_options` indicates that comma-separated option parsing is handled elsewhere, so integration tests here should confirm correct routing rather than parsing details.
