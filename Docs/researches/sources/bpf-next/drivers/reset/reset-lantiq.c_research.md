# Research: sources/bpf-next/drivers/reset/reset-lantiq.c

Source group: `group-003139-9014da6a8851`
Grouped report: `Docs/researches/groups/group-003139-9014da6a8851_research.md`

## `sources/bpf-next/drivers/reset/reset-lantiq.c`
Purpose: Lantiq/XWAY reset controller with separate “set” and “status” bit numbers encoded per reset.

Important symbols/configuration: Reset IDs are packed as `(status << 8) | set` by `lantiq_rcu_reset_xlate()` from 2-cell DT args; `lantiq_rcu_reset_update()` toggles the set bit then polls status with retries and `usleep_range`.

Dependencies/integration: Probe parses reset and status register offsets from the node’s address cells and fetches the parent syscon regmap.

Risks/study notes: Unlike simple controllers, the status bit can differ from the set bit, which is why two cells are required. Timeouts are implemented manually rather than with a poll helper, so long stalls produce repeated sleep loops.
