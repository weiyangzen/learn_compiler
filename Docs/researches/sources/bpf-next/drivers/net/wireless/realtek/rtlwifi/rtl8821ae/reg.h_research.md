# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/reg.h

Source group: `group-002878-f58b8a1b9863`
Grouped report: `Docs/researches/groups/group-002878-f58b8a1b9863_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/reg.h`
Purpose: chip register/bitfield catalog for RTL8821AE/RTL8812AE. It defines MAC, BB, RF, efuse, DMA, interrupt, queue, and calibration register addresses and masks consumed across the driver.

Important symbols/configuration:
- MAC/system register map: `REG_SYS_*`, `REG_CR`, `REG_HIMR/HISR`, DMA/queue registers, beacon/EDCA/security/WoWLAN blocks.
- Efuse/eeprom constants: offsets like `EEPROM_MAC_ADDR`, `EEPROM_XTAL_8821AE`, default power/calibration constants, board/channel-plan IDs.
- BB/RF map used heavily by `phy.c`: `RA_LSSIWRITE_8821A`, `RA/RB_PIREAD`, `RRFMOD`, `RADC_BUF_CLK`, `RTXAGC_*`, `RA/RB_TXSCALE`, `RF_CHNLBW`, `RF_APK`, masks like `MASKDWORD`, `RFREG_OFFSET_MASK`, `BMASKRFEINV`.
- Interrupt/status/queue control bits, TSF/beacon fields, RX filter flags, CAM/security bits, and rate masks are all centralized here.

Dependencies/integration:
- This header is the contract between higher-level driver logic and hardware programming.
- `phy.c`, power-sequencing code, and likely MAC/RX/TX/efuse code all depend on these symbolic addresses and masks instead of hardcoding literals.

Risks:
- The file contains duplicated or overlapping definitions (`REG_USB_*`, some bit names, `MAX_MSS_DENSITY_*`, `EEPROM_DEFAULT_LEGACYHTTXPOWERDIFF`), which raises maintenance risk.
- A large portion is flat macro space with few guardrails; typo-level mistakes in consumers can silently hit the wrong register or field.
- Some names are legacy/generic and reused across chips, so semantic drift between chip variants is possible.

Study notes:
- For PHY work, the highest-value clusters are BB/RF pages (`0x800`-`0xeff`), TX AGC blocks, RF register numbers, and efuse offsets.
- This file is best used as a lookup table while tracing `phy.c`; it is not organized by subsystem abstraction, only by hardware register layout.
