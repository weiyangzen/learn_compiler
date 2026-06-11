# Research: sources/bpf-next/drivers/platform/x86/x86-android-tablets/asus.c

Source group: `group-003093-2f61ca75fb9e`
Grouped report: `Docs/researches/groups/group-003093-2f61ca75fb9e_research.md`

## `sources/bpf-next/drivers/platform/x86/x86-android-tablets/asus.c`
- Purpose/integration: Asus board-description file for ME176C and TF103C tablets, again supplying `x86_dev_info` records consumed by the shared core.
- Key symbols/deps: shared ME176C/TF103C data includes `intel-int3496` USB-ID support and `gpio-keys` lid switch software nodes; `asus_me176c_info` wires up charger, fuel gauge, compass, accelerometer, Goodix touchscreen, and a BCM serdev device; `asus_tf103c_info` is similar but uses Atmel touchscreen properties and a different battery setup. Mount matrices and battery software nodes are expressed via static `property_entry`/`software_node` tables.
- Risks/study notes: as with Acer, the fragile parts are ACPI adapter paths, GPIO indices, and IRQ-domain assumptions. The file is best read as declarative board metadata, not as driver logic.
