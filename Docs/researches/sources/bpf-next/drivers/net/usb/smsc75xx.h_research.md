# Research: sources/bpf-next/drivers/net/usb/smsc75xx.h

Source group: `group-002712-9c0d4a2b4422`
Grouped report: `Docs/researches/groups/group-002712-9c0d4a2b4422_research.md`

## `sources/bpf-next/drivers/net/usb/smsc75xx.h`
- Purpose: register/bitfield map for the LAN75xx family, including USB vendor requests, MAC/RX/TX command formats, PHY registers, dataport RAM selectors, EEPROM control, interrupt status, and WoL/filter programming.
- Important symbols/configuration: `TX_CMD_A/B` and `RX_CMD_A/B` define on-wire framing metadata; `PMT_CTL`, `WUCSR`, `WUF_CFGX`, and `WUF_MASKX` drive suspend and wakeup; `RFE_CTL` controls receive filtering/checksum; `DP_SEL`/`DP_CMD`/`DP_DATA` define the dataport abstraction; `MII_ACCESS` and `MII_DATA` back MDIO operations.
- Dependencies: consumed directly by `smsc75xx.c`; relies on kernel integer types and `BIT()`.
- Integration role: this header is effectively the hardware ABI for the driver and centralizes all register offsets/masks needed for reset, data path, EEPROM, PHY, and power management.
- Risks: register programming correctness depends entirely on these masks; naming is dense and easy to misuse; several related bitfields use subtly different suffix conventions.
- Study notes: for code reading, group the macros by subsystem: framing (`TX_CMD_*`, `RX_CMD_*`), PM/WoL (`PMT_CTL`, `WUCSR`, `WUF_*`), filter path (`RFE_CTL`, `DP_SEL_VHF_*`), then PHY/MII.
