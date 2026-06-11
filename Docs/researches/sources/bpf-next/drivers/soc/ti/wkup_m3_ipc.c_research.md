# Research: sources/bpf-next/drivers/soc/ti/wkup_m3_ipc.c

Source group: `group-003296-90ae51432727`
Grouped report: `Docs/researches/groups/group-003296-90ae51432727_research.md`

## `sources/bpf-next/drivers/soc/ti/wkup_m3_ipc.c`
- Purpose: IPC driver between MPU and AMx3 wakeup M3 remote processor, covering mailbox signaling, shared IPC registers, firmware/version handshakes, suspend commands, wake-source reporting, and optional voltage-scaling aux data.
- Important symbols: `wkup_m3_ipc_get()/put()`, `wkup_m3_prepare_low_power()`, `wkup_m3_finish_low_power()`, `wkup_m3_request_pm_status()`, `wkup_m3_request_wake_src()`, `wkup_m3_txev_handler()`, `wkup_m3_ipc_probe()`.
- Dependencies/integration: depends on mailbox, remoteproc, IPC MMIO, DT property `ti,rproc`, optional `firmware-name`, and is consumed directly by `pm33xx.c`.
- Risks: global singleton `m3_ipc_state`; asynchronous boot thread means availability is delayed after probe; `wkup_m3_copy_aux_data()` copies variable-size firmware data into a fixed `WKUP_M3_AUXDATA_SIZE` window with no explicit size check.
- Study notes: low-power entry is driven by writing several IPC registers, pinging the M3 over mailbox, then waiting for the TXEV interrupt to complete the handshake.
