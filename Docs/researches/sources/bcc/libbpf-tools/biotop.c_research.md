# Research: sources/bcc/libbpf-tools/biotop.c

Source group: `group-000065-ce71e1aac0ea`
Grouped report: `Docs/researches/groups/group-000065-ce71e1aac0ea_research.md`

## `sources/bcc/libbpf-tools/biotop.c`
- Purpose/role: periodically drains the `counts` map, sorts rows, and prints per-process block I/O summaries.
- Key points: important helpers are the dynamic `vector` of `/proc/diskstats` entries, `dump_hash(... lookup_and_delete=true)` via `map_helpers.h`, and sort modes `ALL/IO/BYTES/TIME`; hook selection switches between block tracepoints and kprobe variants depending on kernel support. Risks/study notes: sort comparators subtract 64-bit counters into `int`, which can overflow, and disk-name resolution is best-effort from a snapshot of `/proc/diskstats`.
