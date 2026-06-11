# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_irq_handler.c

Source group: `group-001435-59ef1317a274`
Grouped report: `Docs/researches/groups/group-001435-59ef1317a274_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_irq_handler.c`
- Purpose: DP short-pulse HPD / RX IRQ handling, including link-loss detection, PSR/Replay error recovery, MST message deferral, and USB4 tunneling IRQ dispatch.
- Important symbols: `dp_read_hpd_rx_irq_data()` reads sink IRQ/DPCD status, with special handling for DP 1.4 ESI space; `dp_parse_link_loss_status()` inspects lane/alignment bits; `dp_handle_hpd_rx_irq()` is the top-level dispatcher; `dp_handle_link_loss()` retrains by toggling DPMS on affected pipes.
- Dependencies: DPCD helpers, training/capability helpers, eDP panel control, Replay helpers, link DPMS, DM helpers, and DPIA bandwidth-allocation IRQ handling.
- Integration role: bridges hardware IRQ state to DC actions such as automated-test handling, retraining, replay re-enable, downstream-port redetection, and USB4 bandwidth status acknowledgment.
- Risks/study notes: correctness depends on current `link->cur_link_settings`; deferred handling can leave “has_left_work”; DP 1.4 has a workaround to reread `DPCD 204h`; link-loss handling reuses DPMS sequencing rather than a dedicated fast retrain path.
