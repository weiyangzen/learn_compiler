# Research: sources/bpf-next/include/soc/mediatek/smi.h

Source group: `group-003846-a6d6b1b550c9`
Grouped report: `Docs/researches/groups/group-003846-a6d6b1b550c9_research.md`

## `sources/bpf-next/include/soc/mediatek/smi.h`
Config-gated MediaTek SMI/IOMMU support header. Under `CONFIG_MTK_SMI` it defines ATF command IDs, the per-port enable macro `MTK_SMI_MMU_EN(port)`, and `struct mtk_smi_larb_iommu` with device pointer, MMU bitmask, and bank mapping array.

Integration role is communication/config data for SMI larb/IOMMU setup. Risks are config-dependent visibility and fixed-size `bank[32]` assumptions. Study note: this is a narrow support header rather than a full API surface.
