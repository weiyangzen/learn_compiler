# Research: sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_tnrdmd_dvbt2_mon.h

Source group: `group-002109-586360a2d23a`
Grouped report: `Docs/researches/groups/group-002109-586360a2d23a_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_tnrdmd_dvbt2_mon.h`
Prototype header for the DVB-T2 monitor suite. It mirrors the implementation surface and depends on `cxd2880_tnrdmd.h` plus the DVB-T2 schema header. Integration role is straightforward: it makes measurement/parsing helpers available to tune logic and upper layers. Study note: the interface is broad and relatively low-level, exposing raw demod concepts like L1 fields and BB headers directly.
