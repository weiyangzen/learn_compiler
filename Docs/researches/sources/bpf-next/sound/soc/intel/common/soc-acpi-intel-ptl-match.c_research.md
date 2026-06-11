# Research: sources/bpf-next/sound/soc/intel/common/soc-acpi-intel-ptl-match.c

Source group: `group-004362-6518db59c98f`
Grouped report: `Docs/researches/groups/group-004362-6518db59c98f_research.md`

## `sources/bpf-next/sound/soc/intel/common/soc-acpi-intel-ptl-match.c`
Panther Lake machine-selection tables with an explicit header warning that SDW table order matters by superset/subset link-mask matching. It mixes I2S, SDCA-gated SDW entries, mockups, CS42L43/CS35L56 multi-amp layouts, and RT71x/RT1320 combinations; study `snd_soc_acpi_intel_ptl_sdw_machines[]` carefully, with risk centered on overlapping masks and a few unusual same-link multi-device compositions.
