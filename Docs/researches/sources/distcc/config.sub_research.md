# Research: sources/distcc/config.sub

## Purpose
`config.sub` validates and canonicalizes a user-supplied or tool-generated machine triple/alias into GNU config format.

## Important APIs/Data Structures
- Metadata variables mirror other GNU config helpers: `timestamp`, `usage`, `version`, `help`.
- Parsing variables `maybe_os`, `os`, and `basic_machine` split and normalize the input.
- Large shell `case` blocks map aliases, CPU names, manufacturers, and OS variants to canonical forms.

## Control Flow
The script parses options, requires exactly one non-option argument, separates machine and OS/kernel fragments, normalizes common aliases and manufacturer names, then walks extensive case logic to emit a canonicalized `CPU-MANUFACTURER-OS` or `CPU-MANUFACTURER-KERNEL-OS` string.

## Dependencies
- POSIX shell plus `sed` and standard text processing.
- GNU config ecosystem maintenance outside this repository.

## Integration Points
- Used by Autoconf-generated `configure` to normalize target/build/host values.
- Works alongside `config.guess`; `config.guess` discovers a triple and `config.sub` validates or canonicalizes triples.

## Risks
- Like `config.guess`, this is vendored generated infrastructure with high complexity and low local ownership.
- Alias tables can age out as new platforms appear.

## Test/Build Signals
The build signal is successful `configure` processing of explicit or discovered triples. Miscanonicalization here typically manifests as unsupported-host logic or wrong platform feature checks later in configuration.
