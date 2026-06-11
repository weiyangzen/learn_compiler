# Research: sources/bpf-next/drivers/media/pci/cx18/cx18-fileops.c

Source group: `group-002158-ea3e8b191a4b`
Grouped report: `Docs/researches/groups/group-002158-ea3e8b191a4b_research.md`

## `sources/bpf-next/drivers/media/pci/cx18/cx18-fileops.c`
- Purpose: V4L2 file operations for encoder/read streams, including stream claiming, read-side buffer handling, capture start/stop, radio open/close mode switching, and mute control.
- Important flows: `cx18_claim_stream()`/`cx18_release_stream()` manage ownership plus implicit MPG-associated VBI/IDX claims; `cx18_get_mdl()` drains completed MDLs and processes internal VBI insertion/dualwatch work; `cx18_read()` copies stream data to userspace, including MPEG PS splice-point detection for injected sliced-VBI packets.
- Integration role: bridges user file descriptors to stream state, mailbox-produced MDLs, VBI processing, and capture commands; also exports claim/release for the ALSA side.
- Dependencies: uses queue helpers, VBI/audio/mailbox/stream helpers, V4L2 events, and timer/VB2 support for YUV paths.
- Risks/study notes: MPG read path contains protocol-aware parsing for MPEG-2 PS pack/video headers and is easy to break; VBI internal-use semantics depend on `s->id == -1` special cases; radio switching is serialized and intentionally rejected during analog capture.
