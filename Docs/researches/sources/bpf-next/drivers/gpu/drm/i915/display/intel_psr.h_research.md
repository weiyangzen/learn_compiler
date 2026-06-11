# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_psr.h

Source group: `group-001666-11c7e6d62aa6`
Grouped report: `Docs/researches/groups/group-001666-11c7e6d62aa6_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_psr.h`
- Purpose: public interface for the PSR subsystem and the `CAN_PANEL_REPLAY()` capability macro.
- Important symbols/config: exports init (`intel_psr_init`, `intel_psr_init_dpcd`), config (`intel_psr_compute_config`, `_late`, guardband/latency helpers), runtime control (`pause`, `resume`, `disable`, `invalidate`, `flush`, idle waits), selective-fetch helpers, notifications for DC/vblank/pipe changes, and debugfs entry points.
- Dependencies and integration: included by other display components that need to query PSR capability, participate in atomic sequencing, or notify PSR about rendering/power/display events.
- Risks and study notes: the API surface is broad and stateful; most functions assume callers already have the correct atomic/locking context, so this header is best read alongside `intel_psr.c` call sites.
