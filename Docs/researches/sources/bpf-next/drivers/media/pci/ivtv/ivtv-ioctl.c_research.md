# Research: sources/bpf-next/drivers/media/pci/ivtv/ivtv-ioctl.c

Source group: `group-002168-e99dc1ff540f`
Grouped report: `Docs/researches/groups/group-002168-e99dc1ff540f_research.md`

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-ioctl.c`
- Purpose: central V4L2 ioctl implementation for ivtv capture, decode, VBI, overlay, audio/video routing, tuner control, and custom decoder ioctls.
- Important symbols: VBI helpers `ivtv_service2vbi`, `ivtv_expand_service_set`, `ivtv_get_service_set`; playback control `ivtv_set_speed`, `ivtv_validate_speed`, `ivtv_video_command`; format handlers `ivtv_g/s/try_fmt_*`; selection handlers `ivtv_s_selection`/`ivtv_g_selection`; stream/standard helpers `ivtv_do_s_input`, `ivtv_do_s_frequency`, `ivtv_s_std_enc`, `ivtv_s_std_dec`; ioctl table `ivtv_ioctl_ops`.
- Dependencies: heavy coupling to firmware mailbox calls (`ivtv_vapi`, `ivtv_api`), stream start/stop helpers, queue/DMA wait paths, V4L2 subdev calls, YUV/VBI/OSD support, and card routing/audio helpers.
- Integration role: exposes the userspace ABI for nearly all ivtv functionality and translates V4L2 semantics into firmware commands and driver state updates.
- Risks: many paths depend on exact firmware behavior and shared state flags; speed changes temporarily drop `serialize_lock` and wait on DMA completion; several hardware-specific magic values and mode restrictions are embedded; `ivtv_s_selection` repeats one validation block, suggesting historical churn and easy-to-miss maintenance issues.
- Study notes: read alongside `ivtv-streams.c`, `ivtv-irq.c`, `ivtv-vbi.c`, and `ivtv-yuv.c`; the custom ioctls `IVTV_IOC_DMA_FRAME` and `IVTV_IOC_PASSTHROUGH_MODE` are the nonstandard entry points worth tracing end-to-end.
