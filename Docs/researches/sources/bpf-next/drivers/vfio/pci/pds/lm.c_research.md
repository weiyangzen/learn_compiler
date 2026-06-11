# Research: sources/bpf-next/drivers/vfio/pci/pds/lm.c

Source group: `group-003470-432149da14fc`
Grouped report: `Docs/researches/groups/group-003470-432149da14fc_research.md`

## `sources/bpf-next/drivers/vfio/pci/pds/lm.c`
Purpose: manages live-migration anon-inode files and their backing memory for PDS save/restore flows, plus device-state transition actions tied to those files. Important symbols: `pds_vfio_lm_file`, `pds_vfio_get_lm_file`, sequential SG-backed page lookup, save/read and restore/write file ops, and `pds_vfio_step_device_state_locked`. Dependencies/integration: uses LM command helpers from `cmds.c`, dirty disable from `dirty.c`, and exports the migration state-step function consumed by `vfio_dev.c`. Risks/study notes: file lifetime is manually reference-counted with extra `get_file/fput`; save and restore sizes differ materially; sequential page lookup optimization assumes stream-like access patterns.
