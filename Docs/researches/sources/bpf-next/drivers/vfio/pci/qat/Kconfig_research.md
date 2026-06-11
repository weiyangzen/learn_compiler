# Research: sources/bpf-next/drivers/vfio/pci/qat/Kconfig

Source group: `group-003470-432149da14fc`
Grouped report: `Docs/researches/groups/group-003470-432149da14fc_research.md`

## `sources/bpf-next/drivers/vfio/pci/qat/Kconfig`
Purpose: build option for Intel QAT VF live-migration support under VFIO PCI. Important configuration: depends on QAT Gen4/5/6 PF drivers, selects `VFIO_PCI_CORE`. Integration role: enables a vendor VFIO variant rather than generic `vfio-pci` for supported QAT VFs. Study note: help text explicitly scopes the feature to migration support.
