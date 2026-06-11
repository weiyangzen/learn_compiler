# Research: sources/bpf-next/arch/powerpc/platforms/44x/sam440ep.c

Source group: `group-000841-60ba63614837`
Grouped report: `Docs/researches/groups/group-000841-60ba63614837_research.md`

## `sources/bpf-next/arch/powerpc/platforms/44x/sam440ep.c`
Purpose: simple board file for `acube,sam440ep`, adding OF bus population, generic 44x machine wiring, PCI resource reassignment, and an RTC board-info registration. Important symbols: `sam440ep_device_probe()`, `sam440ep_probe()`, `define_machine(sam440ep)`, and `sam440ep_rtc_info` fed to `i2c_register_board_info()`. Dependencies are the same 44x UIC/restart helpers plus static I2C device registration. Integration role: combines generic platform bring-up with a board-local RTC description for bus 0. Risk/study note: the RTC device is registered unconditionally and assumes bus numbering/address stability from platform conventions rather than DT enumeration.
