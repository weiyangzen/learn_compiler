# Research: sources/bpf-next/tools/perf/trace/beauty/open_flags.c

Source group: `group-004543-a5a591892617`
Grouped report: `Docs/researches/groups/group-004543-a5a591892617_research.md`

## `sources/bpf-next/tools/perf/trace/beauty/open_flags.c`
Formats `open/openat` flags, handling access mode separately from bit flags, backfilling several `O_*` constants, and masking the trailing `mode` syscall argument when `O_CREAT` is absent. Integration is semantic as well as cosmetic because the argument mask changes later rendering; study notes are the explicit `O_LARGEFILE` redefinition and the careful `O_SYNC`/`O_DSYNC` handling for libc variance.
