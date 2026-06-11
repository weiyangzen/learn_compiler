# Research: sources/bpf-next/include/linux/mfd/samsung/core.h

Source group: `group-003780-4aef389a097d`
Grouped report: `Docs/researches/groups/group-003780-4aef389a097d_research.md`

## `sources/bpf-next/include/linux/mfd/samsung/core.h`
Common Samsung PMIC core header with voltage/step macros, device-type enum, shared `sec_pmic_dev`, platform-data structs, regulator metadata, and opmode definitions. It ties DTS/board data to regulator drivers via arrays for regulators, GPIO DVS tables, ramp settings, and shutdown/warm-reset policy flags. Risk is legacy platform-data density: many fields are optional or chip-specific, so drivers must carefully validate which knobs apply to the selected `device_type`.
