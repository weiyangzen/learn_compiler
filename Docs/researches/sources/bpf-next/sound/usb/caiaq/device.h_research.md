# Research: sources/bpf-next/sound/usb/caiaq/device.h

Source group: `group-004403-c68c11c4f780`
Grouped report: `Docs/researches/groups/group-004403-c68c11c4f780_research.md`

## `sources/bpf-next/sound/usb/caiaq/device.h`
- Purpose: shared constants, protocol IDs, device spec, and master runtime struct for caiaq devices.
- Important symbols: USB product IDs; EP1 command opcodes (`GET_DEVICE_INFO`, `READ_IO`, `MIDI_WRITE`, `AUDIO_PARAMS`, etc.); `struct caiaq_device_spec`; `struct snd_usb_caiaqdev` with embedded `snd_usb_audio`, URBs, buffers, waitqueues, stream/input/control/rawmidi state; helper macros `caiaqdev()` and `caiaqdev_to_dev()`.
- Dependencies/config: includes generic USB audio header `../usbaudio.h`.
- Integration role: canonical shared contract across caiaq submodules.
- Risks: many subsystems share mutable fields in one struct with minimal fine-grained locking; prototype typo `bbp` in `snd_usb_caiaq_set_audio_params()` does not match implementation naming but not ABI.
- Study notes: `control_state[256]` acts as a generalized device-side LED/IO shadow buffer.
