# Research: sources/bpf-next/include/linux/mfd/samsung/s2mpg11.h

Source group: `group-003780-4aef389a097d`
Grouped report: `Docs/researches/groups/group-003780-4aef389a097d_research.md`

## `sources/bpf-next/include/linux/mfd/samsung/s2mpg11.h`
Parallel to `s2mpg10.h` but for S2MPG11, with common/PMIC/meter register blocks, external control selections, and regulator IDs including buck-boost and extra bucks. Key differences are the smaller common interrupt source mask, different PMIC topology, and NTC meter/warning register regions. Study note: similar naming to S2MPG10 hides meaningful layout differences; reuse should be parameterized, not assumed.
