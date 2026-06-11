# Research: sources/bpf-next/arch/powerpc/sysdev/Kconfig

Source group: `group-000852-435eea665e64`
Grouped report: `Docs/researches/groups/group-000852-435eea665e64_research.md`

## `sources/bpf-next/arch/powerpc/sysdev/Kconfig`
Defines low-level sysdev build switches such as `PPC4xx_PCI_EXPRESS`, `PPC_MSI_BITMAP`, `GE_FPGA`, and `FSL_CORENET_RCPM`, and pulls in the XICS/XIVE sub-Kconfigs. Its role is mostly selection plumbing, but these bools materially decide which platform backends in this directory exist at all.
