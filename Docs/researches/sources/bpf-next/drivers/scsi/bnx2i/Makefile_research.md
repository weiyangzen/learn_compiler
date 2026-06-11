# Research: sources/bpf-next/drivers/scsi/bnx2i/Makefile

Source group: `group-003190-b35870a775de`
Grouped report: `Docs/researches/groups/group-003190-b35870a775de_research.md`

## `sources/bpf-next/drivers/scsi/bnx2i/Makefile`
Purpose: build recipe for the `bnx2i` module.

Important symbols/configuration: `bnx2i-y := bnx2i_init.o bnx2i_hwi.o bnx2i_iscsi.o bnx2i_sysfs.o` and `obj-$(CONFIG_SCSI_BNX2_ISCSI) += bnx2i.o`.

Dependencies: `CONFIG_SCSI_BNX2_ISCSI` from Kconfig.

Integration role: shows the subset composition of the final module. In this work item, `bnx2i_init.o` and `bnx2i_hwi.o` are only part of the full driver; `bnx2i_iscsi.o`/`bnx2i_sysfs.o` are referenced but not visible here.

Risks: none in logic, but it bounds what can be inferred from this subset.

Study notes: use this to understand cross-file references that are unresolved in the prompt.
