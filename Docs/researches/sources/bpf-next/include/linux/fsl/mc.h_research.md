# Research: sources/bpf-next/include/linux/fsl/mc.h

Source group: `group-003758-9554b61eab0a`
Grouped report: `Docs/researches/groups/group-003758-9554b61eab0a_research.md`

## `sources/bpf-next/include/linux/fsl/mc.h`
Purpose: major public API for the Freescale/NXP Management Complex bus and MC command portal model.
Key symbols/config: `struct fsl_mc_driver`, resource pool enums, `struct fsl_mc_resource`, IRQ wrapper, object descriptors, `struct fsl_mc_device`, MC command header encoding/decoding helpers, `struct fsl_mc_io`, bus/portal/object/IRQ APIs, bus type predicates, and DPBP/DPCON control APIs.
Dependencies/integration: deep integration with Linux device model, IRQ domains/MSI, DMA/IOMMU, and the MC firmware command protocol via `struct fsl_mc_command` from UAPI.
Risks/study notes: token/cmd header endianness handling is explicit and central. `fsl_mc_io` locking differs between atomic and non-atomic portals; callers must honor that contract or race MC commands.
