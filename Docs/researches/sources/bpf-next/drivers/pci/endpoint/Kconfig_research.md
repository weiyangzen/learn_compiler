# Research: sources/bpf-next/drivers/pci/endpoint/Kconfig

Source group: `group-002953-ff6269915880`
Grouped report: `Docs/researches/groups/group-002953-ff6269915880_research.md`

## `sources/bpf-next/drivers/pci/endpoint/Kconfig`
- Purpose: top-level Kconfig for PCI Endpoint support.
- Important configuration: `PCI_ENDPOINT` enables the endpoint core libraries; `PCI_ENDPOINT_CONFIGFS` adds configfs-based composition/control; `PCI_ENDPOINT_MSI_DOORBELL` enables using the EP MSI interrupt controller as a doorbell target.
- Dependencies/integration: endpoint support depends on `HAVE_PCI`; configfs and MSI doorbell features add `CONFIGFS_FS` and `GENERIC_MSI_IRQ` dependencies respectively; pulls in `drivers/pci/endpoint/functions/Kconfig`.
- Study notes: this file defines the framework-level feature gates used by endpoint controller and endpoint function drivers like `pci-epf-mhi.c`.
