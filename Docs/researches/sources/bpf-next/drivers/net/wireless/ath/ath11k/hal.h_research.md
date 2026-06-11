# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/hal.h

Source group: `group-002733-c62f790a6ee1`
Grouped report: `Docs/researches/groups/group-002733-c62f790a6ee1_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/hal.h`
- **Purpose:** Central HAL contract for ath11k SRNG/ring management, REO command/status plumbing, descriptor sizing, and register layout. It is the main bridge between abstract ring types and hardware-specific register blocks exposed through `ab->hw_params.regs`.
- **Important symbols/config:** Large macro set for UMAC/CE/WBM/REO/TCL register offsets, ring pointer offsets, field masks, and sizing constants such as `HAL_LINK_DESC_SIZE`, `HAL_DSCP_TID_TBL_SIZE`, `HAL_SRNG_RING_ID_MAX`, `HAL_RX_MAX_BA_WINDOW`, and interrupt thresholds. Core enums are `hal_srng_ring_id`, `hal_ring_type`, `hal_reo_cmd_type`, `hal_reo_cmd_status`, `hal_rx_buf_return_buf_manager`, and `hal_pn_type`.
- **Key data structures:** `hal_srng_params` carries caller-supplied ring setup knobs; `hal_srng` stores runtime ring state including cached HW/SW pointers and direction-specific pointer state; `hal_srng_config` describes per-ring-class register geometry; `ath11k_hal_reo_cmd` and `hal_reo_status` are the software-side REO command/status abstractions; `ath11k_hal` is the owning HAL context with `srng_list`, shared pointer memory, and blocking-resource/shadow-register state.
- **Dependencies/integration:** Pulls in descriptor and RX layout headers via `hal_desc.h` and `rx_desc.h`; almost every address macro depends on `struct ath11k_base` hardware tables. Function declarations here are implemented across HAL source files and consumed by datapath, CE transport, and monitor paths.
- **Risks/study notes:** This file is heavily ABI-sensitive: bit masks, ring IDs, and register deltas must exactly match hardware. The split between generic ring types and hardware register tables is worth tracing first, especially `srng_list[]`, `srng_config`, `avail_blk_resource`, and shadow-register helpers because later code assumes these invariants rather than revalidating them.
