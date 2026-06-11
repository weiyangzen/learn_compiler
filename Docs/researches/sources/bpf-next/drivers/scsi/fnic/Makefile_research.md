# Research: sources/bpf-next/drivers/scsi/fnic/Makefile

Source group: `group-003201-844aa65d2042`
Grouped report: `Docs/researches/groups/group-003201-844aa65d2042_research.md`

## `sources/bpf-next/drivers/scsi/fnic/Makefile`
- Purpose: Kbuild aggregation for the FNIC driver object when `CONFIG_FCOE_FNIC` is enabled.
- Important symbols/configuration: `obj-$(CONFIG_FCOE_FNIC) += fnic.o`; composite object list `fnic-y := ...` including transport/control/data-path pieces (`fip.o`, `fnic_main.o`, `fnic_scsi.o`) and Cisco vNIC support files (`vnic_cq.o`, `vnic_dev.o`, `vnic_rq.o`, `vnic_wq*.o`).
- Dependencies/integration: defines the internal build composition only; it shows that FNIC is split across both FCoE/FIP logic and generic Cisco VIC queue/device helpers.
- Risks/study notes: for build- or link-related research, this file is the authoritative manifest for the FNIC object graph visible in this prompt.
