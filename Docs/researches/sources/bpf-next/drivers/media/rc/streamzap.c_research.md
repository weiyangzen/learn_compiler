# Research: sources/bpf-next/drivers/media/rc/streamzap.c

Source group: `group-002233-ed6df311584e`
Grouped report: `Docs/researches/groups/group-002233-ed6df311584e_research.md`

## `sources/bpf-next/drivers/media/rc/streamzap.c`
- Purpose: USB interrupt-endpoint raw IR receiver for Streamzap remotes with nibble/byte-level decoding into pulse/space timings.
- Important symbols: Streamzap encoding constants (`SZ_PULSE_MASK`, `SZ_SPACE_MASK`, `SZ_TIMEOUT`, `SZ_RESOLUTION`), decoder states (`PulseSpace`, `FullPulse`, `FullSpace`, `IgnorePulse`), and `struct streamzap_ir`.
- Decode model: `sz_process_ir_data()` walks bytes from the URB buffer and interprets half-byte or full-byte pulse/space durations depending on decoder state; `SZ_TIMEOUT` becomes a space of `rdev->timeout`.
- Integration role: `streamzap_init_rc_dev()` allocates an `RC_DRIVER_IR_RAW` device with `RC_MAP_STREAMZAP`; probe validates a single interrupt IN endpoint, allocates coherent USB buffer/URB, sets timeout to `SZ_TIMEOUT * SZ_RESOLUTION`, and starts URB resubmission in `streamzap_callback()`.
- Dependencies: USB interrupt URBs, coherent buffers, and `rc-core` raw filter/store/handle APIs.
- Risks: timeout is hard-coded rather than configurable; stateful decoder depends on byte stream continuity across URBs; all incoming data is immediately re-submitted even after non-fatal decode issues.
- Study notes: focus on the four-state decoder, since that is the device-specific value here; the rest is standard USB rc-core plumbing.
