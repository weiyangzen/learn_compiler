# Research: sources/bpf-next/drivers/platform/x86/uniwill/uniwill-wmi.h

Source group: `group-003093-2f61ca75fb9e`
Grouped report: `Docs/researches/groups/group-003093-2f61ca75fb9e_research.md`

## `sources/bpf-next/drivers/platform/x86/uniwill/uniwill-wmi.h`
- Purpose/integration: shared header for Uniwill WMI event codes and registration helpers.
- Key symbols/deps/risks: defines many `UNIWILL_OSD_*` numeric event IDs, including hotkeys, rfkill, DC adapter, battery alerts, fn lock, and keyboard illumination changes; exports notifier-registration and WMI driver init/exit prototypes. Study note: these codes are the logical link between `uniwill-wmi.c` and the `uniwill_keymap[]` / notifier switch in `uniwill-acpi.c`.
