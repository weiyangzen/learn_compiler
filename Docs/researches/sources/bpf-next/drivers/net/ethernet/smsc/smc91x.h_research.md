# Research: sources/bpf-next/drivers/net/ethernet/smsc/smc91x.h

Source group: `group-002651-d283b964690e`
Grouped report: `Docs/researches/groups/group-002651-d283b964690e_research.md`

## `sources/bpf-next/drivers/net/ethernet/smsc/smc91x.h`
- Purpose: hardware definition and access layer for legacy SMSC 91C9x/91C1xx Ethernet chips. It centralizes register offsets/bitfields, platform-specific MMIO access rules, and the driver-private `struct smc_local`.
- Important symbols/configuration: `SMC_in{b,w,l}` / `SMC_out{b,w,l}` abstract bus width and endianness; `SMC_REG()` and banked register macros (`TCR_REG`, `RCR_REG`, `MMU_CMD_REG`, `MII_REG`) encode the LAN91x bank-switching model; `SMC_PUSH_DATA` / `SMC_PULL_DATA` implement FIFO transfers with alignment handling; `SMC_MUST_ALIGN_WRITE()` forces 32-bit writes on fragile buses; `struct smc_local` stores DMA, GPIO, PHY/MII, queued TX skb, bus shift/alignment, and platform data.
- Dependencies: Linux net core types (`sk_buff`, `net_device`, `mii_if_info`), DMA engine APIs on PXA, GPIO descriptors, and architecture-specific MMIO helpers. Behavior changes heavily under `CONFIG_ARM`, `CONFIG_ATARI`, `CONFIG_COLDFIRE`, and `CONFIG_ARCH_PXA`.
- Integration role: this header is effectively part of the driver implementation, not a generic ABI header. Driver C files are expected to use these macros rather than raw `readl`/`writew`, because banking, bus width fallback, and special alignment workarounds live here.
- Risks: macro-heavy design hides side effects and assumes caller locals like `lp`, `ioaddr`, sometimes `dev`; unsupported access paths hard-stop with `BUG()`. PXA DMA helpers busy-wait in IRQ context and rely on exact alignment/fallback behavior. Subtle bank/register mixups can corrupt state, especially where 8/16/32-bit access share overlapping register words.
- Study notes: follow the banked register groups first, then the `SMC_GET_*`/`SMC_SET_*` helpers, then the ARM/PXA special cases. The interesting design point is that data path correctness depends as much on bus quirks as on Ethernet logic.
