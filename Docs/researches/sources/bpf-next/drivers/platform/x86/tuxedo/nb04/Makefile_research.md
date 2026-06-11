# Research: sources/bpf-next/drivers/platform/x86/tuxedo/nb04/Makefile

Source group: `group-003093-2f61ca75fb9e`
Grouped report: `Docs/researches/groups/group-003093-2f61ca75fb9e_research.md`

## `sources/bpf-next/drivers/platform/x86/tuxedo/nb04/Makefile`
- Purpose/integration: builds the NB04 module from `wmi_ab.o` and `wmi_util.o`.
- Key symbols/deps/risks: `obj-$(CONFIG_TUXEDO_NB04_WMI_AB) += tuxedo_nb04_wmi_ab.o`; the split shows `wmi_ab.c` owns policy/HID emulation while `wmi_util.c` owns reusable WMI transport helpers.
