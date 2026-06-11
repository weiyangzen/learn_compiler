# Research: sources/bpf-next/lib/cmdline.c

Source group: `group-003957-323807b0831a`
Grouped report: `Docs/researches/groups/group-003957-323807b0831a_research.md`

## `sources/bpf-next/lib/cmdline.c`
- Purpose: generic parsers for kernel command line/module option strings.
- Important symbols: `get_option()`, `get_options()`, `memparse()`, `parse_option_str()`, `next_arg()`, plus internal `get_range()`.
- Dependencies/config: uses legacy `simple_strtoull/simple_strtol`, string/ctype helpers, exported for broad kernel use.
- Integration role: shared parser layer for numeric lists/ranges, memory-size suffixes, and `param=value` tokenization.
- Risks: `get_options()` range expansion only supports positive ascending ranges; `next_arg()` quote handling is intentionally limited and does not support escaped quotes.
- Study notes: return codes from `get_option()` are important (`0/1/2/3`); `memparse()` performs repeated `<<= 10` suffix scaling.
