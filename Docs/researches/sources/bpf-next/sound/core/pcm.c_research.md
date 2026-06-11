# Research: sources/bpf-next/sound/core/pcm.c

Source group: `group-004208-9e7f33201e0f`
Grouped report: `Docs/researches/groups/group-004208-9e7f33201e0f_research.md`

## `sources/bpf-next/sound/core/pcm.c`
- Purpose: mid-level ALSA PCM core managing PCM device objects, substream creation/teardown, registration, control ioctls, procfs/sysfs exposure, suspend handling, and OSS notification hooks.
- Important symbols/configuration: global lists `snd_pcm_devices` and `snd_pcm_notify_list`; control ioctl handler `snd_pcm_control_ioctl()`; creation APIs `snd_pcm_new()`, `snd_pcm_new_internal()`, `snd_pcm_new_stream()`; attach/detach paths `snd_pcm_attach_substream()` / `snd_pcm_detach_substream()`; device callbacks `snd_pcm_dev_register()`, `snd_pcm_dev_disconnect()`, `snd_pcm_dev_free()`.
- Dependencies: ALSA core/device/control/timer/info subsystems, procfs and sysfs helpers, and optional OSS integration via `snd_pcm_notify()`.
- Integration role: foundational object model for everything else in this manifest. `pcm_oss.c` plugs into the notifier list; compat and DMA helpers assume runtime/substream structures initialized here; proc readers expose both normal ALSA state and OSS overlay state.
- Risks: hot path for object lifecycle and synchronization. Registration ordering, substream busy selection, half-duplex checks, runtime allocation, disconnect behavior, and procfs visibility all interact with user space and driver callbacks. Any refcount or wakeup mistake here propagates widely.
- Study notes: read `snd_pcm_new_stream()` for substream topology, `snd_pcm_attach_substream()` for open-time runtime allocation, and `snd_pcm_dev_disconnect()` for teardown semantics under device removal. The procfs readers also document which runtime fields are considered externally observable.
