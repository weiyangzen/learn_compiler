# Research: sources/bpf-next/drivers/scsi/imm.c

Source group: `group-003209-7c58dc056023`
Grouped report: `Docs/researches/groups/group-003209-7c58dc056023_research.md`

## `sources/bpf-next/drivers/scsi/imm.c`
- Purpose: low-level SCSI host driver for the Iomega MatchMaker/ZIP Plus parallel-port adapter.
- Important symbols/config: module param `mode`; per-adapter `imm_struct`; transport primitives `imm_connect()`, `imm_select()`, `imm_wait()`, `imm_in()/imm_out()`, `imm_send_command()`, `imm_completion()`, `imm_engine()`; host template `imm_template`; parport attach/detach paths `__imm_attach()` / `imm_detach()`.
- Dependencies: parport subsystem, direct port I/O (`inb/outb` via `imm.h`), delayed work instead of hardware interrupts, and the SCSI midlayer.
- Integration role: each parport device becomes a `Scsi_Host`; commands are single-threaded (`can_queue = 1`) and progressed by a delayed-work polling loop because the hardware does not generate real interrupts.
- Risks: timing is polling-heavy with many `udelay()` loops and manual state transitions; mode negotiation/autodetect is hardware-fragile; scatter/gather handling pads odd byte counts for transport reasons; abort support is intentionally limited because the interface cannot signal SCSI messages properly.
- Study notes: `imm_engine()` is the driver’s real state machine; phases 0..8 represent parport claim, SCSI selection, command send, optional data phase, and final status/message fetch. `device_check()` doubles as mode probing and initial hardware validation.
