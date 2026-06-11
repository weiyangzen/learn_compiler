# Research: sources/bpf-next/drivers/hwtracing/ptt/Kconfig

Source group: `group-001905-7bff07b6628d`
Grouped report: `Docs/researches/groups/group-001905-7bff07b6628d_research.md`

## `sources/bpf-next/drivers/hwtracing/ptt/Kconfig`
- Kconfig entry for HiSilicon PCIe Tune and Trace support.
- Important configuration: `CONFIG_HISI_PTT` depends on `PCI`, DMA/IOMEM, `PERF_EVENTS`, and `ARM64` or 64-bit compile-test; builds module `hisi_ptt`.
- Integration role: enables the entire `drivers/hwtracing/ptt` subtree.
