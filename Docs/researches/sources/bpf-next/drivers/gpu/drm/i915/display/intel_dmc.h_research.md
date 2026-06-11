# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_dmc.h

Source group: `group-001656-b56168827c29`
Grouped report: `Docs/researches/groups/group-001656-b56168827c29_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dmc.h`
- Purpose: public interface for DMC and pipe-DMC support used by the rest of the display driver.
- Important symbols: lifecycle entry points (`intel_dmc_init`, `intel_dmc_load_program`, `intel_dmc_suspend`, `intel_dmc_resume`, `intel_dmc_fini`), pipe control (`intel_dmc_enable_pipe`, `intel_dmc_disable_pipe`), event/config hooks, debugfs registration, snapshot helpers, and PIPEDMC helpers for IRQ and adaptive DCB.
- Dependencies: forward declares `intel_display`, `intel_crtc`, `intel_crtc_state`, `intel_dsb`, `drm_printer`, `enum pipe`, and `enum pipedmc_event_id`; implementation details stay in `intel_dmc.c`.
- Integration role: this header is the contract between display core code and DMC-specific implementation. It exposes both main firmware management and per-pipe control surfaces without leaking internal parser/state structs.
- Risks: there is a duplicate declaration of `intel_pipedmc_irq_handler()`. Harmless in C, but it is maintenance noise and hints the API surface may need cleanup.
- Study notes: this header is a good map of the implementation: startup/shutdown, program control, per-pipe event handling, then observability helpers.
