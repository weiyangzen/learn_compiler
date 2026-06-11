# Research: sources/bpf-next/drivers/input/mouse/rpcmouse.c

Source group: `group-002027-2b4e6041a859`
Grouped report: `Docs/researches/groups/group-002027-2b4e6041a859_research.md`

## `sources/bpf-next/drivers/input/mouse/rpcmouse.c`
Purpose: simple Acorn RiscPC mouse driver reading hardware counters/registers on VSYNC interrupt and reporting relative motion/buttons. Important symbols are the static globals for last position and device pointer, `rpcmouse_irq()`, and module init/exit that request/free `IRQ_VSYNCPULSE`. Dependencies are architecture-specific I/O APIs (`iomd_readl`, raw MMIO address), ARM machine headers, IRQ APIs, and input core. Integration role: standalone platform/arch-specific input driver, not part of the `psmouse` framework. Risks/study notes: this is tightly coupled to specific hardware register addresses and legacy ARM machine headers, so portability is effectively nil.
