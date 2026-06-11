# Research: sources/bpf-next/sound/usb/pcm.h

Source group: `group-004409-0edafe7e88b1`
Grouped report: `Docs/researches/groups/group-004409-0edafe7e88b1_research.md`

## `sources/bpf-next/sound/usb/pcm.h`
- Purpose: public interface for the USB-audio PCM layer.
- Key pieces: declarations for PCM ops setup, suspend/resume, fixed-rate detection, pitch init, buffer preallocation, sync-EP discovery, format lookup, and hw_params/hw_free helpers.
- Dependencies/integration: used by other USB-audio units, including the Qualcomm offload code, to drive standard stream setup without duplicating internals from `pcm.c`.
- Risks/study notes: the header shows which PCM helpers are intended as cross-file APIs; `snd_usb_hw_params()` / `snd_usb_hw_free()` are especially important because external code uses them outside normal ALSA userspace-triggered flows.
