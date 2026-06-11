# Research: sources/bpf-next/drivers/media/platform/arm/mali-c55/mali-c55-resizer.c

Source group: `group-002181-d1225ccabe87`
Grouped report: `Docs/researches/groups/group-002181-d1225ccabe87_research.md`

## `sources/bpf-next/drivers/media/platform/arm/mali-c55/mali-c55-resizer.c`
Implements the resizer subdevices, including routing between regular and bypass inputs, crop/compose negotiation, scaler coefficient programming, bank selection, and runtime programming of crop/scaler registers. Important symbols are the large horizontal/vertical filter coefficient tables, `mali_c55_rsz_program()`, `mali_c55_rsz_get_active_sink()`, `mali_c55_rsz_set_routing()`, and the set_fmt/selection handlers. It depends on the ISP format table, capture-device register helpers, media routing APIs, and hardware capability bits for optional FR/DS scaler support. Risks/study notes: FR bypass downshifts 20-bit raw to 16-bit output, active-route changes are blocked while streaming, and the code uses both stateful selection propagation and direct runtime programming, so route/crop/compose interactions are the key area to trace.
