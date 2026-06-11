# Research: sources/bpf-next/drivers/hid/wacom_sys.c

Source group: `group-001872-3576bdbbf8a8`
Grouped report: `Docs/researches/groups/group-001872-3576bdbbf8a8_research.md`

## `sources/bpf-next/drivers/hid/wacom_sys.c`
Purpose: Wacom HID system-side driver logic: HID report I/O wrappers, descriptor parsing/quirks, device mode switching, input-device allocation/registration, LED/sysfs/battery/remote management, wireless reconfiguration, and driver probe/remove/resume hooks.

Important symbols/configuration: Key setup flow is `wacom_probe()` -> `hid_parse()` -> `wacom_parse_and_register()`. HID parsing uses `wacom_feature_mapping()`, `wacom_usage_mapping()`, `wacom_parse_hid()`, and `wacom_retrieve_hid_descriptor()` to populate `wacom_features` and patch broken descriptors. Runtime/device-mode control lives in `_wacom_query_tablet_data()`, `wacom_set_device_mode()`, and Bluetooth-specific `wacom_bt_query_tablet_data()`. Shared multi-interface state is managed through `wacom_hdev_data`, `wacom_add_shared_data()`, and sibling heuristics. Peripheral subsystems include LED control (`wacom_led_control`, sysfs attrs, LED classdev registration), batteries, remotes, and deferred workers (`wireless_work`, `remote_work`, `mode_change_work`).

Dependencies/integration: Deeply integrated with HID core (`hid_parse`, `hid_hw_start/stop/open/close`, raw report requests, raw events), input core, sysfs/devres, LED and power_supply frameworks, USB device topology for sibling/wireless handling, and Wacom protocol helpers declared in `wacom.h`/`wacom_wac.h`.

Risks: This file has dense lifecycle complexity: resources are grouped with devres but also manually released/rebuilt during wireless reconnects and mode changes. Sibling detection is heuristic, especially for `HID_GENERIC`, so cross-interface pairing can fail on unusual topologies. Raw-event pen-serial enforcement intentionally queues and replays events; ordering bugs there would affect proximity/tool identification. Several sysfs/control paths send HID feature/output reports and assume device-specific semantics, so vendor quirks are a major maintenance surface.

Study notes: For orientation, separate the file into four themes: descriptor parsing/quirks, registration/lifecycle, LED+battery+remote plumbing, and worker-driven reconfiguration. The most important control path is `wacom_parse_and_register()`, since most helpers exist to feed or support that one routine.
