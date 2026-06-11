# Research: sources/bpf-next/drivers/misc/ibmasm/heartbeat.c

Source group: `group-002304-ef2de321089c`
Grouped report: `Docs/researches/groups/group-002304-ef2de321089c_research.md`

## `sources/bpf-next/drivers/misc/ibmasm/heartbeat.c`
- Purpose: handle service-processor-to-OS heartbeat replies and suspend them after kernel panic so firmware can reboot the host.
- Important symbols/configuration: global `suspend_heartbeats`; panic notifier flips it in `panic_happened()`; `ibmasm_receive_heartbeat()` copies the incoming heartbeat message, changes type to `sp_write`, and re-executes it through the normal command path.
- Dependencies/integration: uses the same command infrastructure as normal dot commands; notifier registration happens in module init/exit.
- Risks/study notes: `suspend_heartbeats` is global across all devices, not per-processor; heartbeat command reuse assumes only one outstanding heartbeat command object per service processor.
