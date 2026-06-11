# Research: sources/bpf-next/drivers/platform/x86/dell/dell-wmi-privacy.c

Source group: `group-003083-45c2ee515341`
Grouped report: `Docs/researches/groups/group-003083-45c2ee515341_research.md`

## `sources/bpf-next/drivers/platform/x86/dell/dell-wmi-privacy.c`
Purpose: Dell hardware privacy event driver for microphone, camera shutter, and ePrivacy status, with both input reporting and a mic-mute LED/EC-ack bridge. Important symbols are `struct privacy_wmi_data`, `dell_privacy_process_event()`, sysfs attributes exposing supported/current privacy states, `get_current_status()`, and `dell_privacy_micmute_led_set()` which calls EC method `ECAK`. Dependencies are WMI, ACPI, sparse-keymap, LED classdev, and a global list used by other Dell drivers. Integration role: it is registered by `dell-wmi-base`, receives type-`0x0012` privacy events, and also exports helpers so the base driver can hand off matching events. Risks/study notes: event processing and exported helpers use the first entry from a global list; camera is modeled as a switch event, not a key; state strings assume bit meanings from the binary MOF and do not independently validate firmware semantics.
