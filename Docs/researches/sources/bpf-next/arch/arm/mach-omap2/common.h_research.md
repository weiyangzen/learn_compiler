# Research: sources/bpf-next/arch/arm/mach-omap2/common.h

Source group: `group-000702-bd5e370f3ccb`
Grouped report: `Docs/researches/groups/group-000702-bd5e370f3ccb_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/common.h`
Large common OMAP2+ platform header collecting PM init hooks, restart hooks, low-level CPU/cache helpers, DT/platform glue, and the `omap_test_timeout` busy-wait macro used by CM backends. Within this subset its main dependency role is exposing `omap_test_timeout`, global init prototypes, and conditional stubs that let architecture-specific code compile across many configs. Risk/study note: `omap_test_timeout` is a polling macro with `udelay(1)`, so all CM ready/idle waits here are synchronous microsecond spins rather than sleepable waits.
