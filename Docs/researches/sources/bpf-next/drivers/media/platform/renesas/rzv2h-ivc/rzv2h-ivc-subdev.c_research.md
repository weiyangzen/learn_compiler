# Research: sources/bpf-next/drivers/media/platform/renesas/rzv2h-ivc/rzv2h-ivc-subdev.c

Source group: `group-002204-3a9a737aab07`
Grouped report: `Docs/researches/groups/group-002204-3a9a737aab07_research.md`

## `sources/bpf-next/drivers/media/platform/renesas/rzv2h-ivc/rzv2h-ivc-subdev.c`
This is the V4L2 subdevice side of the RZ/V2H IVC block: it exposes sink/source pads, constrains Bayer media-bus formats, mirrors sink geometry to the source pad, and registers the companion video node through `rzv2h_ivc_registered()`. Key symbols are `rzv2h_ivc_formats[]`, `rzv2h_ivc_get_mbus_output_from_input()`, pad ops, and `rzv2h_ivc_link_validate()`; the visible contract is “many raw Bayer sink codes in, fixed 20-bit Bayer out with same order,” with streaming enable/disable intentionally deferred to the video device, so format/link consistency is the main thing to study and a visible risk is that validation checks width/height and code mapping but not deeper timing/colorspace semantics.
