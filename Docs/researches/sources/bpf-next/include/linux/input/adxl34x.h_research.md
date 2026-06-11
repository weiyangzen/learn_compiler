# Research: sources/bpf-next/include/linux/input/adxl34x.h

Source group: `group-003765-66debb9ff045`
Grouped report: `Docs/researches/groups/group-003765-66debb9ff045_research.md`

## `sources/bpf-next/include/linux/input/adxl34x.h`
Purpose: extensive platform-data contract for ADXL34x accelerometer input drivers.  
Important symbols: `struct adxl34x_platform_data` covers offsets, tap/activity/free-fall thresholds and timings, rate/range, power/FIFO/orientation options, IRQ pin selection, and event-code mapping; many bitfield macros encode register settings.  
Dependencies/integration: used by board code to tailor input-event reporting semantics and hardware behavior.  
Risks/study notes: very powerful but easy to misconfigure because it mixes electrical setup, motion-detection policy, and Linux input key/axis mapping in one struct.
