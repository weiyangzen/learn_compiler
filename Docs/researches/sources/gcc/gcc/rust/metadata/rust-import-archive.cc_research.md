# Research: sources/gcc/gcc/rust/metadata/rust-import-archive.cc

## Purpose
This file implements archive-aware import discovery for the Rust frontend. It detects normal, thin, and AIX big archive formats; iterates members; resolves nested or external members for thin archives; and concatenates any Rust export streams found inside object members.

## Important APIs/data structures
- Archive magic constants `armag`, `armagt`, `armagb`, and `arfmag` define supported archive signatures.
- `Import::is_archive_magic(const char*)` recognizes whether a file begins with any supported archive format.
- `Archive_file` encapsulates archive metadata and member access. Key state includes filename, fd, file size, first member offset, extended name table, archive-kind flags, source location, and a map of cached nested archives.
- `Archive_header`, `Archive_big_header`, and `Archive_fl_header` model archive header formats.
- `Archive_iterator` provides sequential traversal over archive members while skipping special entries such as symbol tables and extended-name tables.
- `Stream_concatenate` is an `Import::Stream` implementation that chains multiple member export streams together.
- `Import::find_archive_export_data(...)` is the public entry point used by the import subsystem.

## Control flow
- `find_archive_export_data()` initializes `Archive_file`, iterates all members, resolves each member to a file descriptor plus offset, and asks `find_object_export_data()` whether that member contains Rust export data.
- `Archive_file::initialize()` inspects the magic header and routes to `initialize_archive()` or `initialize_big_archive()`.
- Normal archive initialization optionally loads the extended-name table from the special `/` member.
- Member headers are parsed through `read_header()`, which delegates to big-archive or normal-archive readers. `interpret_header()` decodes normal archive name forms including inline names, symbol tables, extended-name references, and nested thin-archive offsets.
- Thin archives can reference external files or nested archives; `get_file_and_offset()` resolves those cases recursively and caches opened nested archives.
- `Stream_concatenate` hides the fact that multiple archive members may each contribute export data by presenting a single sequential import stream to later readers.

## Dependencies
- Includes Rust diagnostics and `rust-imports.h`, plus POSIX file APIs and path helpers through the system header layer.
- Relies on `Import::find_object_export_data()` from `rust-imports.cc` to inspect individual members.

## Integration points
- `rust-imports.cc` calls `Import::is_archive_magic()` and `Import::find_archive_export_data()` when direct file/object inspection fails.
- Any crate packaged into `.a` archives, thin archives, or AIX big archives depends on this code path for metadata discovery.
- The concatenated stream output feeds directly into `ExternCrate` metadata loading.

## Risks
- Archive parsing is adapted from another frontend and is format-sensitive; subtle offset or header-interpretation errors could silently miss metadata in some archive layouts.
- Thin archive support opens external and nested archives recursively, which increases I/O complexity and resource-management risk.
- `Archive_iterator::operator==` compares `this->off_` to `p->off`, which appears to reference a nonexistent member accessor syntax and deserves scrutiny; if this compiles through an unusual mechanism, it is still easy to misread and maintain incorrectly.

## Test/build signals
- No local tests are present here.
- Runtime signals include successful imports from `.a`/thin archives, correct handling of empty archives, and clear diagnostics for malformed headers or unreadable nested members.
- Build-time signal is mostly interface compatibility with the broader import subsystem.
