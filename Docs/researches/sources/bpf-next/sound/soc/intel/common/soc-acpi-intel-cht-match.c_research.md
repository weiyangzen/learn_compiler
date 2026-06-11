# Research: sources/bpf-next/sound/soc/intel/common/soc-acpi-intel-cht-match.c

Source group: `group-004362-6518db59c98f`
Grouped report: `Docs/researches/groups/group-004362-6518db59c98f_research.md`

## `sources/bpf-next/sound/soc/intel/common/soc-acpi-intel-cht-match.c`
Cherry Trail/Braswell selector tables with several special cases: Surface 3 remap, bogus ESSX8316 suppression, and Lenovo Yoga Tab 3 Pro codec-missing workaround. Important symbols are the DMI tables and `cht_quirk()`, `cht_ess8316_quirk()`, `lenovo_yt3_x90_quirk()`; risk is that broad wildcard ACPI IDs depend on these callbacks to skip or redirect entries correctly.
