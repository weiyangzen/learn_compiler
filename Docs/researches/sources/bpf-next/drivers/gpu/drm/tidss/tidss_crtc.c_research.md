# Research: sources/bpf-next/drivers/gpu/drm/tidss/tidss_crtc.c

Source group: `group-001813-be19e32ecaef`
Grouped report: `Docs/researches/groups/group-001813-be19e32ecaef_research.md`

## `sources/bpf-next/drivers/gpu/drm/tidss/tidss_crtc.c`
- Purpose: TIDSS CRTC implementation handling atomic check/flush/enable/disable, vblank lifecycle, page-flip completion, IRQ callbacks, state duplication/reset, and CRTC creation.
- Important symbols: `tidss_crtc_finish_page_flip()` defers event completion until GO is no longer busy; IRQ entry points `tidss_crtc_vblank_irq()`, `tidss_crtc_framedone_irq()`, `tidss_crtc_error_irq()`; helper ops `tidss_crtc_atomic_check/flush/enable/disable`; factory `tidss_crtc_create()`.
- Dependencies: generic DRM atomic/vblank/color-management APIs plus TIDSS-local hardware abstractions `dispc_*`, `tidss_irq_*`, `tidss_runtime_get/put`, and plane helpers. The code assumes a DISPC videoport model with GO bits, framedone completion, and overlay layers.
- Integration role: translates DRM atomic state into DISPC programming order. `atomic_check` validates mode/bus limits; `atomic_flush` updates VP state and latches pending page-flip events; `atomic_enable/disable` sequence clocks, overlays, interrupts, and runtime PM; `tidss_crtc_position_planes()` maps normalized zpos to hardware layers.
- Risks: `atomic_enable()` returns early on clock failures after `tidss_runtime_get()` without obvious matching `tidss_runtime_put()`, which is a potential runtime-PM leak in visible code. Event handling depends on tight GO/vblank timing and lock discipline; bugs here can lose or duplicate flip events. `atomic_disable()` waits up to 500 ms for framedone and logs but continues on timeout.
- Study note: this file is the key bridge between DRM atomic semantics and TI videoport hardware behavior. The comments around GO-bit timing and forced layer disablement explain several hardware-specific race/workaround assumptions.
