# Research: sources/bpf-next/drivers/net/wireless/ath/ath5k/reg.h

Source group: `group-002748-c6ddf4853eb2`
Grouped report: `Docs/researches/groups/group-002748-c6ddf4853eb2_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath5k/reg.h`

- Purpose: master ATH5K register map and bitfield catalog for MAC DMA, PCU, QCU/DCU, EEPROM, GPIO, PCI/PCIe, PHY, RF-buffer, power-control, and platform-specific reset blocks across AR5210/5211/5212-era hardware.
- Important symbols/configuration:
  - Version-aware register aliases are pervasive, for example `AR5K_BEACON`, `AR5K_DIAG_SW`, `AR5K_USEC`, `AR5K_RX_FILTER`, `AR5K_PCU`-range addresses, and EEPROM access macros that branch on `ah->ah_version`.
  - QCU/DCU blocks define the queue programming surface consumed by `qcu.c`: `AR5K_QUEUE_TXDP`, `AR5K_QUEUE_CBRCFG`, `AR5K_QUEUE_RDYTIMECFG`, `AR5K_QUEUE_MISC`, `AR5K_QUEUE_STATUS`, `AR5K_QUEUE_DFS_LOCAL_IFS`, `AR5K_QUEUE_DFS_RETRY_LIMIT`, `AR5K_QUEUE_DFS_MISC`, `AR5K_DCU_GBL_IFS_*`.
  - PHY/RF blocks define the programming surface consumed by `phy.c`: `AR5K_PHY_*`, `AR5K_RF_BUFFER*`, PAPD, IQ calibration, spur masks, NF/AGC, TX power tables, and PDADC/PCDAC tables.
  - Comments capture semantic uncertainty, chipset differences, and guessed meanings; that context is part of the practical interface here.
- Dependencies/integration role:
  - Includes `../reg.h`, so this file extends a broader Atheros register/macro layer rather than standing alone.
  - It is the shared ABI between driver logic and device MMIO space; nearly every hardware-facing ATH5K source depends on these offsets and masks matching silicon behavior exactly.
- Risks:
  - Large numbers of aliases reuse the same address for different chips/functions; wrong `ah->ah_version` or radio-family assumptions will program the wrong block.
  - Several comments explicitly mark uncertain meanings, so some names are descriptive conventions rather than authoritative hardware specs.
  - There is at least one visible macro typo risk: `AR5K_RATE_ACKSIFS(_n)` uses `AR5K_RATE_ACKSIFS_BSE`, which is not defined in the visible file.
  - Bitfield packing is dense and error-prone; many masks have paired `_S` shift macros and expect consistent use with `AR5K_REG_SM/MS`.
- Study notes:
  - Read this as a hardware reference, not narrative code. Group it by subsystem: DMA/interrupts, QCU/DCU, PCU, PHY/RF.
  - When tracing behavior in `phy.c` or `qcu.c`, search register names here first; the comments often explain intent or chip-specific caveats that the call sites omit.
