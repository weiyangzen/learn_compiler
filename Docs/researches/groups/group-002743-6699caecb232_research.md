## `sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/hal.c`
- Purpose: Wi-Fi 7 HAL common implementation for ath12k. It selects per-chip `hal_ops`/register tables in `ath12k_wifi7_hal_init()`, programs SRNG rings, fills CE/WBM descriptors, sets up REO queue-LUT and cookie-conversion registers, and provides shared helpers reused by chip-specific ops tables.
- Important symbols/configuration: `ath12k_wifi7_hw_ver_map[]` binds `ab->hw_rev` to `hal_ops`, RX descriptor size, TCL→WBM RBM map, `hal_params`, and `ath12k_hw_regs`. Core ring bring-up lives in `ath12k_wifi7_hal_srng_dst_hw_init()` and `_src_hw_init()`. Shadow-register support is handled by `ath12k_wifi7_hal_srng_update_shadow_config()` plus `ath12k_wifi7_hal_set_umac_srng_ptr_addr()`. Cookie conversion is enabled in `ath12k_wifi7_hal_cc_config()`.
- Dependencies: relies on register/mask macros from `wifi7/hal.h`, descriptor layouts from `hal_desc.h`, SRNG state in `struct hal_srng`, MMIO accessors `ath12k_hif_read32/write32`, debug/warn helpers, and chip-specific ops/register tables from `hal_qcn9274.h`, `hal_wcn7850.h`, `hal_qcc2072.h`.
- Integration role: this is the common backend behind many `hal_ops` function pointers exposed by chip files. TX/RX datapath code can stay mostly chip-agnostic by calling `ab->hal.ops->...` while this file handles standard REO/TCL/CE/WBM programming patterns.
- Risks: `ath12k_wifi7_hal_init()` indexes `ath12k_wifi7_hw_ver_map[ab->hw_rev]` without a visible bounds/NULL check, so unsupported `hw_rev` depends on upstream validation. Register programming is highly order-sensitive; MSI, HP/TP shadowing, and head/tail initialization must match hardware expectations exactly. `ath12k_wifi7_hal_setup_link_idle_list()` has a non-obvious head/tail write sequence that is worth double-checking during bug hunts.
- Study notes: read this file top-down as “common HAL runtime,” then cross-reference each macro used here back into `wifi7/hal.h`, and finally inspect the per-SoC ops table to see which chips reuse these helpers unchanged.

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/hal.h`
- Purpose: Wi-Fi 7 HAL register/mask/header surface. It defines WCSS-relative register bases, ring offset macros, bitfields for TCL/REO/CE/WBM programming, REO status/result structs, and public prototypes for the common Wi-Fi 7 HAL helpers.
- Important symbols/configuration: `HAL_SHADOW_REG(x)` and related shadow-register constants drive HP/TP mirroring. The `HAL_TCL1_*`, `HAL_REO1_*`, `HAL_WBM_*`, and CE macros translate `struct ath12k_hw_regs` fields into chip-relative register addresses. REO command flag macros (`HAL_REO_CMD_FLG_*`, `HAL_REO_CMD_UPD*`) are the contract used by `hal_rx.c`.
- Dependencies: pulls in core ath12k HAL/core headers plus descriptor/TX/RX headers; many macros expect `hal->regs` to be populated from a chip-specific `ath12k_hw_regs`.
- Integration role: this is the compile-time ABI between the common HAL logic and the per-chip register tables. `hal.c`, `hal_rx.c`, and chip files all encode/decode MMIO fields through these macros rather than hardcoding offsets.
- Risks: exact bit definitions matter; a single bad `GENMASK` or offset corrupts hardware programming. The statement-expression offset macros use GNU C extensions (`typeof`, `({ ... })`), so this header assumes kernel toolchain semantics. Optional register fields are only safe if callers know whether a given SoC actually defines them.
- Study notes: when tracing a hardware write, start with the helper in `hal.c`/`hal_rx.c`, then resolve the macro here, then resolve the underlying `ath12k_hw_regs` field in the chip file.

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/hal_desc.h`
- Purpose: descriptor/TLV schema for Wi-Fi 7 HAL. It enumerates TLV tags and defines packed wire layouts for RX, REO, TCL, CE, WBM, monitor, and queue-descriptor structures used in rings and status paths.
- Important symbols/configuration: `enum hal_tlv_tag` is the large hardware tag namespace. Core data-plane structs include `hal_reo_dest_ring`, `hal_reo_entrance_ring`, `hal_tcl_data_cmd`, `hal_ce_srng_{src,dest,dst_status}_desc`, `hal_wbm_release_ring`, `hal_rx_reo_queue`, and REO command/status structs. Bitfield macros next to each struct are the decode/encode contract.
- Dependencies: depends on `../core.h` for kernel types/macros and on shared buffer-address definitions. Many comments describe producer/consumer ownership, which is effectively the hardware ABI documentation embedded in source.
- Integration role: this header is the schema layer consumed by `hal.c`, `hal_rx.c`, and chip-specific RX-descriptor helpers. Entry sizes in SRNG config tables are mostly `sizeof(struct ...) >> 2` over these definitions.
- Risks: all structs are `__packed` and endian-annotated; any layout drift breaks DMA compatibility. The header mixes common descriptors and SoC-specific variants such as QCC2072 REO TLV32 status wrappers, so callers must pick the right layout. Several names mirror vendor spec quirks/typos, which makes grepping harder but also means renaming would be risky.
- Study notes: treat this as the hardware contract reference. When debugging ring contents, first identify the ring type, then find the matching struct here, then use the adjacent bitfield macros and comments.

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/hal_qcc2072.c`
- Purpose: QCC2072-specific HAL backend. It supplies the `qcc2072_regs` table, RX-descriptor accessors for the QCC2072 layout, REO TLV32 quirks, and the final `hal_qcc2072_ops` dispatch table.
- Important symbols/configuration: `qcc2072_regs` is the SoC MMIO map. `ath12k_hal_srng_create_config_qcc2072()` inherits WCN7850 SRNG config then patches REO command/status entry sizes to use `hal_reo_get_queue_stats_qcc2072` and `..._status_qcc2072`. `ath12k_hal_reo_status_dec_tlv_hdr_qcc2072()` skips the extra `tlv32_padding`.
- Dependencies: includes `hal_qcc2072.h` and reuses much of the WCN7850 configuration path via `ath12k_hal_srng_create_config_wcn7850()`. Descriptor decoding depends on RX field macros/types defined elsewhere.
- Integration role: this file adapts the generic Wi-Fi 7 helpers to a chip whose RX descriptor layout and REO status TLV format differ from QCN9274. The ops table mostly points back to common `ath12k_wifi7_hal_*` functions once the chip-specific layout details are handled.
- Risks: `ath12k_hal_rx_desc_get_msdu_src_link_qcc2072()` returns constant `0`, which looks like a stub or a “not available on this chip” choice; consumers must tolerate that. `qcc2072_regs` explicitly marks some REO LUT registers undefined, so any feature path that assumes those addresses exist must be gated elsewhere. RX descriptor field extraction is verbose and repetitive; layout mismatches would silently corrupt parsed metadata.
- Study notes: compare this file against `hal_qcn9274.c` to isolate what is truly chip-specific: register map, RX descriptor shape, and TLV32-vs-TLV64 REO command/status handling.

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/hal_qcc2072.h`
- Purpose: small declaration header for the QCC2072 HAL backend.
- Important symbols/configuration: exports `qcc2072_regs`, `hal_qcc2072_ops`, and two RX-descriptor offset helpers.
- Dependencies: includes the generic `../hal.h` and local `wifi7/hal.h`.
- Integration role: lets the common HAL initializer in `hal.c` bind `ATH12K_HW_QCC2072_HW10` to the QCC2072 ops/register table.
- Risks: unlike the other local headers shown, this file has no include guard, so it relies on declarations being idempotent.
- Study notes: there is no logic here; use it as an index to jump into `hal_qcc2072.c`.

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/hal_qcn9274.c`
- Purpose: QCN9274/IPQ5332/IPQ5424-specific HAL backend. It defines the base SRNG configuration template, multiple `ath12k_hw_regs` tables, RX-descriptor helpers for the compact QCN9274 format, chip HAL parameters, and the `hal_qcn9274_ops` dispatch table.
- Important symbols/configuration: `hw_srng_config_template[]` is the core ring taxonomy for this backend. `ath12k_hal_srng_create_config_qcn9274()` fills in actual register base/stride values using `hal->regs`. Register tables `qcn9274_v1_regs`, `qcn9274_v2_regs`, `ipq5332_regs`, and `ipq5424_regs` encode SoC revisions. `ath12k_hw_hal_params_qcn9274` and `_ipq5332` carry RX buffer RBM and WBM cookie-conversion enable bits.
- Dependencies: depends on descriptor layouts from `hal_desc.h`, local macros from `wifi7/hal.h`, and shared helper logic in `hal.c`/`hal_rx.c`. The ops table stitches those common helpers to the QCN9274-specific RX descriptor accessors and TLV64 REO format.
- Integration role: this is the main Wi-Fi 7 backend for QCN9274-class hardware and also for the IPQ53xx/IPQ54xx variants in this subset. It provides both the runtime ops and the static register metadata needed by the common code.
- Risks: some ring categories in `hw_srng_config_template` are placeholders or host-inaccessible by comment, so “unsupported/zeroed by design” must not be mistaken for missing implementation. The SoC register tables do not all populate the same fields; feature code must know which registers are optional. RX descriptor parsing is duplicated across many helpers, which increases maintenance cost when hardware layouts evolve.
- Study notes: the best entry points are `hw_srng_config_template[]`, then `ath12k_hal_srng_create_config_qcn9274()`, then `hal_qcn9274_ops`. After that, compare the register tables to see what changed across QCN9274 v1/v2 and IPQ variants.

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/hal_qcn9274.h`
- Purpose: declaration header for the QCN9274-family backend.
- Important symbols/configuration: exports ops, register tables for QCN9274/IPQ variants, the TCL→WBM RBM map, HAL parameter structs, and the RX-descriptor helper prototypes.
- Dependencies: includes Linux 802.11/ethernet headers plus generic/local HAL headers because the exported helpers operate on `struct ieee80211_hdr`, `struct hal_rx_desc`, and shared HAL types.
- Integration role: binds the large implementation in `hal_qcn9274.c` into the rest of ath12k, especially `hal.c`’s hardware-version map.
- Risks: this header exposes many chip-specific helpers directly, so callers can become tightly coupled to the QCN9274 compact descriptor format instead of staying behind `hal_ops`.
- Study notes: use it as a symbol map; nearly every exported function corresponds to a small decode helper in `hal_qcn9274.c`.

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/hal_rx.c`
- Purpose: Wi-Fi 7 HAL RX/REO shared logic. It builds REO commands, parses WBM/REO error descriptors, manages RX buffer address encoding/decoding, extracts MSDU lists, decodes REO status responses, and computes/initializes REO queue descriptors.
- Important symbols/configuration: REO command encoders are `ath12k_wifi7_hal_reo_cmd_queue_stats()`, `_flush_cache()`, and `_update_rx_queue()`, called by `ath12k_wifi7_hal_reo_cmd_send()`. Buffer-address helpers are `ath12k_wifi7_hal_rx_buf_addr_info_{set,get}()`. Queue sizing/setup lives in `ath12k_wifi7_hal_reo_qdesc_size()` and `_reo_qdesc_setup()`. Command-ring prefill differs for TLV64 vs TLV32 in `ath12k_wifi7_hal_reo_init_cmd_ring_tlv64()` and `_tlv32()`.
- Dependencies: uses `hal_desc.h` schemas, public macros from `wifi7/hal.h`, HIF MMIO helpers, and `hal->ops->reo_cmd_enc_tlv_hdr` so the same code can emit either 32-bit or 64-bit TLV wrappers depending on chip.
- Integration role: this is the REO-control/RX-descriptor utility layer shared by multiple Wi-Fi 7 chips. Datapath code can request REO queue stats, flush cache, or create REO queue descriptors without knowing the exact on-ring packing.
- Risks: the update-RX-queue encoder maps many flag bits manually; this is brittle, and the visible code does not propagate `HAL_REO_CMD_UPD0_PN_ERR` into `desc->info0`. `ath12k_wifi7_hal_reo_flush_timeout_list_status()` extracts `fwd_buf_cnt` from `desc->info0` while the mask name indicates `INFO1`, which is a likely bug. Resource bookkeeping around `avail_blk_resource`/`current_blk_index` is subtle and tied to paired flush/unblock status handling.
- Study notes: read this file in three passes: REO command construction, RX/WBM descriptor parsing, then REO queue descriptor allocation/setup. It is the control-plane counterpart to the more MMIO-focused `hal.c`.
