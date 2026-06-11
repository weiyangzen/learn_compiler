# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu_nm.h

Source group: `group-001189-cb04468c7e98`
Grouped report: `Docs/researches/groups/group-001189-cb04468c7e98_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu_nm.h`
Purpose: descriptor/macros for N-M clocks with optional fractional/SDM behavior. Important symbols/config: `struct ccu_nm`, macros for plain, fractional, min/max-bounded, closest-rate, and SDM-backed definitions. Dependencies/integration: most PLL declarations in the SoC files use these macros rather than open-coding structs. Risks/study notes: feature bits are baked into the declaration macro, so rate-selection semantics can differ sharply between otherwise similar clock definitions.
