# Research: sources/bpf-next/tools/testing/selftests/connector/proc_filter.c

Source group: `group-004608-68bb70c93ffc`
Grouped report: `Docs/researches/groups/group-004608-68bb70c93ffc_research.md`

## `sources/bpf-next/tools/testing/selftests/connector/proc_filter.c`
Purpose: userspace test/listener for the proc connector netlink interface, optionally using the event filter feature. Important symbols/config: `send_message()`, `register_proc_netlink()`, `handle_packet()`, `handle_events()`, `filter` global toggled by `-f`, and message size macros that switch between `struct proc_input` and legacy multicast op payloads. Dependencies: `NETLINK_CONNECTOR`, `linux/connector.h`, `linux/cn_proc.h`, epoll, and a kernel exposing proc connector events. Integration role: subscribes to proc events, counts them, and can request only `PROC_EVENT_NONZERO_EXIT` when filtering is enabled. Risks: several error-path return codes are overloaded; `event` parameter in `handle_packet()` is reassigned locally so caller-visible storage is unused; async signal handling uses a plain `volatile int`. Study notes: output is mostly diagnostic; the real ABI coverage is subscription setup and successful receipt/decoding of connector messages.
