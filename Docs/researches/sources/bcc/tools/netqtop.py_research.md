# Research: sources/bcc/tools/netqtop.py

Source group: `group-000080-ef043ae8fb10`
Grouped report: `Docs/researches/groups/group-000080-ef043ae8fb10_research.md`

## `sources/bcc/tools/netqtop.py`
- Purpose: userspace frontend for `netqtop.c`, selecting an interface, computing queue counts from sysfs, and printing per-queue packet-size/throughput tables.
- Important symbols/config: `Devname` seeds BPF `name_map`; `print_table()` and `print_result()` format TX and RX maps, optionally adding BPS/PPS.
- Dependencies/integration: loads `netqtop.c` with `BPF(src_file=EBPF_FILE)`, checks for hash-table batch deletion support, and reads `/sys/class/net/<if>/queues` to determine queue counts.
- Risks/study notes: assumes `EBPF_FILE = "netqtop.c"` is reachable from current working directory; output totals depend on periodic map clearing, so interval choice directly affects derived throughput.
