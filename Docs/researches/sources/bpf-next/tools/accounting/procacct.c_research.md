# Research: sources/bpf-next/tools/accounting/procacct.c

Source group: `group-004412-36d466d05757`
Grouped report: `Docs/researches/groups/group-004412-36d466d05757_research.md`

## `sources/bpf-next/tools/accounting/procacct.c`
- Purpose: task-exit accounting demonstrator that listens for taskstats events and prints executable identity/resource usage for exiting tasks/processes.
- Important symbols/configuration: similar netlink helpers to `getdelays`; `print_procacct()`; `handle_aggr()`; always-running receive loop in `main()`.
- Dependencies: generic netlink/taskstats, `linux/acct.h`, device-major/minor helpers from `linux/kdev_t.h`.
- Integration role: specialized taskstats consumer focused on exit accounting, especially `ac_tgid`, `ac_tgetime`, executable device/inode, and command.
- Risks: always-on loop with limited shutdown handling; same manual parsing and family-registration patterns as `getdelays`. `send_cmd()` uses `na->nla_len = nla_len + 1 + NLA_HDRLEN`, which differs from sibling utilities and may reflect protocol quirks or inconsistency.
- Study notes: the `P`/`T` marker in `print_procacct()` comes from `AGROUP` and is useful when interpreting thread-vs-process exits.
