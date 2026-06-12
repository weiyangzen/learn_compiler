# Research: sources/gcc/contrib/unicode/from_glibc/unicode_utils.py

## Purpose
This module is the shared parser and classification layer for glibc-derived Unicode generation scripts bundled under `contrib/unicode/from_glibc`. It loads upstream Unicode property files into process-global tables and exposes helper predicates used to derive locale and width tables.

## Important APIs/data structures
The main global structures are `UNICODE_ATTRIBUTES`, `DERIVED_CORE_PROPERTIES`, and `EAST_ASIAN_WIDTHS`. Core entry points are `fill_attributes`, `fill_derived_core_properties`, and `fill_east_asian_widths`, which populate those dictionaries from upstream text files. The main query surface is the `to_*` case-mapping helpers, `is_*` classification predicates, `ucs_symbol`, `ucs_symbol_range`, and `verifications`.

## Control flow
Each `fill_*` routine streams an input file, regex- or delimiter-parses records, expands ranges into per-code-point dictionary entries, and exits with an error on malformed critical input. The classification helpers then read from the populated globals with POSIX- and glibc-specific policy adjustments, such as ASCII-only `is_digit` and explicit Turkish casing overrides. `verifications()` performs a consistency sweep across all loaded code points and emits diagnostic violations to stderr rather than throwing exceptions.

## Dependencies
The module depends only on `sys` and `re`, but semantically depends on Unicode file formats matching `UnicodeData.txt`, `DerivedCoreProperties.txt`, and `EastAsianWidth.txt`. It also depends on callers loading the globals in the right order before invoking classification helpers.

## Integration points
`utf8_gen.py` imports this module for `ucs_symbol` formatting and to preload Unicode attributes before writing the glibc-style `UTF-8` charmap. Other local generators can reuse its dictionaries and predicate logic to stay aligned with glibc locale-generation rules rather than Python's own Unicode database.

## Risks
The design is global-state heavy, so repeated or partial initialization can leave stale data in memory. Range expansion stores one entry per code point, which is simple but memory-hungry. Classification policy intentionally diverges from raw Unicode in places to satisfy POSIX and ISO C expectations, so it is easy for a caller to assume "Unicode semantics" and get "glibc locale semantics" instead.

## Test/build signals
`verifications()` is the built-in self-check hook and is the clearest correctness signal in this file. Parse failures call `exit(1)` with specific stderr messages such as short lines or broken ranges, so build automation using this module will fail early on malformed upstream Unicode inputs.
