# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/arc_farm_kdma_regs.h

Source group: `group-001001-34fcbb936350`
Grouped report: `Docs/researches/groups/group-001001-34fcbb936350_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/arc_farm_kdma_regs.h`
MMIO addresses for the `ARC_FARM_KDMA` `DMA_CORE` block. It lays out global configuration, read/write channel tuning, error reporting, runtime status, debug, power-loopback, address compare/masking, and APB enable registers. Dependency is direct on `arc_farm_kdma_masks.h` for bit meanings, and indirect on the context/AXUSER headers for programming actual work. Integration role is the engine-level control surface around the KDMA datapath. Study note: the address map is segmented by function (`0x...000` config, `0x...300` errors, `0x...380` status, `0x...700` debug/power, `0x...E1C+` L2H/APB), which helps navigate write/read sites.
