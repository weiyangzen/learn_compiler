# Research: sources/bpf-next/include/linux/mfd/samsung/s2mpu02.h

Source group: `group-003780-4aef389a097d`
Grouped report: `Docs/researches/groups/group-003780-4aef389a097d_research.md`

## `sources/bpf-next/include/linux/mfd/samsung/s2mpu02.h`
S2MPU02 header defining registers, regulator IDs, detailed electrical min/step/start selectors for several buck/LDO groups, suspend-control encoding, and ramp shift fields. Important integration details are the distinct voltage models for buck groups and the DVS programming registers (`DVSSEL`, `DVSPTR`, `DVSDATA`). Risk is mixed fixed-point electrical metadata: several rails use unusual minima like `1081250`, so arithmetic should avoid implicit decimal assumptions.
