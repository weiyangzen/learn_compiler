# Research: sources/bpf-next/drivers/infiniband/hw/efa/Kconfig

Source group: `group-001977-ccdb3bc62532`
Grouped report: `Docs/researches/groups/group-001977-ccdb3bc62532_research.md`

## `sources/bpf-next/drivers/infiniband/hw/efa/Kconfig`
- Purpose: build-time toggle for the Amazon EFA RDMA driver.
- Key symbols/configuration: `config INFINIBAND_EFA`; depends on `PCI_MSI`, `64BIT`, `!CPU_BIG_ENDIAN`, and `INFINIBAND_USER_ACCESS`; module name is `efa`.
- Dependencies/integration: gates compilation of the `drivers/infiniband/hw/efa` subtree and encodes platform assumptions directly in Kconfig.
- Risks/study notes: EFA is explicitly disabled on big-endian and non-64-bit builds here, which matches the MMIO/DMA-heavy ABI visible in the headers.
