# Research: sources/bpf-next/sound/usb/fcp.h

Source group: `group-004404-d65c3ece7f42`
Grouped report: `Docs/researches/groups/group-004404-d65c3ece7f42_research.md`

## `sources/bpf-next/sound/usb/fcp.h`
- Purpose: minimal declaration for Focusrite protocol initialization.
- Important symbols/configuration: exports `snd_fcp_init(struct usb_mixer_interface *mixer)`.
- Dependencies/integration: intended for mixer/probe code to opt devices into FCP support.
- Risks/study notes: all operational semantics are in `fcp.c`; this header is only a feature hook.
