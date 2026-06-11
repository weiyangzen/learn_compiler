# Research: sources/bpf-next/drivers/net/wireless/marvell/mwifiex/usb.h

Source group: `group-002831-380128bbb467`
Grouped report: `Docs/researches/groups/group-002831-380128bbb467_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/usb.h`
- Purpose: USB-specific constants, device IDs, firmware filenames, transport structs, and firmware helper protocol layouts.
- Important symbols/configuration: VID/PIDs for 8766/8797/8801/8997; boot states `USB8XXX_FW_DNLD/READY`; URB and port counts; firmware names; `urb_context`, `usb_tx_data_port`, `usb_card_rec`; firmware helper structs `fw_header`, `fw_sync_header`, `fw_data`.
- Dependencies: shared `mwifiex_adapter`, Linux USB, skb/URB/timer primitives.
- Integration role: ABI boundary between `usb.c` and the rest of the driver; defines the bus-private card/port state layout.
- Risks: transport sizing knobs here directly shape aggregation and buffer behavior. The 8997 firmware filename string is visibly unusual and should be cross-checked if firmware loading fails.
- Study notes: `usb_card_rec` is the key per-device state object; `usb_tx_data_port` is the key per-out-endpoint state object.
