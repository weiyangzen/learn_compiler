# Research: sources/bpf-next/sound/usb/6fire/pcm.c

Source group: `group-004403-c68c11c4f780`
Grouped report: `Docs/researches/groups/group-004403-c68c11c4f780_research.md`

## `sources/bpf-next/sound/usb/6fire/pcm.c`
- Purpose: ALSA PCM engine for 6Fire, implementing synchronized isochronous capture/playback, stream start/stop, sample-rate programming, and ALSA buffer movement.
- Important symbols: rate tables must align with `control.h`/`firmware.c`; `usb6fire_pcm_set_rate()` programs hardware via control callbacks; `usb6fire_pcm_stream_start()/stop()` manage URB lifecycles; `usb6fire_pcm_capture()` and `usb6fire_pcm_playback()` translate between device packets and ALSA DMA buffers; URB handlers couple input completion to output packet construction.
- Dependencies/config: depends on `control_runtime` for stream/rate/channel commands, USB isochronous URBs, ALSA PCM ops, and constants from `pcm.h`.
- Integration role: audio data plane for the standalone 6Fire driver.
- Risks: URB submit return values in handlers are mostly ignored; packet/sample-format pointer arithmetic is subtle (`urb->buffer - 1` for S32 paths); stream startup waits only for first outbound completion and converts timeout to `-EIO`; panic state permanently disables future PCM until reconnect.
- Study notes: device packet headers are regenerated per isopacket with `0xaa 0xaa frame_count 0x00`, and each sample’s 4th byte is forced to `0x40`.
