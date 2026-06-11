# Research: sources/bpf-next/drivers/media/pci/cx18/cx18-driver.h

Source group: `group-002158-ea3e8b191a4b`
Grouped report: `Docs/researches/groups/group-002158-ea3e8b191a4b_research.md`

## `sources/bpf-next/drivers/media/pci/cx18/cx18-driver.h`
- Purpose: master internal header defining driver-wide constants, debug macros, stream/VBI/mailbox data structures, and the top-level `struct cx18`.
- Important symbols: card IDs, stream type IDs, default buffer sizes/counts, debug flag macros, stream/state flag bits, VBI sample geometry constants, and inline helpers like `cx18_raw_vbi()`/`to_cx18()`.
- Core data structures: `struct cx18_stream` models one encoder/DVB/VB2 stream with buffer/MDL queues; `struct vbi_info` stores current VBI mode plus MPEG-insertion ring; `struct cx18` aggregates PCI/V4L2 device state, AV subdevice state, stream topology, GPIO/I2C/mailbox/IRQ state, and user options.
- Dependencies/integration: pulls in most kernel/media headers plus local mailbox/A/V/chip headers; nearly every source file depends on it.
- Risks/study notes: this file mixes policy, ABI-like constants, and many cross-subsystem structs, so changes have wide ripple effects; comments around sliced VBI are essential context for how “raw” encoder capture is repurposed to carry sliced data.
