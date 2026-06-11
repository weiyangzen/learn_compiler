# Research: sources/bpf-next/drivers/staging/media/atomisp/include/linux/atomisp_platform.h

Source group: `group-003319-cffd7cfeda81`
Grouped report: `Docs/researches/groups/group-003319-cffd7cfeda81_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/include/linux/atomisp_platform.h`
- Purpose: platform abstraction header for sensor registration, CSI/MIPI configuration, Bayer ordering, stream descriptions, and board-level power/GPIO control callbacks.
- Important symbols/configuration: enums `atomisp_bayer_order`, `atomisp_input_format`, `atomisp_input_stream_id`; `struct camera_sensor_platform_data` provides power/clock/GPIO/CSI callback hooks; `struct camera_mipi_info` describes negotiated link metadata; SoC-detection macros (`IS_MFLD`, `IS_CHT`, `IS_ISP2401`) expose platform branching points.
- Dependencies: pulls in x86 CPU ID headers, V4L2 subdev, and `atomisp.h`.
- Integration role: this is the shared contract between generic sensor drivers, board-specific glue, and the main ISP driver. It tells a sensor how to power itself and how its CSI link should be described upstream.
- Risks and study notes: callback presence is not encoded with capability flags, so drivers must defensively check for `NULL`; stream configuration supports multi-stream-per-virtual-channel use cases and is easy to misconfigure; the SoC macros hardcode CPU-family knowledge into headers, which increases platform coupling.
