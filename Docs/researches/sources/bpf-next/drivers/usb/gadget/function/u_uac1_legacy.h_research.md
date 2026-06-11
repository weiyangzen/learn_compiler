# Research: sources/bpf-next/drivers/usb/gadget/function/u_uac1_legacy.h

Source group: `group-003419-01d006609f43`
Grouped report: `Docs/researches/groups/group-003419-01d006609f43_research.md`

## `sources/bpf-next/drivers/usb/gadget/function/u_uac1_legacy.h`
- Purpose: public interface and constants for the legacy UAC1 ALSA-bridge helper.
- Key symbols: default device-file paths (`FILE_PCM_PLAYBACK`, `FILE_PCM_CAPTURE`, `FILE_CONTROL`); `struct gaudio_snd_dev` wraps an open file and PCM substream; `struct gaudio` groups control/playback/capture ALSA endpoints with the USB function; `struct f_uac1_legacy_opts` stores request/buffer sizes, path strings, allocation flags, bind flag, lock, and refcount.
- Dependencies: USB composite, USB audio definitions, ALSA core/PCM, VFS types.
- Integration role: legacy UAC1 code configures which ALSA device files to open and then calls `gaudio_setup()`/`gaudio_cleanup()`.
- Risks: device-file defaults hardcode card 0/device 0, so portability depends on external system setup. Raw string pointers plus allocation flags require careful ownership handling.
- Study notes: visible exported data-path helpers only cover playback and playback metadata, not capture streaming.
