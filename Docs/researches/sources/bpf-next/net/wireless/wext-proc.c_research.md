# Research: sources/bpf-next/net/wireless/wext-proc.c

Source group: `group-004158-dbcbe5b0c60f`
Grouped report: `Docs/researches/groups/group-004158-dbcbe5b0c60f_research.md`

## `sources/bpf-next/net/wireless/wext-proc.c`
- Purpose: implements `/proc/net/wireless`, a seq-file view of wireless stats.
- Important symbols/config: `wireless_seq_printf_stats()` formats `struct iw_statistics`; `wireless_dev_seq_show()` prints the header with `WIRELESS_EXT`; `wext_proc_init()`/`wext_proc_exit()` create and remove the proc entry per netns.
- Dependencies/integration: consumes `get_wireless_stats()` from `wext-core.c`; uses RTNL during seq iteration over net devices.
- Risks/study notes: it mutates `stats->qual.updated` to clear “updated” flags after reporting, so reads have stateful side effects.
