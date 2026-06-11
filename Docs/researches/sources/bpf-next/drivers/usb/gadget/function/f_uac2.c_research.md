# Research: sources/bpf-next/drivers/usb/gadget/function/f_uac2.c

Source group: `group-003418-221a57338000`
Grouped report: `Docs/researches/groups/group-003418-221a57338000_research.md`

## `sources/bpf-next/drivers/usb/gadget/function/f_uac2.c`
- Purpose: USB Audio Class 2.0 gadget function with independent playback/capture clocks, configurable feedback behavior, dynamic per-speed descriptors, and `g_audio`-backed PCM transport.
- Important symbols/configuration: `struct f_uac2`, `struct f_uac2_opts`, dynamic feature-unit pointers, clock IDs `USB_OUT_CLK_ID`/`USB_IN_CLK_ID`, `EPOUT_FBACK_IN_EN()` for async capture feedback, bandwidth helpers `get_max_bw_for_bint()` and `set_ep_max_packet_size_bint()`, and configfs attribute generators including sync-mode parsing.
- Dependencies: `linux/usb/audio-v2.h`, `u_audio.h`, `u_uac2.h`; endpoint/descriptor setup uses full/high/super-speed variants and pushes runtime parameters into `g_audio_setup()`.
- Integration role: `afunc_bind()` validates opts, computes `wMaxPacketSize`/`bInterval`, autoconfigures streaming, feedback, and interrupt endpoints, and wires feature-unit metadata into `agdev->params`; setup handlers implement UAC2 clock frequency/range and mute/volume control transactions.
- Risks: same shared mutable static descriptor/state pattern as UAC1, so concurrent instances would be fragile; many class selectors are unimplemented and log `TODO`; the rate-list configfs parser has the same `strsep()`/`kfree()` leak pattern.
- Study notes: UAC2 clock control is entity-based, avoiding the hardcoded endpoint-address assumption seen in UAC1; `c_sync` directly changes descriptor shape by adding/removing the capture feedback endpoint.
