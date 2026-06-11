# Research: sources/bpf-next/sound/soc/intel/catpt/device.c

Source group: `group-004362-6518db59c98f`
Grouped report: `Docs/researches/groups/group-004362-6518db59c98f_research.md`

## `sources/bpf-next/sound/soc/intel/catpt/device.c`
Platform-driver entrypoint for CATPT: ACPI probe/remove, system/runtime PM, IRQ registration, coherent Dx context allocation, board-device spawning, and LPT/WPT per-platform descriptors. It integrates the whole stack by sequencing `catpt_dsp_power_up()`, `catpt_dmac_probe()`, firmware boot, component registration, and `pm_runtime`; key risks are the intentionally non-failing system suspend path (`catpt_suspend()` always returns 0), hardcoded BAR offsets/firmware names in `lpt_desc`/`wpt_desc`, and tight dependence on child-driver/module lifetime checks via `try_module_get()`.
