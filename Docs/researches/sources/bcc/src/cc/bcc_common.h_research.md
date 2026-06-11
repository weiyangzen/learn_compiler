# Research: sources/bcc/src/cc/bcc_common.h

Source group: `group-000071-c071ea93fe0d`
Grouped report: `Docs/researches/groups/group-000071-c071ea93fe0d_research.md`

## `sources/bcc/src/cc/bcc_common.h`
Header for the C ABI exported by `bcc_common.cc`. It declares opaque-module lifecycle, function/table inspection APIs, formatting/parsing helpers, perf-event field enumeration, and `bcc_func_load`. Study note: this is part of the externally consumable libbcc surface, so changes here are ABI-sensitive.
