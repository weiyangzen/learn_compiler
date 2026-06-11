# Research: sources/bpf-next/drivers/net/ethernet/huawei/hinic/Kconfig

Source group: `group-002468-6934cd746404`
Grouped report: `Docs/researches/groups/group-002468-6934cd746404_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic/Kconfig`
- Declares the `HINIC` driver option for Huawei Intelligent PCIe NICs.
- Important config details are `tristate`, dependency on `PCI_MSI && (X86 || ARM64)`, and `select NET_DEVLINK`.
- Integration role is to expose build-time enablement for the legacy HiNIC driver family.
- Risk/study note: platform support is intentionally narrow, and devlink is a hard-selected runtime dependency because firmware update/health reporting lives in this driver.
