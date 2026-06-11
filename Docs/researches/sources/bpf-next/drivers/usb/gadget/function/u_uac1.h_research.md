# Research: sources/bpf-next/drivers/usb/gadget/function/u_uac1.h

Source group: `group-003419-01d006609f43`
Grouped report: `Docs/researches/groups/group-003419-01d006609f43_research.md`

## `sources/bpf-next/drivers/usb/gadget/function/u_uac1.h`
- Purpose: configuration container and defaults for the USB Audio Class 1 gadget function.
- Key symbols: `struct f_uac1_opts` carries playback/capture channel masks, rate arrays, sample sizes, feature-unit mute/volume controls with min/max/resolution, request count, string fields for descriptors, bind flag, lock, and refcount.
- Defaults: channel masks/rates/sample sizes, endpoint max packet size, request counts, and default mute/volume capability with dB range constants.
- Dependencies: USB composite plus shared `uac_common.h`.
- Integration role: higher-level UAC1 code can translate configfs or legacy settings into `g_audio`/descriptor state.
- Risks: string buffers are fixed `USB_MAX_STRING_LEN`; callers must avoid overrun elsewhere. Only comments encode the meaning of terminal/unit strings and audio-control ranges.
- Study notes: unlike the generic `u_audio.h` transport layer, this header is class-version-specific policy and descriptor naming data.
