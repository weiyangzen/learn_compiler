# Research: sources/bpf-next/drivers/media/rc/igorplugusb.c

Source group: `group-002229-86663a9ba239`
Grouped report: `Docs/researches/groups/group-002229-86663a9ba239_research.md`

## `sources/bpf-next/drivers/media/rc/igorplugusb.c`
- Purpose: USB raw IR receiver driver for IgorPlug-USB firmware devices.
- Important symbols: control commands `SET_INFRABUFFER_EMPTY` / `GET_INFRACODE`, `igorplugusb_irdata`, control-URB callback, and polling timer.
- Dependencies: USB control transfers, rc-core raw receiver APIs, timer-driven re-request loop.
- Integration role: periodically asks the device for captured pulse/space buffers, converts 85 µs ticks into raw events, and feeds them to rc-core.
- Risks: device buffer holds only 36 pulses/spaces and may wrap; driver explicitly masks out several long protocols from `allowed_protocols`; timeout/polling cadence is fixed at 50 ms.
- Study notes: overflow handling uses `buf_in[2]` as a wrap offset and appends an artificial trailing space with `rc->timeout`.
