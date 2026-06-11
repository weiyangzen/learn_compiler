# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_irq.c

Source group: `group-001653-4f6df4e31c63`
Grouped report: `Docs/researches/groups/group-001653-4f6df4e31c63_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_irq.c`
- Purpose: generation-specific display interrupt reset/init/ack/dispatch code, plus vblank enable/disable helpers and limited IRQ snapshot/debug support.
- Important symbols/configuration: low-level helpers `irq_reset()`, `irq_init()`, `error_reset()`, `error_init()`; many handlers split by platform family (`i9xx`, `ilk`, `ivb`, `gen8`, `gen11`, `vlv`, `bdw`, `mtp/icp`); pipe-fault handler tables mapping fault bits to plane IDs; PSR/CRC/flip-done/vblank/hotplug/GMBUS/AUX/PMDemand handling; power-well post-enable/pre-disable hooks.
- Dependencies: DRM vblank/print, many register headers, runtime PM wrappers, hotplug IRQ helpers, PSR, DSB, parent IRQ layer, FIFO underrun, GMBUS, opregion, pmdemand, plane/CRTC helpers.
- Integration role: this is the display-side IRQ engine. It owns mask caching, HW ack ordering, event fanout into subsystem handlers, and generation quirks such as DSI TE as vblank or fused interrupt blocks behind power wells.
- Risks: register ack ordering is critical and generation-specific; cached IMR state must match hardware; many paths assume interrupts only change under `display->irq.lock`; “master control interrupt lied” messages show defensive handling for races/back-queue behavior.
- Study notes: use the file by generation. Start with the common helpers and postinstall/reset functions, then read the handler path for the target platform family.
