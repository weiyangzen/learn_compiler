# Research: sources/bpf-next/drivers/parport/parport_gsc.c

Source group: `group-002944-94c11ed5645f`
Grouped report: `Docs/researches/groups/group-002944-94c11ed5645f_research.md`

## `sources/bpf-next/drivers/parport/parport_gsc.c`
- Purpose: HP PA-RISC GSC/LASI parallel-port backend for integrated PC-style hardware, with its own register accessors and mode probing but using the generic parport core interfaces.
- Important symbols/config: `clear_epp_timeout()`, `parport_SPP_supported()`, and `parport_PS2_supported()` implement capability probing; `parport_gsc_ops` exposes the per-port operations. `parport_gsc_probe_port()` builds a temporary `struct parport`, probes, then calls `parport_register_port()` and installs the cloned ops/private state.
- Dependencies/integration: depends on `parport_gsc.h` inline accessors, PA-RISC device discovery (`struct parisc_driver`, `register_parisc_driver`), and generic helpers like `parport_ieee1284_*`, `parport_announce_port()`, and `parport_irq_handler`.
- Risks/study notes: mode detection only visibly enables `PARPORT_MODE_PCSPP` and optionally `PARPORT_MODE_TRISTATE`; EPP/ECP callbacks exist in the ops table, but no visible probe sets those mode bits. Resource lifetime is manual: IRQ, private data, and cloned ops are all explicitly freed in `parport_remove_chip()`.
