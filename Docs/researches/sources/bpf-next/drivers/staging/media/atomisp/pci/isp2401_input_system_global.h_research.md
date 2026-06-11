# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp2401_input_system_global.h

Source group: `group-003327-6275293009e2`
Grouped report: `Docs/researches/groups/group-003327-6275293009e2_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp2401_input_system_global.h`
Global schema for ISP2401 input system. It defines higher-level abstractions for input ports, channels, per-channel config blocks, a rich `isp2401_input_system_cfg_t`, and virtual stream structs that bundle image and metadata channels. Dependencies on CSI RX, DMA, ibuf controller, pixel generator, and stream2mmio headers show a more modular architecture than 2400. Risk/study note: many fields are signed `s32`/`s8` for IDs and dimensions, so invalid sentinel values appear to be part of the contract.
