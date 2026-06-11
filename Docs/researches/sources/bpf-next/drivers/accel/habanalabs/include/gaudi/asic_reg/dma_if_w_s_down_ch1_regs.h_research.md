# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma_if_w_s_down_ch1_regs.h

Source group: `group-000990-6d49d5e767a3`
Grouped report: `Docs/researches/groups/group-000990-6d49d5e767a3_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma_if_w_s_down_ch1_regs.h`
This file is the south-side channel-1 sibling of the previous header: an auto-generated MMIO map for `DMA_IF_W_S_DOWN_CH1`, with offsets in the `0x4821xx` to `0x482CBx` range. It is another pure register-address contract with no logic.

Its contents repeat the same control planes as the other `DOWN_CH*` files: permission selection; polynomial programming for HBM/SRAM; scrambler and rate limiting; E2E read/write sizing and counters for PCI/HBM paths; non-linear mapping configuration; security/privilege window tables for `AW` and `AR`; hit registers; and RGL tuning/monitoring. The macro set strongly suggests channel-programmable routing and protection behavior with identical programming semantics across channels.

Dependencies are only include guards and the C preprocessor. Integration role is to provide the channel-specific address map that higher-level driver code can swap in when targeting south-side channel 1.

The main risk is mechanical misuse: wrong side, wrong channel, or wrong path (`AW` vs `AR`). Study note: because the file is symmetric with both `W_S_DOWN_CH0` and north-side equivalents, any driver abstraction over channels/sides should be validated carefully against the chosen macro namespace.
