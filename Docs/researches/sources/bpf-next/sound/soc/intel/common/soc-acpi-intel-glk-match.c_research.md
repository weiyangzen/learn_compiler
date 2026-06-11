# Research: sources/bpf-next/sound/soc/intel/common/soc-acpi-intel-glk-match.c

Source group: `group-004362-6518db59c98f`
Grouped report: `Docs/researches/groups/group-004362-6518db59c98f_research.md`

## `sources/bpf-next/sound/soc/intel/common/soc-acpi-intel-glk-match.c`
Gemini Lake I2S match table for ALC298, DA7219, RT5682, CS42L42, and ESSX8336-based systems, with codec-list quirks used to differentiate external amp population. The integration role is pure machine-driver/topology selection; risk comes from repeated IDs whose interpretation depends on `quirk_data` contents and table order.
