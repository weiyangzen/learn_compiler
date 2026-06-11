# Research: sources/bpf-next/drivers/net/ethernet/intel/e1000e/ich8lan.h

Source group: `group-002481-05a37f00bb06`
Grouped report: `Docs/researches/groups/group-002481-05a37f00bb06_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/e1000e/ich8lan.h`
- Purpose: register/bitfield definition header for the ICH8/PCH-specific implementation in `ich8lan.c`.
- Important symbols/configuration:
  - Flash/NVM register map and protocol constants: `ICH_FLASH_*`, `ICH_CYCLE_*`, `ICH_FLASH_*_TIMEOUT`, sector sizes, signature constants `E1000_ICH_NVM_*`.
  - PCH/firmware coordination bits: `E1000_ICH_FWSM_*`, `E1000_H2ME_*`, `E1000_FWSM_WLOCK_MAC_*`.
  - PHY-page/register addressing helpers: `PHY_PAGE_SHIFT`, `PHY_REG(page, reg)`, many page-specific PHY register aliases like `HV_LED_CONFIG`, `HV_PM_CTRL`, `I217_*`, `I82579_*`.
  - Power and low-power features: ULP (`I218_ULP_CONFIG1_*`), SMBus address/control (`HV_SMB_ADDR`, `CV_SMB_CTRL`), EEE/LPI, K1/PLL, LTR, Rapid Start related PHY registers.
  - Receive address and RAR sizing constants: `E1000_ICH_RAR_ENTRIES`, `E1000_PCH2_RAR_ENTRIES`, `E1000_PCH_LPT_RAR_ENTRIES`.
- Dependencies:
  - Depends on generic driver macros/types from `e1000.h` for things like `BM_PHY_REG`, LED mode values, and `struct e1000_hw`.
- Integration role:
  - Provides the ABI-level contract between the chipset-specific C file and hardware register space. The bit definitions here explain why `ich8lan.c` branches so often by MAC/PHY generation.
- Risks:
  - Many constants are generation-sensitive but share similar names; using a PCH-S/P-T register definition on an older ICH path would silently misprogram hardware.
  - Several masks encode units or field positions that are non-obvious (`*_SHIFT`, encoded LTR scales, EMI register numbers), so mistakes propagate into wrong hardware programming rather than compile failures.
- Study notes:
  - Keep this header open while reading `ich8lan.c`; most “magic values” in the C file resolve here.
  - Group symbols mentally by subsystem: flash/NVM, firmware/manageability, PHY/EEE/K1, ULP/SMBus, address filtering, LTR.
