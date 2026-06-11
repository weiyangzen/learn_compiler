# Research: sources/bpf-next/drivers/net/ethernet/mediatek/mtk_wed_wo.h

Source group: `group-002548-3cf0ec5924ab`
Grouped report: `Docs/researches/groups/group-002548-3cf0ec5924ab_research.md`

## `sources/bpf-next/drivers/net/ethernet/mediatek/mtk_wed_wo.h`
- Purpose: shared WO protocol/header definitions, firmware trailer formats, queue structs, CCIF register definitions, and exported function prototypes.
- Important symbols/configuration: `struct mtk_wed_mcu_hdr`, `struct mtk_wed_fw_region`, `struct mtk_wed_fw_trailer`, `struct mtk_wed_wo_queue_desc`, `struct mtk_wed_wo`, firmware filenames, ring sizing (`MTK_WED_WO_RING_SIZE`, `MTK_WED_WO_CMD_LEN`), and CCIF interrupt/channel constants.
- Dependencies/integration: this header is the ABI boundary between `mtk_wed_mcu.c`, `mtk_wed_wo.c`, and the rest of the MediaTek WED stack.
- Risks/study notes: packed/endian-marked structs are firmware-facing and must stay layout-stable; `mtk_wed_mcu_check_msg()` only validates `version == 0` and exact packet length, so higher-level command/status validation happens elsewhere; fixed command length and ring size are part of the firmware contract.
