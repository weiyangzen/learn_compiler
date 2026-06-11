# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu_mux.h

Source group: `group-001189-cb04468c7e98`
Grouped report: `Docs/researches/groups/group-001189-cb04468c7e98_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu_mux.h`
Purpose: mux descriptor types and declaration macros. Important symbols/config: fixed/variable predivider descriptors, `struct ccu_mux_internal`, `struct ccu_mux`, constructors for plain/data/HW muxes, and `struct ccu_mux_nb` for rate-change bypass notifications. Dependencies/integration: many other clock classes embed `ccu_mux_internal`; this header is the glue for parent-selection behavior across the framework. Risks/study notes: predivider metadata lives on the mux, not the divider/multiplier, so rate logic must always traverse mux helpers.
