# Research: sources/bpf-next/sound/soc/intel/common/soc-acpi-intel-kbl-match.c

Source group: `group-004362-6518db59c98f`
Grouped report: `Docs/researches/groups/group-004362-6518db59c98f_research.md`

## `sources/bpf-next/sound/soc/intel/common/soc-acpi-intel-kbl-match.c`
Kaby Lake I2S machine table covering several external-amp combinations through duplicated IDs plus `machine_quirk` codec-list filters. Study `snd_soc_acpi_intel_kbl_machines[]`; the main risk is subtle first-match selection errors because many entries reuse the same ACPI ID but imply different topology files or machine drivers.
