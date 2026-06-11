# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/hal_rx.c

Source group: `group-002743-6699caecb232`
Grouped report: `Docs/researches/groups/group-002743-6699caecb232_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/hal_rx.c`
- Purpose: Wi-Fi 7 HAL RX/REO shared logic. It builds REO commands, parses WBM/REO error descriptors, manages RX buffer address encoding/decoding, extracts MSDU lists, decodes REO status responses, and computes/initializes REO queue descriptors.
- Important symbols/configuration: REO command encoders are `ath12k_wifi7_hal_reo_cmd_queue_stats()`, `_flush_cache()`, and `_update_rx_queue()`, called by `ath12k_wifi7_hal_reo_cmd_send()`. Buffer-address helpers are `ath12k_wifi7_hal_rx_buf_addr_info_{set,get}()`. Queue sizing/setup lives in `ath12k_wifi7_hal_reo_qdesc_size()` and `_reo_qdesc_setup()`. Command-ring prefill differs for TLV64 vs TLV32 in `ath12k_wifi7_hal_reo_init_cmd_ring_tlv64()` and `_tlv32()`.
- Dependencies: uses `hal_desc.h` schemas, public macros from `wifi7/hal.h`, HIF MMIO helpers, and `hal->ops->reo_cmd_enc_tlv_hdr` so the same code can emit either 32-bit or 64-bit TLV wrappers depending on chip.
- Integration role: this is the REO-control/RX-descriptor utility layer shared by multiple Wi-Fi 7 chips. Datapath code can request REO queue stats, flush cache, or create REO queue descriptors without knowing the exact on-ring packing.
- Risks: the update-RX-queue encoder maps many flag bits manually; this is brittle, and the visible code does not propagate `HAL_REO_CMD_UPD0_PN_ERR` into `desc->info0`. `ath12k_wifi7_hal_reo_flush_timeout_list_status()` extracts `fwd_buf_cnt` from `desc->info0` while the mask name indicates `INFO1`, which is a likely bug. Resource bookkeeping around `avail_blk_resource`/`current_blk_index` is subtle and tied to paired flush/unblock status handling.
- Study notes: read this file in three passes: REO command construction, RX/WBM descriptor parsing, then REO queue descriptor allocation/setup. It is the control-plane counterpart to the more MMIO-focused `hal.c`.
