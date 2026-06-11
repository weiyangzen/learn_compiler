# Research: sources/bpf-next/drivers/vfio/pci/pds/lm.h

Source group: `group-003470-432149da14fc`
Grouped report: `Docs/researches/groups/group-003470-432149da14fc_research.md`

## `sources/bpf-next/drivers/vfio/pci/pds/lm.h`
Purpose: declares the migration-file backing object and migration transition helpers for PDS VFIO. Important symbols: `struct pds_vfio_lm_file`, `pds_vfio_step_device_state_locked`, and save/restore cleanup helpers. Integration role: shared by VFIO orchestration and LM implementation. Study note: the struct exposes both SG table state and iterator cache, which is useful context when reading `lm.c`.
