# Research: sources/bpf-next/include/media/i2c/tvp514x.h

Source group: `group-003827-f3ba2419a048`
Grouped report: `Docs/researches/groups/group-003827-f3ba2419a048_research.md`

## `sources/bpf-next/include/media/i2c/tvp514x.h`
Purpose: shared constants and platform data for the TVP514x decoder. It includes input/output enums, frame geometry constants, module name/XCLK defaults, and `struct tvp514x_platform_data` for sync polarity selection.  
Dependencies/integration: board routing and decoder initialization. Risk/study note: enum values encode register selections directly, and `OUTPUT_20BIT_422_SEPERATE_SYNC` preserves a spelling typo that consumers must match.
