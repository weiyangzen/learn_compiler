# Research: sources/bpf-next/drivers/usb/gadget/function/u_audio.c

Source group: `group-003419-01d006609f43`
Grouped report: `Docs/researches/groups/group-003419-01d006609f43_research.md`

## `sources/bpf-next/drivers/usb/gadget/function/u_audio.c`
- Purpose: shared ALSA-side runtime for USB Audio gadget functions. It builds an in-kernel virtual sound card, bridges ALSA PCM ring buffers to isochronous USB endpoints, and exposes mixer/rate controls.
- Key symbols: `struct uac_rtd_params` holds per-stream endpoint/request/ring/control state; `struct snd_uac_chip` owns playback/capture params and ALSA objects; `u_audio_iso_complete()` moves samples between USB requests and ALSA DMA buffers; `u_audio_iso_fback_complete()` maintains async feedback; `g_audio_setup()/g_audio_cleanup()` create and tear down the ALSA card.
- Control/configuration: sample rate lists come from `struct uac_params`; pitch is stored as parts-per-million around `1000000`; mixer controls are created from `u_audio_controls[]` and include pitch, mute, volume, and volatile current-rate reporting.
- Dependencies: ALSA core/PCM/control APIs, USB gadget endpoint APIs, `u_audio.h`/`uac_common.h`, and gadget-provided endpoint max packet sizes plus feature-unit metadata.
- Integration role: exported helpers let higher-level UAC1/UAC2 functions start/stop streams, update rates, and synchronize USB class control requests with ALSA-visible state.
- Risks: `u_audio_start_capture()` has explicit `TODO` cleanup comments on feedback-endpoint failures; several allocation/enable failure paths can return after partial setup. Pitch control `get/put` accesses are not lock-protected while other control state uses `spinlock_t lock`. Packet sizing/residue logic is sensitive to endpoint interval math and host expectations.
- Study notes: playback packet sizing uses a residue accumulator (`p_residue_mil`) to approximate fractional frames per USB interval; mute ALSA control is intentionally inverted (`Switch` reports unmuted state); rate control reports `0` when inactive and actual rate only while streaming.
