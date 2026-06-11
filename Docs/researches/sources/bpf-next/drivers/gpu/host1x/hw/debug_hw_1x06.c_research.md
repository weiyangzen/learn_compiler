# Research: sources/bpf-next/drivers/gpu/host1x/hw/debug_hw_1x06.c

Source group: `group-001847-a78e5601f599`
Grouped report: `Docs/researches/groups/group-001847-a78e5601f599_research.md`

## `sources/bpf-next/drivers/gpu/host1x/hw/debug_hw_1x06.c`
Implements debug register dumps for Tegra186+ generations: 64-bit DMA pointers, CMDP state, hypervisor-based CMDFIFO peek, and placeholder MLOCK reporting. Dependencies are VM and hypervisor register headers. Integration role: modern debug backend for `host1x_debug_ops`. Study note: `host1x_debug_show_mlocks()` is intentionally unimplemented here, so debug parity with older SoCs is incomplete.
