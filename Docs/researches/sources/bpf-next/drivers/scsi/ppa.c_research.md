# Research: sources/bpf-next/drivers/scsi/ppa.c

Source group: `group-003253-04cce0998fc4`
Grouped report: `Docs/researches/groups/group-003253-04cce0998fc4_research.md`

## `sources/bpf-next/drivers/scsi/ppa.c`
- Purpose: low-level parallel-port SCSI host driver for the Iomega PPA3/ZIP interface, implementing port arbitration, protocol handshakes, polled command execution, and parport attach/detach glue.
- Important symbols/config: `ppa_struct`; module param `mode`; arbitration helpers (`ppa_pb_claim`, `ppa_pb_dismiss`, `ppa_wakeup`); transfer helpers (`ppa_wait`, `ppa_in`, `ppa_out`); state machine `ppa_engine`; deferred pseudo-interrupt handler `ppa_interrupt`; probing path `ppa_init`/`device_check`.
- Dependencies: parport subsystem, SCSI midlayer, delayed work, raw port I/O helpers/macros from `ppa.h`. The driver relies on direct register twiddling rather than DMA or real interrupts.
- Integration role: registers as a `parport_driver`, claims a port-backed device, then exposes it as a single-command SCSI host (`can_queue = 1`) whose progress is advanced by scheduled work rather than hardware IRQs.
- Risks: heavy busy-waiting and jiffy-based polling make timing sensitive; only one outstanding command exists; `/proc` tuning via `ppa_write_info()` has minimal validation; abort/reset support is limited because the transport cannot reliably send SCSI MESSAGE phase control.
- Study notes: read the phase machine in `ppa_engine()` with `ppa_scsi_pointer(cmd)->phase` as the key state, then inspect `ppa_completion()` for the real data-path behavior and performance tradeoffs.
