# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/dp.c

Source group: `group-002742-bee3e9afc54f`
Grouped report: `Docs/researches/groups/group-002742-bee3e9afc54f_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/dp.c`
- Purpose: Wi-Fi 7 datapath object creation and the central interrupt/NAPI service routine dispatch for SRNG rings.
- Important symbols/config: `ath12k_wifi7_dp_service_srng()` services TX completions, RX error rings, WBM error rings, RX rings, monitor rings, REO status, and refill work according to `dp->hw_params->ring_mask`. `ath12k_wifi7_dp_arch_ops` wires Wi-Fi 7 implementations into generic DP ops. `ath12k_wifi7_dp_device_alloc()` initializes the `ath12k_dp` object and attaches ops/hal/hw_params.
- Dependencies: generic DP core, Wi-Fi 7 RX/TX/monitor helpers, NAPI, ring-mask metadata from `hw_params`, and common refill helpers.
- Integration role: this is the dispatch shim that lets the generic ath12k runtime call Wi-Fi 7-specific RX/TX/REO/monitor implementations via `dp->ops`.
- Risks: ring service order is fixed and budget is decremented across heterogeneous work; starvation is possible if one ring class consumes budget repeatedly. Several TODOs note unimplemented interrupt classes and pending export cleanup.
- Study notes: monitor ring processing fans out over radios and RXDMA instances using bitmasks; understanding `ring_mask` layout is key to reading the rest of the datapath.
