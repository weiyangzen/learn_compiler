# Research: sources/bpf-next/drivers/infiniband/hw/vmw_pvrdma/Makefile

Source group: `group-002007-7349a1e9ef34`
Grouped report: `Docs/researches/groups/group-002007-7349a1e9ef34_research.md`

## `sources/bpf-next/drivers/infiniband/hw/vmw_pvrdma/Makefile`
Purpose: kernel build wiring for the VMware PVRDMA module.

Important configuration: `obj-$(CONFIG_INFINIBAND_VMWARE_PVRDMA) += vmw_pvrdma.o` and `vmw_pvrdma-y := ...` list the compilation units. The object list shows the subsystem split: command transport, CQ, doorbell/UAR, probe/main, misc/page-dir helpers, MR, QP, SRQ, and verbs glue.

Integration role: ties Kconfig enablement to the final linked module.

Risks/study notes: the file list is a useful map of code ownership boundaries; missing source here would silently drop functionality from the module.
