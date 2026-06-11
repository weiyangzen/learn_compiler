# Research: sources/bpf-next/drivers/platform/x86/uniwill/uniwill-wmi.c

Source group: `group-003093-2f61ca75fb9e`
Grouped report: `Docs/researches/groups/group-003093-2f61ca75fb9e_research.md`

## `sources/bpf-next/drivers/platform/x86/uniwill/uniwill-wmi.c`
- Purpose/integration: separate WMI event listener that converts Uniwill WMI notifications into a blocking notifier chain consumed by `uniwill-acpi.c`.
- Key symbols/deps/risks: `UNIWILL_EVENT_GUID` is the event GUID; `devm_uniwill_wmi_register_notifier()` provides managed registration; `uniwill_wmi_notify()` accepts integer ACPI payloads and broadcasts the event value. Study note: the file explicitly distrusts the GUID’s uniqueness and therefore avoids using it for autoloading; the DMI-gated ACPI driver manually registers this WMI driver.
