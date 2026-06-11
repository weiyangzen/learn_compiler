# Research: sources/bpf-next/drivers/pmdomain/mediatek/mt8195-pm-domains.h

Source group: `group-003096-a10fa23e869e`
Grouped report: `Docs/researches/groups/group-003096-a10fa23e869e_research.md`

## `sources/bpf-next/drivers/pmdomain/mediatek/mt8195-pm-domains.h`
Purpose: MT8195 domain catalog for the new Mediatek controller.

Important symbols/configuration: direct-control domains spanning PCIe, CSI, ethernet, ADSP/audio, GPU slices, VPP/VDO/WPE, video codec, image/camera blocks. Many entries use staged INFRA and VDNR protection rules.

Dependencies: `mt8195-power.h`, shared bus-protection/type/caps definitions.

Integration role: input data for `mtk-pm-domains.c`; especially rich in multimedia and GPU topology.

Risks/study notes: `SSUSB_PCIE_PHY` is both `ACTIVE_WAKEUP` and `ALWAYS_ON`, unlike neighboring PCIe blocks. `EPD_TX` name may deserve verification against platform documentation because similar platforms often use `EDP`.
