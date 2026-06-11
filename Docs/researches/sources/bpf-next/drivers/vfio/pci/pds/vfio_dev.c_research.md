# Research: sources/bpf-next/drivers/vfio/pci/pds/vfio_dev.c

Source group: `group-003470-432149da14fc`
Grouped report: `Docs/researches/groups/group-003470-432149da14fc_research.md`

## `sources/bpf-next/drivers/vfio/pci/pds/vfio_dev.c`
Purpose: defines the PDS VFIO device object behavior: init/release/open/close, migration state machine hookup, reset semantics, and logging ops exposure. Important symbols: `pds_vfio_reset`, `pds_vfio_set_device_state`, `pds_vfio_get_device_state_size`, migration/log ops tables, and device helper accessors. Dependencies/integration: composes `lm.c` for migration transitions, `dirty.c` for logging, and `vfio_pci_core` for base device functionality. Risks/study notes: error-state handling intentionally short-circuits the generic state machine; close/reset paths must keep migration files and dirty tracking coherent with user-visible VFIO state.
