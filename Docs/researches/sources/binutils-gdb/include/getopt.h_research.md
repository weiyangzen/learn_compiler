# Research: sources/binutils-gdb/include/getopt.h

Source group: `group-000482-122a132eb353`
Grouped report: `Docs/researches/groups/group-000482-122a132eb353_research.md`

## `sources/binutils-gdb/include/getopt.h`
Purpose: portable declarations for `getopt`, `getopt_long`, and GNU-style long options. Important symbols: globals `optarg`, `optind`, `opterr`, `optopt`; `struct option`; `no_argument`/`required_argument`/`optional_argument`; prototypes gated by `HAVE_DECL_*`, `__GNU_LIBRARY__`, and language mode. Integration role: consistent option-parsing API across hosts lacking suitable system headers. Risk: prototype suppression logic is intentionally complex to avoid clashes with libc, so build configuration macros materially affect which declarations appear.
