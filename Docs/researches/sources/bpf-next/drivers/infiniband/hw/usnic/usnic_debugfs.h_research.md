# Research: sources/bpf-next/drivers/infiniband/hw/usnic/usnic_debugfs.h

Source group: `group-002006-7fc7acca3f78`
Grouped report: `Docs/researches/groups/group-002006-7fc7acca3f78_research.md`

## `sources/bpf-next/drivers/infiniband/hw/usnic/usnic_debugfs.h`
Purpose: prototypes for the debugfs subsystem. Important symbols: init/exit plus per-flow add/remove APIs. Dependencies/integration: imported by QP-group and module-init code. Risks/study notes: no stubs for disabled debugfs are shown here, so that behavior must come from kernel debugfs APIs.
