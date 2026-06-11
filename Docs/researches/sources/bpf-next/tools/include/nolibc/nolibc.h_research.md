# Research: sources/bpf-next/tools/include/nolibc/nolibc.h

Source group: `group-004420-ce0109cfa5ce`
Grouped report: `Docs/researches/groups/group-004420-ce0109cfa5ce_research.md`

## `sources/bpf-next/tools/include/nolibc/nolibc.h`
Purpose: umbrella include for the entire nolibc environment and marker definition `NOLIBC`.

Important symbols/configuration: pulls in `std.h`, `arch.h`, `sys.h`, many `sys/*` wrappers, libc-like headers (`ctype.h`, `stdio.h`, `stdlib.h`, etc.), then defines `NOLIBC`.

Dependencies/integration: central entrypoint for building tiny static programs with `-include nolibc.h` or `-I` include path.

Risks/study notes: many subordinate headers include `nolibc.h` first to expose all global symbols, so include recursion discipline depends on guards being correct everywhere.
