# Research: sources/bpf-next/drivers/net/ethernet/seeq/Kconfig

Source group: `group-002635-538f91e4b750`
Grouped report: `Docs/researches/groups/group-002635-538f91e4b750_research.md`

## `sources/bpf-next/drivers/net/ethernet/seeq/Kconfig`
Purpose: Kconfig menu for SEEQ-family Ethernet drivers.

- Important symbols/config: `NET_VENDOR_SEEQ`, `ARM_ETHER3`, and `SGISEEQ`.
- Dependencies: `ARM_ETHER3` depends on `ARM && ARCH_ACORN`; `SGISEEQ` depends on `SGI_HAS_SEEQ`; vendor menu depends on `HAS_IOMEM`.
- Integration role: controls whether the Seeq drivers under this directory are offered and built.
- Risks/study notes: no tricky logic beyond architecture gating; the vendor symbol is only a menu gate and does not itself build code.
