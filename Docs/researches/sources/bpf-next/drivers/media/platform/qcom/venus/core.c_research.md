# Research: sources/bpf-next/drivers/media/platform/qcom/venus/core.c

Source group: `group-002199-6bdee3383b0b`
Grouped report: `Docs/researches/groups/group-002199-6bdee3383b0b_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/venus/core.c`
- Purpose: top-level platform driver for Venus: probe/remove/shutdown, runtime PM, firmware boot sequencing, fatal-error recovery, codec enumeration, and SoC resource-table registration.
- Important symbols: `venus_probe()`, `venus_remove()`, `venus_runtime_suspend()/resume()`, `venus_sys_error_handler()`, `venus_assign_register_offsets()`, `venus_enumerate_codecs()`, many `static const struct venus_resources ...` tables, and `venus_dt_match`.
- Dependencies/integration: orchestrates interconnects, IRQs, HFI creation, firmware init/boot, V4L2 device registration, OF dynamic child-node creation, and per-SoC resource data from `struct venus_resources`.
- Risks/study notes: this file is the driver’s control-plane hub; error recovery is substantial and resets the whole core after watchdog/system errors; SoC tables encode clock names, BW tables, firmware names, PM domains, and VPU/HFI versions, so they are critical for porting and for understanding feature gating.
