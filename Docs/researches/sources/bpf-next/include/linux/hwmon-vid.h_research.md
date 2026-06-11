# Research: sources/bpf-next/include/linux/hwmon-vid.h

Source group: `group-003762-005a6a124636`
Grouped report: `Docs/researches/groups/group-003762-005a6a124636_research.md`

## `sources/bpf-next/include/linux/hwmon-vid.h`
Purpose: VID/VRM conversion declarations for voltage-monitoring drivers. Important symbols: external `vid_from_reg()`, `vid_which_vrm()`, and inline `vid_to_reg()` currently handling only VRM 9.0/9.1 millivolt-to-VID encoding. Dependencies/integration: minimal hwmon utility header; used by drivers that need software conversion between regulator VID codes and voltages. Risks/study notes: unsupported VRM versions return `-EINVAL`; conversion is integer arithmetic in mV and only covers the range 1100–1850 mV for the implemented case.
