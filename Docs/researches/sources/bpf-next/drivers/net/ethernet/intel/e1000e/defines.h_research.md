# Research: sources/bpf-next/drivers/net/ethernet/intel/e1000e/defines.h

Source group: `group-002480-d09f182abeb0`
Grouped report: `Docs/researches/groups/group-002480-d09f182abeb0_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/e1000e/defines.h`

Purpose: central register-bit, mask, timeout, descriptor, PHY/NVM, and feature constants used across the driver.

Important symbols/configuration:
- Core control/status bits: `E1000_CTRL_*`, `E1000_STATUS_*`, `E1000_RCTL_*`, `E1000_TCTL_*`, `E1000_RFCTL_*`
- NVM/flash control: `E1000_EECD_*`, `E1000_NVM_*`, `NVM_*`, `NVM_SUM`
- Semaphore/ownership: `E1000_SWSM_*`, `E1000_SWSM2_LOCK`, `E1000_EXTCNF_CTRL_MDIO_SW_OWNERSHIP`
- SerDes/autoneg: `E1000_TXCW_*`, `E1000_RXCW_*`, `E1000_SCTL_*`, `AN_RETRY_COUNT`
- Interrupt definitions: `E1000_ICR_*`, `E1000_IMS_*`, `IMS_ENABLE_MASK`, `IMS_OTHER_MASK`
- PHY IDs and PHY register constants: `IGP01E1000_I_PHY_ID`, `M88E1111_I_PHY_ID`, `BME1000_E_PHY_ID_R2`, `M88E1000_*`, `GG82563_*`
- Timeouts and polling constants: `MASTER_DISABLE_TIMEOUT`, `PHY_CFG_TIMEOUT`, `MDIO_OWNERSHIP_TIMEOUT`, `AUTO_READ_DONE_TIMEOUT`, `E1000_FLASH_UPDATES`
- Error codes: `E1000_ERR_*`

Dependencies:
- Pure macro header; consumed by nearly every implementation file through `hw.h`.

Integration role:
- This is the numeric ABI between driver source and device registers. It also standardizes cross-file semantic names for NVM words, descriptor layout bits, and PHY capabilities.

Risks:
- Many fields are overloaded by hardware generation; same register family may not mean the same thing everywhere.
- Some values are literal bitfields without explanatory enums, making accidental misuse easy.
- Driver correctness depends on these constants matching silicon docs exactly.

Study notes:
- For 82571 research, focus on `SWSM`, `EECD`, `TXDCTL`, `TARC`, `RFCTL`, `GCR/GCR2`, `POEMB`, `RXCW/TXCW`, and NVM constants.
