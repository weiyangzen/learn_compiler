# Research: sources/bpf-next/sound/soc/intel/atom/sst/sst_acpi.c

Source group: `group-004357-02f13584ea08`
Grouped report: `Docs/researches/groups/group-004357-02f13584ea08_research.md`

## `sources/bpf-next/sound/soc/intel/atom/sst/sst_acpi.c`
- Purpose: ACPI enumeration frontend for SST/LPE devices on Baytrail/Cherrytrail-class systems. It selects machine data, maps resources, creates platform/machine devices, and initializes the SST core.
- Important symbols: static platform descriptors `byt_fwparse_info`, `byt_ipc_info`, `byt_*_res_info`, `byt_rvp_platform_data`, `chv_platform_data`; functions `sst_platform_get_resources()`, `sst_acpi_probe()`, `sst_acpi_remove()`.
- Dependencies: Relies on ACPI match tables, Intel DSP driver selection helpers, SoC/machine match tables, `sst_alloc_drv_context()`, `sst_context_init()`, and the external platform driver name `"sst-mfld-platform"`.
- Integration role: Converts ACPI-discovered resources into a populated `intel_sst_drv`, then instantiates the ASoC platform side and machine driver side as separate platform devices.
- Risks: Resource mapping is platform-quirk-heavy; special-case `"LPE0F28"` mutates the resource range in-place to emulate an expected monolithic LPE base; probe error paths after creating child platform devices do not visibly unregister them here.
- Study notes: This file explains how the legacy SST core gets paired with the atom platform driver in ACPI systems. The resource descriptor tables are the main hardware-specific content.
