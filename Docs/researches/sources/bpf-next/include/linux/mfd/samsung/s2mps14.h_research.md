# Research: sources/bpf-next/include/linux/mfd/samsung/s2mps14.h

Source group: `group-003780-4aef389a097d`
Grouped report: `Docs/researches/groups/group-003780-4aef389a097d_research.md`

## `sources/bpf-next/include/linux/mfd/samsung/s2mps14.h`
S2MPS14 register and regulator definitions plus selector masks, enable encodings, start selectors, and default ramp delay. The important behavior detail is the distinction between normal enable, PWREN-controlled suspend enable, and external-control mode through the same enable field. Risk is misinterpreting `ENABLE_SHIFT` values as simple on/off bits when they are multi-state policy encodings.
