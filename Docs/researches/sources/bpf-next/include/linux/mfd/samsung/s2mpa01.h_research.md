# Research: sources/bpf-next/include/linux/mfd/samsung/s2mpa01.h

Source group: `group-003780-4aef389a097d`
Grouped report: `Docs/researches/groups/group-003780-4aef389a097d_research.md`

## `sources/bpf-next/include/linux/mfd/samsung/s2mpa01.h`
Defines S2MPA01 register addresses, regulator IDs, selector masks, enable encoding, and ramp-control shifts. It is the register contract for regulator and MFD drivers, especially around `B*CTRL*`, LDO control blocks, DVS pointer/data registers, and buck ramp configuration. Risk is typical selector math: `*_N_VOLTAGES` assume dense selector spaces, so consumers must not use them for chips/rails with sparse voltage tables unless they map raw selectors carefully.
