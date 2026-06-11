# Research: sources/bpf-next/drivers/dma/ti/k3-psil-am62a.c

Source group: `group-001273-eca4d747584c`
Grouped report: `Docs/researches/groups/group-001273-eca4d747584c_research.md`

## `sources/bpf-next/drivers/dma/ti/k3-psil-am62a.c`
Same role as AM62 but for AM62AX, exporting `am62a_ep_map` with SoC-specific source/destination PSI-L thread tables. The main visible difference is CSI2RX thread numbering (`0x5000` range instead of AM62’s `0x4700` range), while peripheral classes and macro structure stay the same. Integration role: selected by `k3-psil.c` when the SoC family matches `AM62AX`. Study note: compare against `am62.c` to spot SoC-specific thread-ID deltas rather than behavioral changes.
