# Research: sources/bpf-next/drivers/media/platform/ti/vpe/vpdma.h

Source group: `group-002223-6165a0a38da3`
Grouped report: `Docs/researches/groups/group-002223-6165a0a38da3_research.md`

## `sources/bpf-next/drivers/media/platform/ti/vpe/vpdma.h`
- Purpose: public interface for the VPDMA helper layer, exposing buffer/list structs, format enums, channel enums, descriptor helper prototypes, and the MMR-ADB header macro used by VIP/VPE.
- Important symbols/configuration: `struct vpdma_buf`, `struct vpdma_desc_list`, `struct vpdma_data`, `struct vpdma_data_format`; alignment/size rules (`VPDMA_DESC_ALIGN`, `VPDMA_STRIDE_ALIGN`, `VPDMA_MAX_STRIDE`); exported channel offsets used by VIP (`VIP_CHAN_*_OFFSET`).
- Dependencies/integration: callers use this header to allocate descriptor memory, emit config/data/control descriptors, manage hardware list slots, and set client attributes; the macro `VPDMA_SET_MMR_ADB_HDR` is the bridge from driver-local ADB structs to hardware payload layout.
- Risks/study notes: the interface is intentionally low-level and trusts callers with raw list numbers, raw channels, and buffer mapping state; many APIs assume exact descriptor sizing/alignment prepared by the caller, so misuse will fail late at runtime.
