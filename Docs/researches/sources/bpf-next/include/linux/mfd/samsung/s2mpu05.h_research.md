# Research: sources/bpf-next/include/linux/mfd/samsung/s2mpu05.h

Source group: `group-003780-4aef389a097d`
Grouped report: `Docs/researches/groups/group-003780-4aef389a097d_research.md`

## `sources/bpf-next/include/linux/mfd/samsung/s2mpu05.h`
S2MPU05 register map and regulator definitions plus enable timing constants, voltage minima/steps, ramp delay, and selector masks. The per-rail enable-time constants are notable because they often feed regulator framework timing requirements rather than mere register programming. Risk is that multiple LDOs have split control registers (`L9CTRL1/2`, etc.), so naive “one register per regulator” abstractions will fail.
