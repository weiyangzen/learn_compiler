# Research: sources/bpf-next/drivers/md/dm-log-userspace-transfer.c

Source group: `group-002080-9bacbc7e24f8`
Grouped report: `Docs/researches/groups/group-002080-9bacbc7e24f8_research.md`

## `sources/bpf-next/drivers/md/dm-log-userspace-transfer.c`
- Purpose: transport layer between kernel DM log code and userspace server using connector/netlink messages.
- Important symbols: global preallocated `cn_msg`/`dm_ulog_request` buffers (`DM_ULOG_PREALLOCED_SIZE`), `dm_ulog_lock` to serialize sends, `receiving_pkg` stack objects queued in `receiving_list`, `dm_ulog_sendto_server()`, `fill_pkg()`, `cn_ulog_callback()`, and `dm_consult_userspace()`.
- Dependencies/integration: depends on connector callbacks (`cn_add_callback`, `cn_netlink_send`), `dm-log-userspace.h` request ABI, completions, and retry timeout logic. `dm_consult_userspace()` is the only exposed RPC-like API used by the base file.
- Risks/study notes: transport is explicitly unreliable. Requests resend on timeout or `-EAGAIN`, and the matching key is a monotonically incremented `seq`. Payload size is capped by the static buffer; oversize requests fail with `-EINVAL`. Stack-backed wait entries plus global list/completion matching are subtle and worth tracing carefully.
