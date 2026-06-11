# Research: sources/bpf-next/drivers/perf/hisilicon/Kconfig

Source group: `group-002970-247df7ebefe4`
Grouped report: `Docs/researches/groups/group-002970-247df7ebefe4_research.md`

## `sources/bpf-next/drivers/perf/hisilicon/Kconfig`
Defines three build-time knobs under `drivers/perf/hisilicon`: `HISI_PMU` for the shared HiSilicon SoC uncore family, `HISI_PCIE_PMU` for the PCIe RCiEP PMU, and `HNS3_PMU` for HNS3 PMU support. Dependencies show the intended environments: `HISI_PMU` requires `ARM64 && ACPI`, PCIe PMU requires `PCI && ARM64`, and HNS3 allows `COMPILE_TEST`. Integration note: these symbols directly control which `.o` files are built in the sibling `Makefile`. Study note: the help text frames these as perf PMU providers, so userspace ABI stability is largely via perf sysfs naming and event tables, not via custom ioctl paths.
