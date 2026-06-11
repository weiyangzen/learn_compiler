# Research: sources/bpf-next/sound/soc/intel/keembay/kmb_platform.h

Source group: `group-004363-199f35d3c822`
Grouped report: `Docs/researches/groups/group-004363-199f35d3c822_research.md`

## `sources/bpf-next/sound/soc/intel/keembay/kmb_platform.h`
Purpose: register map, bit definitions, and driver-private structs for the KeemBay audio driver.

Important symbols/configuration: register offsets like `IER`, `TER(x)`, `I2S_DMACR`, bit helpers such as `ISR_TXFE`, `CLOCK_PROVIDER_MODE`, `COMP1_FIFO_DEPTH(r)`, plus `struct i2s_clk_config_data` and `struct kmb_i2s_info`.

Dependencies/integration: consumed entirely by `kmb_platform.c`. DMAengine fields are embedded directly in `struct kmb_i2s_info`.

Risks/study notes: the header codifies the hardware contract, including fixed maxima like `MAX_ISR = 4` and multichannel capability constants. `kmb_i2s_info` mixes clocking, DMA, and PIO state, so lifecycle bugs in the C file tend to surface through this shared state object.
