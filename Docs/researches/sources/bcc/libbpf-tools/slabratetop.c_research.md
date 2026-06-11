# Research: sources/bcc/libbpf-tools/slabratetop.c

Source group: `group-000070-bd46a8a7a2a5`
Grouped report: `Docs/researches/groups/group-000070-bd46a8a7a2a5_research.md`

## `sources/bcc/libbpf-tools/slabratetop.c`
User-space sampler for slab allocation totals: it selects the available kprobe symbol, sleeps by interval, dumps and sorts `slab_entries`, prints top rows, then deletes map contents for the next window. Important knobs are `sort_by`, `output_rows`, `clear_screen`, and positional `interval`/`count`; it depends on `trace_helpers.h` for timestamps/load average and on `kprobe_exists()` for symbol selection. Integration-wise this is a classic “periodic snapshot + destructive reset” tool, so study the map iteration/delete loops and their race exposure with in-flight kernel updates.
