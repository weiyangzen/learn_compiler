# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma_if_w_s_down_ch0_regs.h

Source group: `group-000990-6d49d5e767a3`
Grouped report: `Docs/researches/groups/group-000990-6d49d5e767a3_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma_if_w_s_down_ch0_regs.h`
Auto-generated register definitions for `DMA_IF_W_S_DOWN_CH0`, another `RTR_CTRL` block, but rooted at south-side addresses (`0x4811xx` to `0x481CBx`). Structurally it matches the north-side `down_ch0` header almost exactly.

The same major symbol families appear: `PERM_SEL`; HBM/SRAM polynomial tables; scrambler and rate-limiter control for HBM/PCI/SRAM; E2E enablement, sizing, and per-port counters; non-linear SRAM/HBM bank and offset maps; large `RANGE_SEC_*` and `RANGE_PRIV_*` arrays for both `AW` and `AR`; range hit status; and RGL expected-latency/token/bank/watchdog registers. The presence of `NL_HBM_PC_SEL_*` and per-HBM-channel E2E counters suggests this block participates in detailed address-routing and link-validation flows.

Dependencies and integration are the same pattern as other auto-generated ASIC headers: consumers elsewhere in the driver perform actual MMIO accesses. This file’s role is to bind symbolic names to the south write DMA downlink channel-0 hardware layout.

Risks are mostly aliasing and confusion across mirrored blocks. Because the south and north headers differ mainly by prefix and base address, accidental cross-use is plausible in generic code. Study note: the best way to understand it is by pairing it with `dma_if_w_n_down_ch0_regs.h` and observing that the feature surface is mirrored across fabric side, not reinvented.
