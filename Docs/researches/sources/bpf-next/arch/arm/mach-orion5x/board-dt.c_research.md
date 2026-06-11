# Research: sources/bpf-next/arch/arm/mach-orion5x/board-dt.c

Source group: `group-000707-f50fa82d7bd1`
Grouped report: `Docs/researches/groups/group-000707-f50fa82d7bd1_research.md`

## `sources/bpf-next/arch/arm/mach-orion5x/board-dt.c`
Purpose: generic Orion5x DT machine descriptor and init flow. Important symbols are `orion5x_auxdata_lookup`, `orion5x_dt_init()`, DT compat list, and `DT_MACHINE_START`; it sets up MBUS/windows, applies a 5281 D0 WFI workaround, calls optional per-board DT init helpers, then populates OF devices. Integration role: the modern DT entrypoint for Orion5x. Risks/study: still uses `of_dev_auxdata`, so platform-device naming compatibility remains significant.
