# Research: sources/bpf-next/tools/lib/thermal/thermal_nl.c

Source group: `group-004430-7b1fd952778e`
Grouped report: `Docs/researches/groups/group-004430-7b1fd952778e_research.md`

## `sources/bpf-next/tools/lib/thermal/thermal_nl.c`
Purpose: low-level generic-netlink transport utilities for libthermal, including connect/disconnect, message send/receive, and multicast group subscription discovery. Important symbols: thread-local `err`/`done`, callback handlers (`nl_error_handler`, `nl_finish_handler`, `nl_ack_handler`), `nl_send_msg()`, `nl_get_multicast_id()`, `nl_thermal_connect()`, `nl_subscribe_thermal()`, `nl_unsubscribe_thermal()`. Dependencies/integration: depends on libnl callback/socket APIs and underpins `commands.c`, `events.c`, and `sampling.c`. Risks/study notes: `nl_thermal_connect()` leaks resources on some callback-setup failure paths because it returns `THERMAL_ERROR` without freeing the allocated socket/callback objects; thread-local state avoids cross-thread interference but is still process-global within a thread.
