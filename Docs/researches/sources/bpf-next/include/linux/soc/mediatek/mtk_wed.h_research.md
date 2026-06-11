# Research: sources/bpf-next/include/linux/soc/mediatek/mtk_wed.h

Source group: `group-003813-b8b924539ea2`
Grouped report: `Docs/researches/groups/group-003813-b8b924539ea2_research.md`

## `sources/bpf-next/include/linux/soc/mediatek/mtk_wed.h`
- Purpose: public interface for MediaTek WED/WO offload, DMA ring management, and WLAN integration.
- Important symbols: queue counts, WO command enum, packed `struct mtk_wed_bm_desc`, `struct mtk_wed_ring`, `struct mtk_wed_device`, `struct mtk_wed_ops`, and many active/disabled helper macros.
- Dependencies/integration: behind `CONFIG_NET_MEDIATEK_SOC_WED`; active attach path uses RCU to acquire `mtk_soc_wed_ops`. `mtk_wed_device` embeds both ring state and WLAN-driver-provided callbacks/config, covering PCIe/platform bus variants.
- Risks/study notes: many helpers are macros that assume `dev->ops` is valid after attach; ordering and lifetime around RCU/detach matter. `enum mtk_wed_bus_tye` appears misspelled in the type name, which is harmless but easy to propagate.
