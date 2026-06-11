# Research: sources/bpf-next/drivers/hid/hid-steam.c

Source group: `group-001866-4202dba8d694`
Grouped report: `Docs/researches/groups/group-001866-4202dba8d694_research.md`

## `sources/bpf-next/drivers/hid/hid-steam.c`
- Purpose: Valve Steam Controller / Steam Deck driver that manages native gamepad input, haptics, Deck sensors, battery, wireless connect state, and “lizard mode” mouse/keyboard emulation, while preserving hidraw users via a layered virtual HID device.
- Key pieces: `struct steam_device`; feature-report transport helpers `steam_send_report()/steam_recv_report()/steam_write_settings()`; lizard-mode control `steam_set_lizard_mode()`; registration/unregistration of input, sensor, and battery devices; virtual hidraw layer via `steam_client_ll_driver`; raw decoders for `ID_CONTROLLER_STATE`, `ID_CONTROLLER_WIRELESS`, `ID_CONTROLLER_STATUS`, and `ID_CONTROLLER_DECK_STATE`.
- Dependencies/integration: combines HID, input, FF, workqueues, RCU, power_supply, and a second synthetic `hid_device`; only interfaces with feature reports are treated as the “real” Valve interface, while emulated mouse/keyboard interfaces are left to hid-core.
- Risks/study notes: protocol handling is almost entirely undocumented constant/offset logic, so the large inline packet comments are the primary ABI map. The most non-obvious behavior is the interaction between `client_opened`, lizard mode, and temporary unregistration of the kernel input devices to avoid duplicate input with hidraw clients.
