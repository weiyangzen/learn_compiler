# Research: sources/bpf-next/drivers/misc/ibmasm/r_heartbeat.c

Source group: `group-002304-ef2de321089c`
Grouped report: `Docs/researches/groups/group-002304-ef2de321089c_research.md`

## `sources/bpf-next/drivers/misc/ibmasm/r_heartbeat.c`
- Purpose: userspace-driven reverse heartbeat loop from OS to service processor.
- Important symbols/configuration: static packed `rhb_dot_cmd` is command `4.3.6`; `ibmasm_start_reverse_heartbeat()` repeatedly sends it, waits for response, sleeps up to `REVERSE_HEARTBEAT_TIMEOUT`, and aborts after three failures or interruption; `ibmasm_stop_reverse_heartbeat()` wakes the waiter.
- Dependencies/integration: invoked through `ibmasmfs` reverse-heartbeat files and reuses normal command execution/waiting.
- Risks/study notes: return contract is unusual: success path returns `1`, interruption returns `-EINTR`. The loop tolerates intermittent failures rather than failing immediately.
