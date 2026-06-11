# Research: sources/bcc/libbpf-tools/biosnoop.c

Source group: `group-000065-ce71e1aac0ea`
Grouped report: `Docs/researches/groups/group-000065-ce71e1aac0ea_research.md`

## `sources/bcc/libbpf-tools/biosnoop.c`
- Purpose/role: selects the right kernel hooks, loads partitions/kallsyms, configures filters, and prints live per-I/O rows with optional timestamps and queued delay.
- Key points: userspace toggles between `block_io_start` tracepoint and `blk_account_io_start` fentry attach, and disables unavailable merge-bio probes via `ksyms__get_symbol`; `handle_event` decodes `cmd_flags` into RWBS strings and device names. Risks/study notes: timestamp mode uses userspace `clock_gettime` instead of kernel boot time for compatibility, and output meaning changes with `-Q` because `qdelta` may be `-1` if insert was missed.
