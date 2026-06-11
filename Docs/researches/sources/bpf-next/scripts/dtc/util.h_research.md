# Research: sources/bpf-next/scripts/dtc/util.h

Source group: `group-004185-cff8d419c085`
Grouped report: `Docs/researches/groups/group-004185-cff8d419c085_research.md`

## `sources/bpf-next/scripts/dtc/util.h`
- Purpose: shared utility declarations/macros for dtc tools.
- Important symbols/configuration: GCC format/noreturn attributes, `die()`, `xmalloc()/xrealloc()`, `usage()`/`util_getopt_long()` helpers, and common option macro sets for consistent CLI behavior.
- Dependencies: stdlib/stdarg/stdbool/getopt.
- Integration role: lightweight support layer used pervasively by dtc sources for allocation, fatal errors, and option parsing.
- Risks and study notes: `die()` exits immediately and writes a fixed `FATAL ERROR:` prefix; allocation wrappers hard-fail instead of propagating errors, which simplifies callers but narrows recovery paths.
