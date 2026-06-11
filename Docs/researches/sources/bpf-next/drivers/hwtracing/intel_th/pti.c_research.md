# Research: sources/bpf-next/drivers/hwtracing/intel_th/pti.c

Source group: `group-001905-7bff07b6628d`
Grouped report: `Docs/researches/groups/group-001905-7bff07b6628d_research.md`

## `sources/bpf-next/drivers/hwtracing/intel_th/pti.c`
- PTI/LPP output driver exposing sysfs controls for output width, freerunning clock, divider, and LPP destination selection, then programming `PTI_CTL` on activation.
- Important symbols: `struct pti_device`, `pti_mode[]`, `pti_width_mode()`, `intel_th_pti_activate()/deactivate()`, shared probe for both `"pti"` and `"lpp"` drivers.
- Dependencies/integration: binds to core-created `pti`/`lpp` outputs; uses `intel_th_trace_enable/disable()` for switch-side control and `pti.h` register/bit definitions.
- Risks/study notes: `clock_divider_store()` stores the raw divisor into `clkdiv` even though `clock_divider_show()` interprets it as a shift count, so behavior merits validation; LPP-specific destination handling is conditional on hardware-present bits latched at probe.
