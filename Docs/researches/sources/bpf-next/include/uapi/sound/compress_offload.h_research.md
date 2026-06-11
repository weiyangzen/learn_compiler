# Research: sources/bpf-next/include/uapi/sound/compress_offload.h

Source group: `group-003887-db9696886946`
Grouped report: `Docs/researches/groups/group-003887-db9696886946_research.md`

## `sources/bpf-next/include/uapi/sound/compress_offload.h`
- Purpose: ALSA compressed-offload UAPI for configuring codec streams, querying capabilities/timestamps/availability, metadata exchange, and newer task-based non-realtime operations.
- Important symbols/config: `snd_compressed_buffer`, `snd_compr_params`, 32-bit and 64-bit timestamp/avail structs, `snd_compr_caps`, `snd_compr_codec_caps`, metadata key enum `sndrv_compress_encoder`, async task structs `snd_compr_task` / `snd_compr_task_status`, and ioctl namespace `SNDRV_COMPRESS_*`.
- Dependencies: `<linux/types.h>`, `<sound/asound.h>`, and `<sound/compress_params.h>`.
- Integration role: userspace ABI for DSP-backed compressed playback/capture/acceleration pipelines, built on codec descriptions from `compress_params.h`.
- Risks: there are parallel 32-bit and 64-bit timestamp/avail schemas; callers must choose the right ioctl/struct pair. Task mode introduces dma-buf FDs and sequencing/state handling in UAPI, so resource lifecycle correctness matters.
- Study notes: split the file into classic stream-control ioctls and task-mode extensions. The comments around `pcm_frames` vs `pcm_io_frames` are operationally important for sync/timing interpretation.
