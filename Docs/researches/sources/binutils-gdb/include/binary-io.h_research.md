# Research: sources/binutils-gdb/include/binary-io.h

Source group: `group-000478-0e698fdf6f40`
Grouped report: `Docs/researches/groups/group-000478-0e698fdf6f40_research.md`

## `sources/binutils-gdb/include/binary-io.h`
- Purpose and integration: portability shim for binary/text I/O mode handling, mainly for DOS/Windows-like environments. It normalizes `O_BINARY`, `O_TEXT`, `setmode`, `fileno`, and provides `SET_BINARY(fd)` for callers that need raw binary streams.
- Important symbols and risks: behavior depends on pre-including `<fcntl.h>` and `<stdio.h>`; platform branches cover MSC, BeOS, EMX/DJGPP/Cygwin. Main risks are include-order sensitivity, macro redefinition of `fileno`, and the DJGPP special case that avoids binary mode on ttys.
