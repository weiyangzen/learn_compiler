# Research: sources/bpf-next/tools/include/nolibc/getopt.h

Source group: `group-004420-ce0109cfa5ce`
Grouped report: `Docs/researches/groups/group-004420-ce0109cfa5ce_research.md`

## `sources/bpf-next/tools/include/nolibc/getopt.h`
Purpose: compact `getopt` implementation adapted from musl.

Important symbols/configuration: weak globals `optarg`, `optind`, `opterr`, `optopt`; static internal `__optpos`; `getopt()` with support for `-`/`+` optstring prefixes and `::` optional-arg style.

Dependencies/integration: forward declares `stderr` and `fprintf`; relies on nolibc stdio later.

Risks/study notes: not a full GNU `getopt_long` stack. Error messages go straight to `stderr`.
