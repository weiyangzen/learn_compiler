# Research: sources/bpf-next/drivers/md/dm-log-userspace-transfer.h

Source group: `group-002080-9bacbc7e24f8`
Grouped report: `Docs/researches/groups/group-002080-9bacbc7e24f8_research.md`

## `sources/bpf-next/drivers/md/dm-log-userspace-transfer.h`
- Purpose: small internal header exposing the userspace-log transport API and message prefix.
- Important symbols: `dm_ulog_tfr_init()`, `dm_ulog_tfr_exit()`, `dm_consult_userspace(...)`; `DM_MSG_PREFIX` tags logging.
- Dependencies/integration: included by the userspace dirty-log implementation; relies on `uint64_t`/`size_t` types coming from kernel headers already included by users.
- Risks/study notes: the interface is narrow but ABI-sensitive because callers pass raw request codes and byte payloads; understanding correctness requires reading both this header and the transfer `.c` implementation together.
