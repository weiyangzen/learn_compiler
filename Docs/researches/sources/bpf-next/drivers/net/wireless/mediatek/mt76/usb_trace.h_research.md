# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/usb_trace.h

Source group: `group-002845-370e5928cbd5`
Grouped report: `Docs/researches/groups/group-002845-370e5928cbd5_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/usb_trace.h`
- Purpose: USB-specific tracepoint schema for control-register accesses and URB submission/completion visibility.
- Important symbols/integration: `usb_reg_rr`, `usb_reg_wr`, `submit_urb`, and `rx_urb`; depends on `struct urb` and `struct mt76_dev`. Risks/study notes: useful for diagnosing transport-level stalls and short transfers.
