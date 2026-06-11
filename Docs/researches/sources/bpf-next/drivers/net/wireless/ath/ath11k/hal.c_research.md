# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/hal.c

Source group: `group-002732-67f8b37f42f5`
Grouped report: `Docs/researches/groups/group-002732-67f8b37f42f5_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/hal.c`
- Purpose: HAL SRNG/ring management layer. It defines ring capabilities, allocates shared head/tail-pointer memory, programs hardware ring registers, exposes ring access helpers, manages shadow-register support, and provides CE/link-descriptor helpers.
- Important symbols/configuration: `hw_srng_config_template[]` is the core ring-type capability table; `ath11k_hal_srng_setup()` instantiates a ring; `ath11k_hal_srng_access_begin()/end()` implement cached pointer sync plus memory barriers; `ath11k_hal_srng_shadow_config()` registers non-CE shadowed rings.
- Ring mechanics: source and destination rings are handled differently, including separate pointer ownership for LMAC vs non-LMAC rings. Access helpers such as `ath11k_hal_srng_src_get_next_entry()`, `ath11k_hal_srng_dst_get_next_entry()`, and `*_num_free()` are the low-level primitives heavily used by both `dp_rx.c` and `dp_tx.c`.
- Hardware init role: `ath11k_hal_srng_src_hw_init()` and `_dst_hw_init()` write MMIO register blocks for base addresses, sizes, MSI parameters, interrupt thresholds, and head/tail pointers. `ath11k_hal_setup_link_idle_list()` programs WBM idle-link scatter lists.
- Dependencies: DMA coherent allocation, HIF MMIO accessors, HAL descriptor structs/macros from `hal_tx.h` and `hal_desc.h`, kernel lockdep registration, and ath11k hardware parameter tables.
- Risks: barrier and cached-pointer correctness are critical; bugs here can corrupt every datapath. LMAC vs host-owned ring differences and optional shadow-register mode add branching complexity. The static config table is effectively ABI for ring sizes/layouts seen by later setup code.
- Study notes: start with `hw_srng_config_template[]`, then `ath11k_hal_srng_setup()`, then the access-begin/end helpers. Most datapath code assumes these semantics rather than rechecking hardware directly.
