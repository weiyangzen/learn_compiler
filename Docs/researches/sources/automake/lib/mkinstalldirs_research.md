# Research: sources/automake/lib/mkinstalldirs

## Purpose
`mkinstalldirs` is a portable directory-creation helper used by older Automake and downstream projects when `mkdir -p` behavior cannot be assumed.

## Important APIs/Data Structures
- Inputs are directory paths and optional mode-related flags parsed from the command line.
- Operational state includes the requested directory mode and per-path normalized directory fragments.
- The script has a simple linear structure with a parser loop and path-creation loops rather than many named helper functions.

## Control Flow
- It begins with usage/version handling and argument parsing in a `while test $# -gt 0` loop.
- The script then walks each requested path, progressively creating missing parent directories.
- Mode handling is applied through the `dirmode` branch, and final directory creation is retried in a portable way when parent components do not yet exist.

## Dependencies
- Relies on external `mkdir` and `chmod`.
- Distributed through `sources/automake/lib/local.mk` as one of the helper scripts installed with Automake.
- Functionally overlaps with newer `MKDIR_P`/`AC_PROG_MKDIR_P` logic in Autoconf, making it mostly legacy support.

## Integration Points
- Historical downstream make rules can call this helper directly.
- It is part of the installed Automake auxiliary-script set described by `lib/local.mk`.
- Newer `m4/mkdirp.m4` steers projects toward Autoconf's `AC_PROG_MKDIR_P`, so this helper is mostly for compatibility with older build assets.

## Risks
- Directory creation races and permission differences are always tricky in shell fallbacks.
- It is legacy infrastructure, so new changes may be poorly exercised compared with `mkdir -p`-based code paths.
- Projects that assume exact GNU `mkdir -p` semantics may still diverge on unusual filesystems or permission models.

## Test/Build Signals
- Runtime success is whether requested nested directories exist with the desired mode after invocation.
- Distribution/install coverage comes from `lib/local.mk`, which keeps it executable.
- The small size and narrow purpose make smoke testing through `--help` or simple directory creation the main verification path.
