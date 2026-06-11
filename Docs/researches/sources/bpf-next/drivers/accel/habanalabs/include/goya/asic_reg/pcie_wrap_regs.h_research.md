# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/pcie_wrap_regs.h

Source group: `group-001010-e0392abb0b4a`
Grouped report: `Docs/researches/groups/group-001010-e0392abb0b4a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/pcie_wrap_regs.h`
- Auto-generated register offsets for `PCIE_WRAP`, the larger PCIe AXI/queue/doorbell wrapper around the endpoint.
- Important groups: PHY reset and outstanding-request controls; a large indirect AXI transaction interface (`IND_AW*`, `IND_W*`, `IND_AR*`, `IND_R*`, `BRESP`); miscellaneous TLP metadata for master/slave paths (`*_MISC_INFO*`); queue and doorbell programming (`MAX_QID`, DB base/mask, SQ pop/data, DB interrupts); MMU bypass and ASID settings for DMA and non-DMA traffic; protocol override registers (`CACHE_OVR`, `PROT_OVR`, `ARUSER/AWUSER`); drain/error/E2E control.
- Integration role: this looks like the central software-visible bridge between PCIe traffic and internal AXI fabrics. Risks are substantial because many override knobs can weaken normal translation/protection behavior, and the indirect AXI interface exposes many handshake-level details. Study notes: treat the file as several sub-blocks, especially indirect-access engine, queue/doorbell machinery, translation identity, and debug/error paths.
