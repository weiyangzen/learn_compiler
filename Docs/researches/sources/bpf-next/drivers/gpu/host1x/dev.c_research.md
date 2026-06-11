# Research: sources/bpf-next/drivers/gpu/host1x/dev.c

Source group: `group-001847-a78e5601f599`
Grouped report: `Docs/researches/groups/group-001847-a78e5601f599_research.md`

## `sources/bpf-next/drivers/gpu/host1x/dev.c`
This is the core platform driver: SoC match tables and `host1x_info` descriptors, IOMMU policy/attachment, register mapping, IRQ discovery, init ordering (clock, resets, cache, channels, contexts, syncpoints, interrupts, debug, bus registration, child population), runtime PM suspend/resume, and module init/exit. Key configuration is in the per-SoC `host1x_info` tables and SID/VM tables; dependencies span nearly every local subsystem plus Tegra reset/clock/OPP/DT infrastructure. Integration role is the root of the host1x controller and common policy layer over all hardware generations. Risks/study notes: IOMMU policy is nuanced and ABI-driven, suspend/resume behavior differs by SoC (`skip_reset_assert`, hypervisor/common regions), and virtualization tables are permissive by default (`0xff` access masks).
