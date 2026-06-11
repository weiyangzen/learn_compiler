# Research: sources/bpf-next/drivers/usb/gadget/function/u_uac2.h

Source group: `group-003419-01d006609f43`
Grouped report: `Docs/researches/groups/group-003419-01d006609f43_research.md`

## `sources/bpf-next/drivers/usb/gadget/function/u_uac2.h`
- Purpose: configuration container and defaults for the USB Audio Class 2 gadget function.
- Key symbols: `struct f_uac2_opts` holds playback/capture channel masks, rate lists, sample sizes, HS bInterval hints, capture sync type, feature-unit mute/volume parameters, request count, feedback drift limit, descriptor string fields, terminal types, lock, and refcount.
- Defaults: standard channel masks/sample sizes, playback/capture default rates, async capture sync default, mute/volume dB defaults, request counts, terminal types, and feedback tuning defaults.
- Dependencies: USB composite and `uac_common.h`.
- Integration role: version-specific UAC2 descriptor/configuration state feeding the generic runtime in `u_audio.c`.
- Risks: `fb_max` directly affects allowed positive drift and, per comments, endpoint bandwidth; misconfiguration could have host interoperability impact. `bound` is a plain bool, so coordination is external.
- Study notes: compared with UAC1 options, UAC2 adds explicit sync/bInterval/terminal-type knobs needed for richer descriptors and async feedback.
