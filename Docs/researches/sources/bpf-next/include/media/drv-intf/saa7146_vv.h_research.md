# Research: sources/bpf-next/include/media/drv-intf/saa7146_vv.h

Source group: `group-003826-e345f79e0413`
Grouped report: `Docs/researches/groups/group-003826-e345f79e0413_research.md`

## `sources/bpf-next/include/media/drv-intf/saa7146_vv.h`
Purpose: video/VBI extension layer on top of the SAA7146 core. Important symbols: buffer/DMA structs (`saa7146_buf`, `saa7146_dmaqueue`), format/standard descriptors, `struct saa7146_vv`, `struct saa7146_ext_vv`, resource bits, HPS source/sync constants, pixel-format encodings, and helper/registration prototypes. Dependencies: builds directly on `saa7146.h`, V4L2 ioctl/fh APIs, and VB2 DMA-SG. Risks/study notes: queueing and capture activation are callback-driven and timer-backed, so ordering/resource ownership matter; format constants are chip-programming encodings, not generic FourCCs.
