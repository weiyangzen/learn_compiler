# Research: sources/bpf-next/drivers/platform/x86/x86-android-tablets/dmi.c

Source group: `group-003093-2f61ca75fb9e`
Grouped report: `Docs/researches/groups/group-003093-2f61ca75fb9e_research.md`

## `sources/bpf-next/drivers/platform/x86/x86-android-tablets/dmi.c`
- Purpose/integration: DMI dispatch table for the Android-tablet subsystem. It maps specific vendor/product/BIOS signatures to the `x86_dev_info` descriptors defined in board files.
- Key symbols/deps/risks: `x86_android_tablet_ids[]` covers Acer, Asus, Chuwi, Lenovo, Medion, Nextbook, Vexia, Xiaomi, and others; matches mix exact and partial DMI predicates depending on how generic firmware strings are. Study note: this is the primary device-selection boundary, so match specificity and ordering matter when firmware strings are reused across models.
