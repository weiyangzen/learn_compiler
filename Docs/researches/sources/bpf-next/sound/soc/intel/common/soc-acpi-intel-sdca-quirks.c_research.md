# Research: sources/bpf-next/sound/soc/intel/common/soc-acpi-intel-sdca-quirks.c

Source group: `group-004362-6518db59c98f`
Grouped report: `Docs/researches/groups/group-004362-6518db59c98f_research.md`

## `sources/bpf-next/sound/soc/intel/common/soc-acpi-intel-sdca-quirks.c`
Single helper implementation for SDCA-based machine filtering: `snd_soc_acpi_intel_sdca_is_device_rt712_vb()` scans `sdw_intel_ctx->peripherals` and checks `SDCA_QUIRKS_RT712_VB`. Its integration role is nonstandard but important because some machine-table `machine_check` callbacks pass a SoundWire context instead of a `snd_soc_acpi_mach *`; risk is mostly API misuse by callers expecting the traditional callback argument type.
