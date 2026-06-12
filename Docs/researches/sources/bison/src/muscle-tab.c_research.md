# Research: sources/bison/src/muscle-tab.c

## Purpose
This file manages Bison's "muscle" table, the key-value environment used to feed the M4 skeletons that generate parser code. It stores raw and escaped values, tracks `%define` variables and their metadata, serializes locations, preserves backward compatibility with obsolete directive names, and finally emits `m4_define` statements for all accumulated entries.

## Important APIs/Data Structures
Core types are `muscle_kind`, `muscle_entry`, and `muscle_percent_define_how`. Global state includes the `muscle_obstack` scratch arena and the `muscle_table` hash table. Major APIs are `muscle_init`, `muscle_insert`, `muscle_find_const`, `muscle_find`, `muscle_code_grow`, `muscle_location_grow`, `%define` insertion/query helpers, `%code` growth, and `muscles_m4_output`.

## Control Flow
Initialization creates the obstack and hash table, then eagerly marks `cex.timeout` as used to suppress warnings. Simple inserts overwrite or create hash entries; grow operations reconstruct values in the obstack with separators and terminators. Location serialization encodes boundaries with M4-safe escaping, while `location_decode` and `string_decode` reverse that encoding for query helpers. `%define` insertion applies obsolete-name migration, conflict checks between command-line and grammar definitions, location/syncline recording, and usage tracking. `muscles_m4_output` finally walks the hash table and prints one `m4_define` per entry.

## Dependencies
The file depends on hashing, quoting, diagnostics, file-name mapping, fix-it registration, option flags, and `location` helpers. It also relies on `uniqstr` concatenation macros for canonical muscle key names.

## Integration Points
`main.c` initializes and frees the muscle table early and late in process lifetime. `lalr.c`, `ielr.c`, `output.c`, and CLI/grammar parsing code query `%define` values through this module. `output.c` eventually serializes the whole muscle environment into the M4 subprocess that expands the selected skeleton.

## Risks
This module combines several responsibilities: data storage, escaping/decoding, option precedence, compatibility rewrites, and output serialization. Bugs here can surface as malformed generated code, wrong `%define` semantics, or broken source locations inside output. The split between immutable `value` pointers and mutable `storage` ownership is subtle, and `muscle_find` has a sharp edge: it is only safe when the caller knows the current entry resides in owned storage.

## Test/Build Signals
`local.mk` builds this file into the executable. Strong signals include stable `%define` behavior across command-line and grammar-file definitions, correct source-line directives in generated output, and well-formed `m4_define` streams consumed by the skeleton processor.
