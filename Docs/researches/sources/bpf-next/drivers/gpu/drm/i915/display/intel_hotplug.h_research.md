# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_hotplug.h

Source group: `group-001663-1b37d7438444`
Grouped report: `Docs/researches/groups/group-001663-1b37d7438444_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_hotplug.h`
Purpose: public declarations for the hotplug core. Important API: poll control (`intel_hpd_poll_enable/disable/fini()`), IRQ entry (`intel_hpd_irq_handler()`), synthetic IRQ trigger (`intel_hpd_trigger_irq()`), lifecycle (`intel_hpd_init[_early]`, `intel_hpd_cancel_work()`), per-encoder blocking, debugfs registration, and detection-work enable/disable/scheduling. Integration role: this is the boundary consumed by display init, interrupt code, and encoder/connector code. Study note: the split between `intel_hpd_init_early()` and `intel_hpd_init()` mirrors worker setup vs hardware enable.
