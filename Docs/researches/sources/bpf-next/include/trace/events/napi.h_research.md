# Research: sources/bpf-next/include/trace/events/napi.h

Source group: `group-003857-88679f10e845`
Grouped report: `Docs/researches/groups/group-003857-88679f10e845_research.md`

## `sources/bpf-next/include/trace/events/napi.h`
- Purpose: traces NAPI poll execution and DQL stall detection.
- Important symbols: `napi_poll` logs NAPI pointer, device, work, and budget; `dql_stall_detected` captures threshold, queue len, reap history, and a small history array.
- Dependencies/integration: depends on `struct napi_struct` and DQL history layout. Risk/study note: `memcpy(__entry->hist, hist, sizeof(entry->hist));` references `entry` rather than `__entry`, which looks like a likely typo worth checking in the actual tree context.
