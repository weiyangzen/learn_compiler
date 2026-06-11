# Research: sources/bpf-next/drivers/hid/hid-plantronics.c

Source group: `group-001864-fe1ccf4886d6`
Grouped report: `Docs/researches/groups/group-001864-fe1ccf4886d6_research.md`

## `sources/bpf-next/drivers/hid/hid-plantronics.c`
- Purpose: Plantronics headset/telephony HID mapper with duplicate-key suppression.
- Important symbols/config: `struct plt_drv_data` stores decoded device type plus double-key timing state. `plantronics_input_mapping()` distinguishes standard telephony/consumer usages from vendor pages `0xffa0`/`0xffa2`, mapping volume and mic-mute to Linux keys when appropriate. `PLT_DOUBLE_KEY_TIMEOUT` is 5ms.
- Dependencies/integration: uses `usage_table` to limit event callbacks to relevant usages, `probe` computes device type from top-level collections or PID, and `event` suppresses repeated presses seen within the timeout window.
- Risks/study notes: double-key filtering depends on `HZ`; if jiffy resolution is too coarse the feature is disabled. Mapping logic has multiple product-specific branches, especially for DA60 and BT300-family devices, so behavior is tightly tied to descriptor/application-page shape.
