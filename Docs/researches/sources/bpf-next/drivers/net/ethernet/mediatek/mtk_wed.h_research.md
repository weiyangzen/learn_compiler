# Research: sources/bpf-next/drivers/net/ethernet/mediatek/mtk_wed.h

Source group: `group-002547-a7ba5f5137ef`
Grouped report: `Docs/researches/groups/group-002547-a7ba5f5137ef_research.md`

## `sources/bpf-next/drivers/net/ethernet/mediatek/mtk_wed.h`
- Purpose: private WED header exposing hardware/runtime structs, lightweight MMIO helpers, version helpers, and build-time stubs when WED support is disabled.
- Important symbols/config: `mtk_wed_soc_data`, `mtk_wed_hw`, `mtk_wed_amsdu`, `mtk_wdma_info`; inline helpers `wed_r32/wed_w32`, `wdma_r32/wdma_w32`, WPDMA ring accessors, and version probes `mtk_wed_is_v{1,2,3}`.
- Dependencies: public SoC WED header `linux/soc/mediatek/mtk_wed.h`, debugfs, regmap, netdevice, and local register definitions from `mtk_wed_regs.h`.
- Integration role: internal boundary between `mtk_wed.c`, WED debugfs, and the Ethernet driver; also provides no-op fallbacks when `CONFIG_NET_MEDIATEK_SOC_WED` or `CONFIG_DEBUG_FS` is off.
- Risks/study notes: most helpers assume ring pointers or MMIO mappings are already valid, so call-site ordering matters; the build-time stubs intentionally erase functionality, which is useful for portability but easy to overlook when reading call sites.
