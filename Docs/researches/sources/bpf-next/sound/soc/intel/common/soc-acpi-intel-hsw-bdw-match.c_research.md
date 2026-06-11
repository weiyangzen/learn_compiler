# Research: sources/bpf-next/sound/soc/intel/common/soc-acpi-intel-hsw-bdw-match.c

Source group: `group-004362-6518db59c98f`
Grouped report: `Docs/researches/groups/group-004362-6518db59c98f_research.md`

## `sources/bpf-next/sound/soc/intel/common/soc-acpi-intel-hsw-bdw-match.c`
Haswell/Broadwell machine table with four static ACPI-ID-to-driver mappings, including the same codecs referenced by the CATPT-specific driver. There are no quirks or SDW paths here, so risk is simply missed coverage if SSDT IDs diverge.
