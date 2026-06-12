# Research: sources/coccinelle/extra/classic_patch.ml

## Purpose
This module parses and re-emits classic Git diff files at a coarse file-granularity. It is a utility layer for higher-level tools such as patch splitting.

## Important APIs/Data Structures
- `type patch = patchitem list`
- `type patchitem = File of filename * string * string list`
- `parse_patch : filename -> patch`
- `unparse_patch : patch -> filename -> unit`

## Control Flow
`parse_patch` reads all lines, splits the file on lines matching `^diff`, validates a `diff --git a/... b/...` header, asserts both paths are the same, and stores each diff chunk as a `File` item containing the normalized filename, header line, and body lines. `unparse_patch` writes the stored structure back out verbatim.

## Dependencies
It depends on `Common` helpers for file reading, writing, and regexp splitting. It also relies on regular-expression matching utilities exposed through `Common` operators.

## Integration Points
The `.mli` notes that it is used by `tools/split_patch`. Because it preserves patch chunk bodies as raw strings, it works as a lightweight structural helper rather than a semantic diff parser.

## Risks
The parser only accepts Git-style `diff --git` headers and asserts path equality between `a/` and `b/`, so renamed files or nonstandard patches may fail. It also does not parse hunk structure, making it unsuitable for content-aware patch analysis.

## Test/Build Signals
This utility is small enough that build success mostly checks API consistency. Runtime validation should use representative patch inputs from the consuming tools.
