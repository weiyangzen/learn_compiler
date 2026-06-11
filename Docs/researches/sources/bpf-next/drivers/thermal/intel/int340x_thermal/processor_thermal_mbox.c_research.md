# Research: sources/bpf-next/drivers/thermal/intel/int340x_thermal/processor_thermal_mbox.c

Source group: `group-003363-4472921e3793`
Grouped report: `Docs/researches/groups/group-003363-4472921e3793_research.md`

## `sources/bpf-next/drivers/thermal/intel/int340x_thermal/processor_thermal_mbox.c`
- Purpose: mailbox transport for processor thermal MMIO commands, used by workload hint and power-floor configuration paths.
- Key symbols: `wait_for_mbox_ready()` polls interface busy bit; `processor_thermal_send_mbox_read_cmd()` / `_write_cmd()` serialize access with `mbox_lock`; `processor_thermal_mbox_interrupt_config()` performs read-modify-write of mailbox interrupt config including optional time-window programming.
- Dependencies/integration: MMIO offsets `0x5810/0x5818`, `struct proc_thermal_device`, exported INT340X_THERMAL namespace symbols.
- Risks/study notes: polling is bounded by `MBOX_RETRY_COUNT` with no explicit delay; read path returns 32-bit or 64-bit data depending on command ID; callers rely on the global mutex for cross-feature serialization.
