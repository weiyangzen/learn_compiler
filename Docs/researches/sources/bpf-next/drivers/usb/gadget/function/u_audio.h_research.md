# Research: sources/bpf-next/drivers/usb/gadget/function/u_audio.h

Source group: `group-003419-01d006609f43`
Grouped report: `Docs/researches/groups/group-003419-01d006609f43_research.md`

## `sources/bpf-next/drivers/usb/gadget/function/u_audio.h`
- Purpose: public interface for the USB gadget ALSA audio helper.
- Key symbols: `struct uac_fu_params` describes USB Audio Feature Unit capabilities; `struct uac_params` captures playback/capture channel masks, rate lists, sample sizes, request count, and feedback drift limit; `struct g_audio` ties a `usb_function` to endpoints, callback hooks, and the helper-owned `snd_uac_chip`.
- Configuration constants: `FBACK_SLOW_MAX` and `FBACK_FAST_MAX` define pitch deviation bounds; `num_channels()` counts set bits in channel masks; `UAC_MAX_RATES` is pulled from `uac_common.h`.
- Dependencies: USB composite framework plus shared UAC definitions.
- Integration role: higher-level gadget functions populate `g_audio.params`, endpoint pointers, and optional `notify()` callback before calling `g_audio_setup()`, then drive stream lifecycle through the exported start/stop/rate/volume/mute helpers.
- Risks: `struct snd_uac_chip` is opaque here, so callers must respect lifecycle ordering and not touch `g_audio->uac` until setup succeeds. Channel-mask semantics are only “bit count”, not positional speaker mapping.
- Study notes: this header is the contract boundary between class-specific UAC function code and the reusable ALSA/USB transport logic in `u_audio.c`.
