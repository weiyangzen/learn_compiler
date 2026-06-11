# Research: sources/bpf-next/drivers/vfio/pci/pds/cmds.h

Source group: `group-003470-432149da14fc`
Grouped report: `Docs/researches/groups/group-003470-432149da14fc_research.md`

## `sources/bpf-next/drivers/vfio/pci/pds/cmds.h`
Purpose: public command wrapper interface for the PDS VFIO subdriver. Important symbols: prototypes for client registration, LM save/restore/suspend/resume, host-VF status, and dirty tracking control. Integration role: consumed by `dirty.c`, `lm.c`, and PCI/VFIO orchestration files. Study note: the header is thin; semantics live almost entirely in `cmds.c`.
