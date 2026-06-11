## `sources/libabigail/tests/data/test-diff-suppr/test46-PR25128-new.xml`

This chunk is generated libabigail ABI XML test data, not hand-written implementation code. It captures a 64-bit C89 ABI view of Android/Linux kernel sound subsystem objects and exported symbols, likely as the “new” side of a suppression/diff regression test for PR25128.

**Purpose:** encode type layouts, typedefs, pointers, function prototypes, global variables, and source locations so libabigail can compare ABI changes and apply suppression rules deterministically.

**Important visible ABI areas:**
- ALSA timer ABI: `snd_timer`, `snd_timer_hardware`, `snd_timer_instance`, plus exports such as `snd_timer_new`, `snd_timer_open`, `snd_timer_close`, `snd_timer_start`, `snd_timer_stop`, `snd_timer_interrupt`, and global timer registration helpers.
- PCM core ABI from `sound/core/pcm.c`, `pcm_native.c`, `pcm_lib.c`, `pcm_misc.c`, `pcm_memory.c`, and `pcm_dmaengine.c`: major structs include `snd_pcm`, `snd_pcm_str`, `snd_pcm_substream`, `snd_pcm_runtime`, `snd_pcm_ops`, `snd_pcm_hw_params`, `snd_pcm_hardware`, `snd_pcm_hw_constraints`, and DMA buffer/device types.
- RawMIDI ABI: `snd_rawmidi`, `snd_rawmidi_substream`, `snd_rawmidi_runtime`, `snd_rawmidi_ops`, `snd_rawmidi_info`, `snd_rawmidi_params`, and exports for open/release/read/write/transmit/receive/configuration.
- AC97 ABI: `snd_ac97`, `snd_ac97_bus`, `snd_ac97_bus_ops`, `snd_ac97_build_ops`, `ac97_pcm`, `ac97_quirk`, `snd_ac97_bus`, `snd_ac97_mixer`, register access/update helpers, suspend/resume, tuning, and PCM open/close/rate assignment.
- USB MIDI ABI: `snd_usb_audio_quirk` and exports such as `__snd_usbmidi_create`, disconnect, input start/stop, suspend, and resume.
- The chunk begins `sound/soc/soc-core.c` ABI data but cuts off before meaningful completion.

**Dependencies and references:** the XML uses many cross-linked `type-id-*` references. Visible source locations point into Android kernel ALSA headers and sources, especially `include/sound/timer.h`, `include/sound/pcm.h`, `include/uapi/sound/asound.h`, `include/sound/rawmidi.h`, `include/sound/ac97_codec.h`, `include/sound/dmaengine_pcm.h`, `sound/core/*`, `sound/pci/ac97/*`, and `sound/usb/midi.c`.

**Integration role:** this file is a binary/ABI-tooling fixture for libabigail tests. Consumers should treat it as canonical serialized ABI input; test stability depends on exact type IDs, struct sizes, layout offsets, symbol names, and source paths.

**Risks and study notes:** because this is generated ABI XML, small edits can invalidate cross references or alter expected diff behavior. Bitfield-like members appear with compact offsets such as `31`, `30`, `29`, which are layout-sensitive. The chunk is partial, so no conclusion should be drawn about the complete XML document, root metadata, suppressions, or the remainder of `soc-core.c`.
