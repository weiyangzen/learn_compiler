# Research: sources/bpf-next/drivers/media/platform/sunxi/sun8i-di/sun8i-di.h

Source group: `group-002217-acdf774f0321`
Grouped report: `Docs/researches/groups/group-002217-acdf774f0321_research.md`

## `sources/bpf-next/drivers/media/platform/sunxi/sun8i-di/sun8i-di.h`
Declares deinterlacer registers, format limits, and per-context/device state. Important symbols: register offsets/bitfields for input/output formats, thresholds, scaler coefficients, and `struct deinterlace_ctx` tracking source/destination formats, flag buffers, previous source buffer, field order, and aborting state. Integration role: shared ABI for the one-file driver and a compact description of hardware capabilities. Study note: max dimensions and YUV420-only format macros encode a narrow hardware/userspace contract.
