# Research: sources/bpf-next/drivers/scsi/bfa/bfad_drv.h

Source group: `group-003188-5bf10cce78ed`
Grouped report: `Docs/researches/groups/group-003188-5bf10cce78ed_research.md`

## `sources/bpf-next/drivers/scsi/bfa/bfad_drv.h`
Purpose: core driver-private header defining adapter, port, vport, FCXP, and support structures, global tunables, flags, and key function prototypes.

Important symbols/configuration: `struct bfad_s` is the anchor object for a PCI function and carries HAL/FCS state (`bfa`, `bfa_fcs`), locks, completions, naming, stats, debugfs state, AEN queues, and port/vport lists. `struct bfad_port_s`, `struct bfad_vport_s`, `struct bfad_vf_s`, `struct bfad_fcxp`, and `struct bfad_hal_comp` are the main per-object wrappers. Module/global configuration includes queue depth and I/O sizing defaults (`BFAD_LUN_QUEUE_DEPTH`, `BFAD_IO_MAX_SGE`, `BFAD_MAX_SECTORS`) plus numerous `extern` tunables such as `supported_fc4s`, `max_xfer_size`, and `bfa_debugfs_enable`.

Dependencies: pulls in kernel PCI/SCSI/FC headers and BFA subsystem headers (`bfa_modules.h`, `bfa_fcs.h`, `bfa_plog.h`, `bfa_cs.h`). Many later source files depend on these typedefs and externs.

Integration role: this header defines the internal object model and shared state used across probe, transport, BSG, debugfs, interrupt, and FCS callback code. It is effectively the driver’s internal “platform” header.

Risks: `bfad_flags` and `port->flags` are bitfields with overlapping symbolic names (`BFAD_PORT_DELETE` shares value `0x1` but is for port flags, not adapter flags), so context matters. Many members are shared mutable state guarded by `bfad_lock`, but the header itself does not encode locking rules. Large structs with embedded subsystem objects make lifetime ownership nontrivial.

Study notes: understanding `struct bfad_s` and the object path from adapter -> port -> im_port -> SCSI host/rport is prerequisite for reading the rest of the subset. The extern globals suggest substantial module-parameter-driven behavior outside this prompt.
