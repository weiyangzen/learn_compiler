# Research: sources/bpf-next/drivers/hwmon/atxp1.c

Source group: `group-001881-f6a301f7312c`
Grouped report: `Docs/researches/groups/group-001881-f6a301f7312c_research.md`

## `sources/bpf-next/drivers/hwmon/atxp1.c`
- Purpose: I2C hwmon/control driver for the Attansic ATXP1, exposing CPU VID and two GPIO registers as writable sysfs attributes.
- Important symbols/config: register constants `ATXP1_VID/CVID/GPIO1/GPIO2`, `atxp1_update_device()` 1-second cache, `cpu0_vid_store()` stepping VID changes in 25 mV increments for stability, and VRM decoding via `hwmon-vid.h` (`vid_which_vrm`, `vid_from_reg`, `vid_to_reg`).
- Integration/risk/study notes: explicit instantiation only, integrates as a simple hwmon device with attribute groups rather than standard hwmon callbacks. Risks are lack of SMBus error checking in multi-step writes/reads, direct voltage control through sysfs, and support limited to VRM 9.0/9.1.
