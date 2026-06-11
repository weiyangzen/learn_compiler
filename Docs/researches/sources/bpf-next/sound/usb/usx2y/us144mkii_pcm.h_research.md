# Research: sources/bpf-next/sound/usb/usx2y/us144mkii_pcm.h

Source group: `group-004411-80121bb38245`
Grouped report: `Docs/researches/groups/group-004411-80121bb38245_research.md`

## `sources/bpf-next/sound/usb/usx2y/us144mkii_pcm.h`
- Purpose: shared PCM-facing declarations for the US-144MKII driver.
- Important symbols/configuration: exports `tascam_pcm_hw`, playback/capture ops, URB completion handlers, stop work handler, routing helpers, rate configuration, and PCM lifecycle entry points.
- Dependencies/integration: this is the cross-file contract between the PCM core, playback/capture implementations, and the top-level driver.
- Risks/study notes: comments make the intended division of labor explicit: feedback URBs are the timing source, capture work is deferred out of IRQ context, and stop/xrun handling is workqueue-based.
