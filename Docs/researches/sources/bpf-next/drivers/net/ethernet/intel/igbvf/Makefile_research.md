# Research: sources/bpf-next/drivers/net/ethernet/intel/igbvf/Makefile

Source group: `group-002515-f4fa8c11772b`
Grouped report: `Docs/researches/groups/group-002515-f4fa8c11772b_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/igbvf/Makefile`
- Purpose: kernel build manifest for the virtual-function `igbvf` driver.
- Important symbols/config: `obj-$(CONFIG_IGBVF) += igbvf.o` gates the module on Kconfig; `igbvf-y := vf.o mbx.o ethtool.o netdev.o` defines the linked translation units.
- Dependencies/integration role: this is the composition point for the VF driver; no optional objects are listed here, so the feature surface is fixed to those four source files.
- Risks/study notes: build ordering is straightforward; any ABI-visible VF change must land in one of these four objects or shared headers.
