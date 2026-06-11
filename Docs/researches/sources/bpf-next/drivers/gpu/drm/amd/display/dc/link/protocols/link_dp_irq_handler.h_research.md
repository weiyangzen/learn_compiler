# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_irq_handler.h

Source group: `group-001435-59ef1317a274`
Grouped report: `Docs/researches/groups/group-001435-59ef1317a274_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_irq_handler.h`
- Purpose: public API for DP RX IRQ parsing and handling.
- Important exports: lane-status parsing, IRQ-data readout, HPD policy gating, top-level HPD RX handler, and explicit link-loss handler.
- Dependencies: `link_service.h`.
- Integration role: used by external hotplug/event code to delegate DP-specific short-pulse semantics into this protocol layer.
- Risks/study notes: minimal API surface; most behavior is stateful on `dc_link` and current training state.
