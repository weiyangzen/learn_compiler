# Research: sources/bpf-next/include/dt-bindings/clock/nxp,imx95-clock.h

Source group: `group-003724-13de8820544c`
Grouped report: `Docs/researches/groups/group-003724-13de8820544c_research.md`

## `sources/bpf-next/include/dt-bindings/clock/nxp,imx95-clock.h`
Purpose: DT clock IDs for several i.MX95 sub-block providers rather than one monolithic controller. Important groups are `VPUBLK`, `CAMBLK`, `DISPMIX` gate/divider/selector IDs, and `NETCMIX` RMII clocks; each group restarts at `0`, so the namespace is segmented by provider/subnode. Integration role: DTS nodes for video, camera, display, and networking reference these constants when wiring clock consumers to the relevant controller slice. Risk/study note: readers should track group boundaries closely because identical integers mean different things in different blocks.
