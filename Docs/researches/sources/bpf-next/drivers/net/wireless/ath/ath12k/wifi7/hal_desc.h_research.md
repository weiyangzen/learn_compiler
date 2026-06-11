# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/hal_desc.h

Source group: `group-002743-6699caecb232`
Grouped report: `Docs/researches/groups/group-002743-6699caecb232_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/hal_desc.h`
- Purpose: descriptor/TLV schema for Wi-Fi 7 HAL. It enumerates TLV tags and defines packed wire layouts for RX, REO, TCL, CE, WBM, monitor, and queue-descriptor structures used in rings and status paths.
- Important symbols/configuration: `enum hal_tlv_tag` is the large hardware tag namespace. Core data-plane structs include `hal_reo_dest_ring`, `hal_reo_entrance_ring`, `hal_tcl_data_cmd`, `hal_ce_srng_{src,dest,dst_status}_desc`, `hal_wbm_release_ring`, `hal_rx_reo_queue`, and REO command/status structs. Bitfield macros next to each struct are the decode/encode contract.
- Dependencies: depends on `../core.h` for kernel types/macros and on shared buffer-address definitions. Many comments describe producer/consumer ownership, which is effectively the hardware ABI documentation embedded in source.
- Integration role: this header is the schema layer consumed by `hal.c`, `hal_rx.c`, and chip-specific RX-descriptor helpers. Entry sizes in SRNG config tables are mostly `sizeof(struct ...) >> 2` over these definitions.
- Risks: all structs are `__packed` and endian-annotated; any layout drift breaks DMA compatibility. The header mixes common descriptors and SoC-specific variants such as QCC2072 REO TLV32 status wrappers, so callers must pick the right layout. Several names mirror vendor spec quirks/typos, which makes grepping harder but also means renaming would be risky.
- Study notes: treat this as the hardware contract reference. When debugging ring contents, first identify the ring type, then find the matching struct here, then use the adjacent bitfield macros and comments.
