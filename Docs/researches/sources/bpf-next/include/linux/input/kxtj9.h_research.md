# Research: sources/bpf-next/include/linux/input/kxtj9.h

Source group: `group-003765-66debb9ff045`
Grouped report: `Docs/researches/groups/group-003765-66debb9ff045_research.md`

## `sources/bpf-next/include/linux/input/kxtj9.h`
Purpose: platform-data for KXTJ9 accelerometer drivers.  
Important symbols: `struct kxtj9_platform_data` with polling intervals, axis remap/negation, resolution/g-range bits, and optional platform power/init callbacks.  
Dependencies/integration: bridges board orientation/power sequencing into the sensor driver.  
Risks/study notes: axis mapping and negation are easy sources of silent orientation bugs; callback presence implies legacy platform integration rather than pure firmware-described probing.
