# Research: sources/bcc/libbpf-tools/wakeuptime.c

Source group: `group-000070-bd46a8a7a2a5`
Grouped report: `Docs/researches/groups/group-000070-bd46a8a7a2a5_research.md`

## `sources/bcc/libbpf-tools/wakeuptime.c`
User-space front end for blocked-time stacks. It parses PID/user-thread/stack-depth/storage-size/min/max/duration options, sizes the `stackmap` before load, sleeps for the requested duration, then resolves stored kernel IPs via `ksyms__map_addr()` and prints each target/waker stack aggregate. Main risks are configurability and output volume: large stack depth/storage settings directly affect map sizing and later symbol-resolution cost.
