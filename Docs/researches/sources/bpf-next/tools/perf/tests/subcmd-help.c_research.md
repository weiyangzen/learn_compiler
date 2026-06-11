# Research: sources/bpf-next/tools/perf/tests/subcmd-help.c

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/subcmd-help.c`
Unit tests for libsubcmd help/cmdname utilities. It exercises `add_cmdname`, `is_in_cmdlist`, `uniq`, and `exclude_cmds` through four cases: load, uniquify, exclude overlaps, and exclude disjoint sets. Dependencies are `<subcmd/help.h>` and the perf test framework macros. Integration role is internal library regression coverage for command-name set operations used by help/listing logic. Risk is low; tests are deterministic and in-memory.
