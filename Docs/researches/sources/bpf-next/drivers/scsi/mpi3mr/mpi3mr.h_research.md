# Research: sources/bpf-next/drivers/scsi/mpi3mr/mpi3mr.h

Source group: `group-003236-c4e91708a75d`
Grouped report: `Docs/researches/groups/group-003236-c4e91708a75d_research.md`

## `sources/bpf-next/drivers/scsi/mpi3mr/mpi3mr.h`
- Purpose: umbrella driver header defining compile-time limits, reserved host tags, core runtime structures, transport/device state, and the main driver-internal API.
- Important symbols/config: version strings, queue sizing constants, timeout/reset constants, throttling defaults, diag-buffer sizing defaults, and helper macros like `MPI3MR_SGEFLAGS_SYSTEM_SIMPLE_END_OF_LIST`. Key structs are `mpi3mr_ioc` (central adapter state), `mpi3mr_drv_cmd` (serialized internal command tracker), queue info structs, SAS topology structs, target-device structs, and `diag_buffer_desc`.
- Dependencies: pulls in Linux block/SCSI/PCI APIs, the UAPI BSG header, SAS transport header, and all relevant MPI protocol headers. Many embedded members are direct host-side mirrors of MPI wire/config data.
- Integration role: all `.c` files share this contract. `mpi3mr_ioc` ties together MMIO registers, queue memory, interrupt bookkeeping, reset state, BSG state, target topology, PEL state, and diag-buffer trigger state.
- Risks: `mpi3mr_ioc` is large and highly concurrent, with many booleans/locks/atomics that must stay coherent across IRQ, workqueue, and admin-command paths. Visible maintenance hazards include duplicated declarations (`mpi3mr_check_rh_fault_ioc` appears twice) and duplicated macro definitions (`MPI3MR_MAX_NUM_HDB` appears twice with the same value), which suggest drift risk.
- Study notes: learn the driver from `mpi3mr_ioc`, then `mpi3mr_drv_cmd`, then `mpi3mr_tgt_dev`/SAS structs. The reserved host-tag layout is important because many admin paths key completion handling off fixed tags.
