# Research: sources/bpf-next/drivers/scsi/fnic/fnic.h

Source group: `group-003202-2dd4e697b37f`
Grouped report: `Docs/researches/groups/group-003202-2dd4e697b37f_research.md`

## `sources/bpf-next/drivers/scsi/fnic/fnic.h`
Top-level FNIC driver header defining device identity, driver-global constants, logging, core structs, state flags, and major function interfaces.

- Purpose: central private header for the FNIC driver, including the main `struct fnic`.
- Important symbols/configuration: driver identity/version, PCI IDs, I/O state bits, reset timeouts, queue sizing (`FNIC_WQ_COPY_MAX`, `FNIC_CQ_MAX`), logging masks, external globals such as `fnic_fdmi_support` and PC-RSCN handling controls.
- Key structs: `fnic_cmd_priv`, `fnic_frame_list`, `fnic_event`, `fnic_cpy_wq`, and especially `struct fnic`, which aggregates transport state, queues, timers, work items, pools, FIP data, and FDLS iport state.
- Dependencies: Linux interrupt/net/scsi/fc headers plus many local vNIC/FNIC headers including `fnic_fdls.h`.
- Integration role: ties together the firmware I/O path, frame-processing path, FDLS/FIP discovery, SCSI host integration, and driver management hooks.
- Risks: `struct fnic` is large and highly concurrent; many subsystems share `fnic_lock`, workqueues, timers, and pools. State is split across `fnic->state`, `iport.state`, `fabric.state`, and flag fields.
- Study notes: use this header as the map of ownership. When reading other files, identify which `struct fnic` fields they mutate and under which lock/context.
