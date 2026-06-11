# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_dpia_bw.c

Source group: `group-001435-59ef1317a274`
Grouped report: `Docs/researches/groups/group-001435-59ef1317a274_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_dpia_bw.c`
- Purpose: USB4 DPIA bandwidth-allocation control and validation.
- Important symbols: `link_dpia_enable_usb4_dp_bw_alloc_mode()` enables allocation mode and seeds state from DPCD; `link_dp_dpia_allocate_usb4_bandwidth_for_stream()` and `dpia_handle_usb4_bandwidth_allocation_for_link()` request bandwidth; `link_dp_dpia_handle_bw_alloc_status()` processes IRQ status bits; `link_dpia_validate_dp_tunnel_bandwidth()` aggregates per-router demand.
- Configuration/constants: `Kbps_TO_Gbps`, `MST_TIME_SLOT_COUNT`, and granularity mappings (`0.25/0.5/1 Gbps`) define all bandwidth rounding logic.
- Dependencies: DPCD helpers plus link capability fields populated by tunneling discovery; MST overhead logic depends on current link cap and encoding.
- Integration role: augments `link->dpia_bw_alloc_config`, influences reported link caps for DPIA, and provides the bandwidth validation path used before stream allocation across shared USB4 routers.
- Risks/study notes: arithmetic is intentionally rounded up to granularity, so requested vs allocated bandwidth can diverge; unplug path hard-resets state; aggregation assumes CM/router identity via `cm_id` and treats “remaining BW” as max across DPIAs on the same router.
