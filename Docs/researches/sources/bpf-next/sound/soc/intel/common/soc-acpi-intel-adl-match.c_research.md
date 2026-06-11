# Research: sources/bpf-next/sound/soc/intel/common/soc-acpi-intel-adl-match.c

Source group: `group-004362-6518db59c98f`
Grouped report: `Docs/researches/groups/group-004362-6518db59c98f_research.md`

## `sources/bpf-next/sound/soc/intel/common/soc-acpi-intel-adl-match.c`
Alder Lake machine-selection tables for both I2S and SoundWire: large collections of codec ID sets, endpoint descriptors, ADR device arrays, link compositions, and exported `snd_soc_acpi_intel_adl_machines[]` / `_sdw_machines[]`. Dependencies are `sound/soc-acpi*` and `ssp-common`; study the exported machine arrays and how repeated codec IDs rely on `machine_quirk`/`tplg_quirk_mask`, with risk concentrated in table ordering and correctness of aggregated endpoint/group metadata.
