# Research: sources/bpf-next/drivers/platform/x86/x86-android-tablets/Makefile

Source group: `group-003093-2f61ca75fb9e`
Grouped report: `Docs/researches/groups/group-003093-2f61ca75fb9e_research.md`

## `sources/bpf-next/drivers/platform/x86/x86-android-tablets/Makefile`
- Purpose/integration: builds the tablet support stack from the common core plus vendor board tables, and separately builds `vexia_atla10_ec.o`.
- Key symbols/deps/risks: `x86-android-tablets-y := core.o dmi.o shared-psy-info.o acer.o asus.o lenovo.o other.o` shows the main composition; board files contribute `x86_dev_info` tables consumed by `core.c`.
