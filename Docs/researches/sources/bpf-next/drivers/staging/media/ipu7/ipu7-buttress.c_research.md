# Research: sources/bpf-next/drivers/staging/media/ipu7/ipu7-buttress.c

Source group: `group-003337-3e1148639615`
Grouped report: `Docs/researches/groups/group-003337-3e1148639615_research.md`

## `sources/bpf-next/drivers/staging/media/ipu7/ipu7-buttress.c`
- Purpose: buttress services for secure IPC with CSE, interrupt demux, subsystem power sequencing, authentication, TSC sync/read, and low-level device setup.
- Important symbols: `ipu_buttress_ipc_reset()`, `ipu_buttress_isr()/isr_threaded()`, `ipu_buttress_powerup()/powerdown()`, `ipu_buttress_authenticate()`, `ipu_buttress_start_tsc_sync()`, `ipu_buttress_init()`.
- Dependencies: `ipu7.h`, bus headers, buttress register definitions, PM runtime, polling/completion APIs, x86 CPU matching.
- Integration role: this is the hardware-management hub beneath subsystem drivers; runtime PM, secure boot/auth, and shared IRQ policy all pass through here.
- Risks: complex secure IPC state machine with manual CSR bit choreography; runtime IRQ path temporarily disables subsystem IRQ bits and re-enables them in the threaded handler; behavior diverges across IPU7/IPU7.5/IPU8 revisions.
- Study notes: read in layers: `ipu_buttress_init()` sets up policy, IRQ functions route events, then power/auth/TSC helpers provide the service surface used by higher layers.
