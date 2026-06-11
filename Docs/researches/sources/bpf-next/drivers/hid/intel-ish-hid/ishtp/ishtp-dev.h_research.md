# Research: sources/bpf-next/drivers/hid/intel-ish-hid/ishtp/ishtp-dev.h

Source group: `group-001870-3b285e40d144`
Grouped report: `Docs/researches/groups/group-001870-3b285e40d144_research.md`

## `sources/bpf-next/drivers/hid/intel-ish-hid/ishtp/ishtp-dev.h`
Purpose: main device-private declarations for the ISHTP bus/provider, including hardware ops, firmware client records, device state enums, queue sizes, and `struct ishtp_device`. Important symbols/configuration: IPC sizes, client-count limits, `enum ishtp_dev_state`, `struct ishtp_hw_ops`, DMA buffer fields, BH FIFO fields, work items, and timing helpers like `ishtp_secs_to_jiffies()`.

Dependencies/integration: foundational header included by client/HBM/loader code; it defines the shared state all other ISHTP files mutate. Risks/study notes: many subsystems share one struct without explicit ownership boundaries, so this is the map for lock/state reasoning; note the flexible trailing `hw[]` storage and function-pointer driven hardware abstraction.
