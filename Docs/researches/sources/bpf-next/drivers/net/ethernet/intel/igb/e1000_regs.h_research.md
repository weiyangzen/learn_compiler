# Research: sources/bpf-next/drivers/net/ethernet/intel/igb/e1000_regs.h

Source group: `group-002514-2e94854208a2`
Grouped report: `Docs/researches/groups/group-002514-2e94854208a2_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/igb/e1000_regs.h`
- Purpose: MMIO register map and register access macros for the `igb` hardware family.
- Important symbols:
  - Core register addresses: `E1000_CTRL`, `E1000_STATUS`, `E1000_EECD`, `E1000_EERD`, `E1000_MDIC`, `E1000_I2CCMD`, queue register macros (`E1000_RDBAL`, `E1000_TDBAL`, etc.), wake/RSS/PTP/thermal registers.
  - Access wrappers: `rd32`, `wr32`, `wrfl`, `array_rd32`, `array_wr32`.
  - `E1000_REMOVED(h)` check protects writes against torn-down BAR mappings.
- Dependencies:
  - Requires `struct e1000_hw` and low-level `igb_rd32`.
  - Depends on Linux MMIO helpers like `writel` and `READ_ONCE`.
- Integration role:
  - Foundational hardware map used throughout NVM, PHY, ethtool, and main datapath code.
  - Queue/register macros encode hardware layout differences between low-numbered queues and extended queue blocks.
- Risks:
  - `wr32`/`rd32` are macro-based and assume a visible local variable named `hw`; misuse outside that convention will break compilation or semantics.
  - Duplicated defines exist (`E1000_RXPBS`, `E1000_THSTAT` appear twice), which is harmless if identical but increases maintenance risk.
  - Queue address macros encode nontrivial address discontinuities; incorrect queue index assumptions can hit wrong BAR offsets.
- Study notes:
  - `wrfl()` is implemented as a status read to flush posted writes, a common pattern in this driver.
  - This file is the best anchor for understanding which subsystems are hardware-managed vs software-bit-banged.
