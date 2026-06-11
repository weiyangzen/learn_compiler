# Research: sources/bpf-next/drivers/infiniband/hw/hns/Kconfig

Source group: `group-001987-379539306561`
Grouped report: `Docs/researches/groups/group-001987-379539306561_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hns/Kconfig`
Purpose: exposes the Hisilicon Hip08 RoCE driver as `CONFIG_INFINIBAND_HNS_HIP08`.

Important configuration: `tristate`, depends on `PCI && HNS3`, and on `ARM64` or `COMPILE_TEST && 64BIT`. Module name is documented as `hns-roce-hw-v2`.

Integration role: build-time gate for the entire `drivers/infiniband/hw/hns` driver.

Risks/study notes: very narrow platform enablement; support is tied to HNS3 Ethernet infrastructure and PCI-based RoCE engine assumptions.
