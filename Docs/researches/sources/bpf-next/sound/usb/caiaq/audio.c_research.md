# Research: sources/bpf-next/sound/usb/caiaq/audio.c

Source group: `group-004403-c68c11c4f780`
Grouped report: `Docs/researches/groups/group-004403-c68c11c4f780_research.md`

## `sources/bpf-next/sound/usb/caiaq/audio.c`
- Purpose: PCM streaming implementation for caiaq devices, including URB allocation, device-specific payload packing/unpacking for multiple alignment modes, and shared streaming across multiple logical substreams.
- Important symbols: `snd_usb_caiaq_pcm_hardware`; `stream_start()/stream_stop()` drive inbound URBs and paired outbound echo; `snd_usb_caiaq_pcm_prepare()` sets audio params via EP1 command path and freezes supported rate to the first active client; `read_in_urb_mode0/2/3()` and `fill_out_urb_mode_0/3()` handle protocol variants; `alloc_urbs()/free_urbs()` allocate isoch URB arrays.
- Dependencies/config: depends on `snd_usb_caiaq_set_audio_params()` from `device.c`, device spec fields like `data_alignment`, and the shared `snd_usb_caiaqdev`.
- Integration role: audio data plane for the caiaq driver, registered by `setup_card()`.
- Risks: protocol handling is heavily device-format-specific; `alloc_urbs()` early-return paths can leave previously allocated URBs for caller cleanup; streaming state is shared across all substreams, so first opener constrains rate for others until all close.
- Study notes: mode 2/3 include integrity/check bytes and set `input_panic`/`output_panic` on mismatches, which then surface as XRUN positions.
