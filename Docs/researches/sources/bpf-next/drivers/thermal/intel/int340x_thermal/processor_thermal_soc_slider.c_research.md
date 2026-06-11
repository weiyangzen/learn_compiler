# Research: sources/bpf-next/drivers/thermal/intel/int340x_thermal/processor_thermal_soc_slider.c

Source group: `group-003364-264d8a86024b`
Grouped report: `Docs/researches/groups/group-003364-264d8a86024b_research.md`

## `sources/bpf-next/drivers/thermal/intel/int340x_thermal/processor_thermal_soc_slider.c`
Implements a platform-profile-backed “SoC Power Slider” by reading/writing MMIO register `0x5B38`, mapping platform profiles to firmware slider values and optional offset behavior. Important symbols are `slider_values[]`, `slider_balance`/`slider_offset` module params, `set_soc_power_profile()`, and `devm_platform_profile_register()`; study the balance-param flow and suspend path because `slider_def_balance_get()` reports `slider_values[]` while the setter updates `slider_balanced_param`, and suspend state is kept in one module-global `soc_slider_save`.
