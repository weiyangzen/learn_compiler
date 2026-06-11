# Research: sources/bpf-next/include/linux/input/touchscreen.h

Source group: `group-003765-66debb9ff045`
Grouped report: `Docs/researches/groups/group-003765-66debb9ff045_research.md`

## `sources/bpf-next/include/linux/input/touchscreen.h`
Purpose: generic touchscreen coordinate transformation helpers.  
Important symbols: `struct touchscreen_properties`, property parser, MT position setter, and direct reporting helper.  
Dependencies/integration: translates firmware/device properties like inversion and axis swap into normalized input reports.  
Risks/study notes: correctness depends on whether caller marks the device as multitouch and on proper max_x/max_y initialization before coordinate transformation.
