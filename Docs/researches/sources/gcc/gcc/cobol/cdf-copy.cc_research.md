# Research: sources/gcc/gcc/cobol/cdf-copy.cc

## Purpose
`cdf-copy.cc` implements the COBOL `COPY ... REPLACING` support used by the frontend's Compiler Directives Facility. Its job is to normalize replacement patterns, manage copybook search paths and extension variants, and open copybook files while guarding against recursive inclusion.

## Important APIs/Data Structures
- `esc(size_t, const char[])` converts COPY replacement text into a regex-like pattern, escaping metacharacters and normalizing separator whitespace.
- `copybook_directory_add` and `copybook_extension_add` populate search directories and alternate suffixes.
- `copybook_t::extensions_add` mutates the global copybook search suffix list.
- `copybook_elem_t::open_file` resolves literal vs. searched copybook names, tries suffixes, and records the opened file.
- `line_t` is a small pointer-range helper, and `copybook_elem_t::suffixes` seeds default suffixes such as `.cpy`, `.cbl`, and `.cob`.

## Control Flow
The file first turns COPY replacement patterns into elastic-space match strings through `esc`. When option handling adds directories or extensions, the global `copybook` object records them. During COPY processing, `open_file` constructs a path from the current source directory and optional library name, tries literal or suffixed opens, and uses `cobol_filename(..., inode)` to reject self-recursive inclusion.

## Dependencies
It depends on `cobol-system.h`, `cbldiag.h`, `util.h`, and `copybook.h`, plus runtime helpers such as `xstrdup`, `xasprintf`, `ldirname`, and `xstrerror`. Behavior also depends on format queries like `is_reference_format()` and on filename/inode tracking supplied elsewhere.

## Integration Points
The parser in `cdf.y` fills the `copybook` object with source, library, suppression, and replacement data; this file provides the path-resolution and replacement-pattern mechanics behind that state. It is also tied to scanner/source-stack logic through `cobol_filename`.

## Risks
`esc` uses a single static 64 KiB buffer, so callers must copy the result and oversized replacement text can still trip assertions. Memory ownership is manual throughout, and `copybook_elem_t::clear()` explicitly notes a TODO to free replacement strings. Search semantics also depend on source format and suffix ordering, making subtle behavior regressions possible.

## Test/Build Signals
Useful signals are copybook-open diagnostics, recursive-include errors, and debug traces from `dbgmsg`. The file is also assertion-heavy, so malformed bounds or impossible path states should fail early in checking builds.
