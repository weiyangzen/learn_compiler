# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_gmbus.c

Source group: `group-001661-27d773084ea1`
Grouped report: `Docs/researches/groups/group-001661-27d773084ea1_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_gmbus.c`
Full Intel GMBUS/I2C transport implementation with MMIO transfers, GPIO bit-banging fallback, per-platform pin maps, and HDCP AKSV output support. Important symbols: `struct intel_gmbus`, pin tables, GPIO helpers, `do_gmbus_xfer()`, chunked read/write paths, indexed transfers, `intel_gmbus_setup()`, and `intel_gmbus_force_bit()`. Dependencies/integration: uses runtime power, interrupt wakeups, display clock-gating WAs, Linux I2C core, and parent IRQ state; major risks are NAK/timeout recovery, burst-read quirks, per-platform valid-pin differences, and WA-driven GPIO mask-bit preservation on newer hardware.
