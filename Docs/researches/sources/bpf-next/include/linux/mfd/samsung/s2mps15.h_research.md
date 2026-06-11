# Research: sources/bpf-next/include/linux/mfd/samsung/s2mps15.h

Source group: `group-003780-4aef389a097d`
Grouped report: `Docs/researches/groups/group-003780-4aef389a097d_research.md`

## `sources/bpf-next/include/linux/mfd/samsung/s2mps15.h`
S2MPS15 register map and regulator ID list with basic selector/enable macros. Compared with other Samsung PMIC headers, this one is intentionally lean and leaves most behavior to drivers. Risk is low in the header itself; consumers still need per-rail voltage tables elsewhere because raw mask definitions alone do not encode electrical ranges.
