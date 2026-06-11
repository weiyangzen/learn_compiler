# Research: sources/bpf-next/drivers/staging/greybus/gb-camera.h

Source group: `group-003317-2b69b7349fe6`
Grouped report: `Docs/researches/groups/group-003317-2b69b7349fe6_research.md`

## `sources/bpf-next/drivers/staging/greybus/gb-camera.h`
- Purpose: public internal interface between the Greybus camera transport driver and a host-side camera consumer.
- Important symbols: `struct gb_camera_stream`, `struct gb_camera_csi_params`, `struct gb_camera_ops`, and `struct gb_camera_module`; `gb_camera_call()` wraps optional callback dispatch with `-ENODEV` / `-ENOIOCTLCMD` fallbacks.
- Configuration: flags are split into caller input (`GB_CAMERA_IN_FLAG_TEST`) and output (`GB_CAMERA_OUT_FLAG_ADJUSTED`).
- Dependencies/integration: imports V4L2 media bus pixel-code types and declares registration APIs `gb_camera_register()` / `gb_camera_unregister()` implemented elsewhere.
- Risks: callback contract assumes host and transport share exact understanding of stream semantics, especially `dt[]`, `vc`, and `max_size`; unknown callback absence yields `-ENOIOCTLCMD`, which callers must handle distinctly from transport failure.
- Study notes: the comments are strong protocol documentation; this header is the semantic contract that `camera.c` adapts to/from Greybus wire messages.
