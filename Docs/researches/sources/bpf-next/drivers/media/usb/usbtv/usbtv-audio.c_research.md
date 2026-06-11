# Research: sources/bpf-next/drivers/media/usb/usbtv/usbtv-audio.c

Source group: `group-002269-bf8817ea13d2`
Grouped report: `Docs/researches/groups/group-002269-bf8817ea13d2_research.md`

## `sources/bpf-next/drivers/media/usb/usbtv/usbtv-audio.c`
- Purpose: ALSA capture side of the reverse-engineered `usbtv` driver. It exposes one fixed-format PCM capture stream and feeds it from a USB bulk endpoint.
- Important symbols/configuration: `snd_usbtv_digital_hw` hard-codes `S16_LE`, stereo, `48000 Hz`, bounded period sizes, and `USBTV_AUDIO_BUFFER`; `snd_stream` is the on/off state; `snd_trigger` defers start/stop work; `USBTV_AUDIO_ENDP`, `USBTV_AUDIO_URBSIZE`, `USBTV_AUDIO_HDRSIZE` drive USB transfer layout.
- Dependencies: ALSA PCM/card APIs, USB core URBs, and `usbtv_set_regs()` from core for device register programming.
- Integration role: `usbtv_audio_init()` creates a capture-only PCM device attached to the shared `struct usbtv`; `snd_usbtv_card_trigger()` schedules asynchronous hardware start/stop; suspend/resume hooks pause and resubmit the audio URB around video interface changes.
- Risks: audio enable/disable register tables are opaque reverse-engineered magic; `usbtv_audio_urb_received()` assumes `snd_substream`/runtime remain valid while streaming; `usb_submit_urb()` return values are mostly ignored on steady-state resubmits/start-resume; period notification coalesces multiple periods into one boolean `period_elapsed`.
- Study notes: the callback copies each `USBTV_CHUNK` payload into the ALSA ring with wrap handling, updates `snd_buffer_pos`/`snd_period_pos` under PCM stream lock, then resubmits the same URB.
