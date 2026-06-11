# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma_if_w_n_down_ch0_regs.h

Source group: `group-000990-6d49d5e767a3`
Grouped report: `Docs/researches/groups/group-000990-6d49d5e767a3_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma_if_w_n_down_ch0_regs.h`
Auto-generated Gaudi register map for `DMA_IF_W_N_DOWN_CH0`, labeled as `RTR_CTRL`. It is pure ABI data: preprocessor macros mapping symbolic register names to fixed MMIO offsets in the `0x4C11xx` to `0x4C1CBx` range.

Important symbols cluster into clear hardware functions: `PERM_SEL`; HBM/SRAM polynomial tables (`HBM_POLY_H3_*`, `SRAM_POLY_H3_*`); scrambler and rate-limit controls (`SCRAM_*`, `RL_*`); end-to-end checking and traffic counters (`E2E_*`, including PCI/HBM read/write size and per-HBM-channel wrap/count registers); non-linear addressing selectors (`NON_LIN_EN`, `NL_*_BANK_*`, `NL_*_OFFSET_*`, `NL_HBM_PC_SEL_*`); security/privilege range programming for write/read address channels (`RANGE_SEC_*_{AW,AR}`, `RANGE_PRIV_*_{AW,AR}`, `*_HIT_*`); and RGL latency/token/bank watchdog configuration (`RGL_*`).

Dependencies are minimal in-source: include guard plus macro definitions only. Integration is external: low-level habanalabs Gaudi driver code will include this header and pair these offsets with MMIO read/write helpers and separate bitfield definitions. The header is part of the stable hardware contract for north-side write DMA downlink channel 0.

Main risks are misuse rather than logic bugs: no typing, no bitfield metadata, and heavy repetition make wrong-register selection easy. `AW` vs `AR`, `SEC` vs `PRIV`, and HBM/PCI/SRAM families are especially easy to confuse. Study note: treat this as a channel-local register namespace and compare with the sibling `ch1` file to recognize the near-identical layout with only base-address shifts.
