# Research: sources/bpf-next/drivers/hid/hid-elo.c

Source group: `group-001858-332f8dbfe26e`
Grouped report: `Docs/researches/groups/group-001858-332f8dbfe26e_research.md`

## `sources/bpf-next/drivers/hid/hid-elo.c`
- Purpose / integration: HID touchscreen driver for Elo USB 4000/4500 devices, with a firmware workaround that periodically sends SmartSet diagnostics to keep some broken units behaving.
- Important symbols / dependencies: `elo_input_configured()` remaps the device from mouse-style `BTN_LEFT` to touchscreen-style `BTN_TOUCH`; `elo_raw_event()` consumes `'T'` packets and forwards them to `elo_process_data()`; `elo_work()` and SmartSet helpers use USB vendor control transfers; depends on HID input, USB core, delayed work, and a global workqueue.
- Risks: the workaround is heuristic and keyed off `bcdDevice == 0x010d` plus sibling USB IDs; the delayed work requeues indefinitely until removal; unknown reports are only logged and passed through.
- Study notes: the pressure path is subtle: pressure is only populated when `data[1] & 0x80`, while touch press/release comes from separate status bits.
