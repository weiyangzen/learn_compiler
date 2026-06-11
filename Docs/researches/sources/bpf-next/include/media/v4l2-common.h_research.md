# Research: sources/bpf-next/include/media/v4l2-common.h

Source group: `group-003827-f3ba2419a048`
Grouped report: `Docs/researches/groups/group-003827-f3ba2419a048_research.md`

## `sources/bpf-next/include/media/v4l2-common.h`
Purpose: broad collection of internal V4L2 helper APIs and compatibility glue. It includes logging macros for I2C/V4L2 devices, control-query filling, I2C/SPI subdev helper APIs, legacy private ioctls, image/frame-size helpers, pixel-format metadata helpers, link-frequency utilities, sensor clock helpers, and colorspace validation inlines.  
Dependencies/integration: spans V4L2 core, I2C/SPI, clocks, media controller, and userspace-facing format structs. Risk/study note: this header mixes modern helpers with explicitly deprecated/internal interfaces, so new code should distinguish “supported utility” from “legacy compatibility baggage.”
