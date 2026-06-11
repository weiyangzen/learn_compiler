# Research: sources/bpf-next/drivers/usb/gadget/function/f_uac1.c

Source group: `group-003418-221a57338000`
Grouped report: `Docs/researches/groups/group-003418-221a57338000_research.md`

## `sources/bpf-next/drivers/usb/gadget/function/f_uac1.c`
- Purpose: USB Audio Class 1.0 gadget function built on `g_audio`/`u_audio`, exposing virtual ALSA playback and capture streams with optional mute/volume controls.
- Important symbols/configuration: `struct f_uac1`, `struct f_uac1_opts`, descriptor tables `f_audio_desc`/`f_audio_ss_desc`, enable macros `EPIN_EN`/`EPOUT_EN`/`FUIN_EN`/`FUOUT_EN`, configfs attribute generators `UAC1_ATTRIBUTE*`, and `f_audio_validate_opts()` for channel mask, sample size/rate, and volume-range validation.
- Dependencies: Linux USB composite/audio descriptors, `u_audio.h`, `u_uac1.h`; binds endpoints with `usb_ep_autoconfig()`, publishes strings via `usb_gstrings_attach()`, and hands runtime PCM plumbing to `g_audio_setup()`.
- Integration role: `f_audio_bind()` patches per-instance topology and descriptors, `f_audio_set_alt()` starts/stops capture/playback streams, and setup handlers implement UAC1 class control for mute/volume plus endpoint sample-rate control.
- Risks: mutable globals (`ac_header_desc`, feature-unit pointers, static descriptor objects, string table) are patched per bind and are not obviously multi-instance safe; several control selectors are `TODO` and stall or log only; sample-rate control compares against hardcoded endpoint IDs `(USB_DIR_IN | 2)` / `(USB_DIR_OUT | 1)`, which is brittle if autoconfig picks different addresses.
- Study notes: descriptor assembly is conditional on enabled playback/capture/FU support, so topology shrinks dynamically; configfs rate parsers leak the original `kstrdup()` buffer because `strsep()` advances `split_page` before `kfree()`.
