# Research: sources/bpf-next/drivers/cxl/core/mbox.c

Source group: `group-001253-40bdafa203ae`
Grouped report: `Docs/researches/groups/group-001253-40bdafa203ae_research.md`

## `sources/bpf-next/drivers/cxl/core/mbox.c`
- Central mailbox layer for CXL memdev commands, user ioctl dispatch, command enumeration from CEL, event log draining, poison list retrieval, sanitize helpers, and common state initialization (`cxl_mailbox_init()`, `cxl_memdev_state_create()`).
- Important symbols are the UAPI-visible command table `cxl_mem_commands[]`, the raw-command deny lists (`cxl_disabled_raw_commands[]`, `security_command_sets[]`), `cxl_internal_send_cmd()` for transport/error normalization, and CEL walkers (`cxl_enumerate_cmds()`, `cxl_walk_cel()`) that populate `enabled_cmds`, poison support, security support, and feature capability level.
- Integration role is broad: user ioctls in `memdev.c` call `cxl_query_cmd()` / `cxl_send_cmd()`; event handling emits tracepoints and stores repair evidence through `cxl_event_trace_record()`; partition, timestamp, dirty-shutdown, poison, and sanitize helpers are reused across the core.
- Risks/study notes: payload screening is intentionally selective and opcode-specific, not a full semantic verifier; raw commands are allowed only when configured, not locked down, and not in protected/security classes; event-record draining clears hardware records after tracing, so trace consumers are the long-term visibility path; `cxl_mem_get_poison()` relies on device progress through the `MORE` flag and enforces a software cap via `mds->poison.max_errors`.
