# Research: sources/bpf-next/drivers/media/rc/imon_raw.c

Source group: `group-002230-019f5abb7b89`
Grouped report: `Docs/researches/groups/group-002230-019f5abb7b89_research.md`

## `sources/bpf-next/drivers/media/rc/imon_raw.c`
- USB raw-IR driver for older “IR only” iMON hardware that delivers sampled pulse/space bitmaps rather than onboard-decoded scancodes.
- `imon_ir_data()` interprets the first 5 bytes as 40 time slices of 250 µs, flips pulse/space runs using `fls64()`, and marks idle when packet 10 arrives; `imon_ir_rx()` resubmits the interrupt URB.
- Integration is straightforward: allocate one raw rc-core device, one interrupt URB, and map the device to `RC_MAP_IMON_RSC`.
- Study note: unlike `imon.c`, this driver is intentionally narrow and delegates all protocol understanding to rc-core raw decoders.
