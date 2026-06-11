# Research: sources/bpf-next/drivers/thermal/intel/intel_soc_dts_iosf.c

Source group: `group-003364-264d8a86024b`
Grouped report: `Docs/researches/groups/group-003364-264d8a86024b_research.md`

## `sources/bpf-next/drivers/thermal/intel/intel_soc_dts_iosf.c`
Shared IOSF-based SoC DTS implementation for Intel SoCs: programs trips, reads temperatures from PMC sideband registers, registers `soc_dtsN` zones, and handles trip interrupts by clearing sticky bits and updating zones. Important symbols are `intel_soc_dts_iosf_init()/exit()`, `update_trip_temp()`, `intel_soc_dts_iosf_interrupt_handler()`, and `struct intel_soc_dts_sensors`; dependencies are IOSF MBI, Intel TCC (`intel_tcc_get_tjmax()`), and the thermal core, and a key risk is the restore path in `update_trip_temp()` where `store_te_out` is written back through the PTMC register path.
