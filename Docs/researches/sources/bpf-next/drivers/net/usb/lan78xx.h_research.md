# Research: sources/bpf-next/drivers/net/usb/lan78xx.h

Source group: `group-002709-dbbd9dcec761`
Grouped report: `Docs/researches/groups/group-002709-dbbd9dcec761_research.md`

## `sources/bpf-next/drivers/net/usb/lan78xx.h`
- Purpose: hardware ABI header for LAN78xx register map, bitfields, USB vendor requests, TX/RX framing metadata, WoL/OTP/EEPROM constants, and MAC/PHY control definitions used throughout `lan78xx.c`.
- Important symbols/config: `USB_VENDOR_REQUEST_*` define control transfers; `TX_CMD_A/B` and `RX_CMD_A/B/C` describe on-wire USB buffer metadata; register offsets such as `MAC_CR`, `MAC_RX`, `FCT_*`, `WUCSR*`, `OTP_*`, `INT_EP_CTL`, `DP_SEL` underpin nearly every driver operation.
- Dependencies: consumed directly by `lan78xx.c`; macros encode device register semantics rather than invoking external helpers. It also exposes array sizes like `DP_SEL_VHF_HASH_LEN`, `DP_SEL_VHF_VLAN_LEN`, `NUM_OF_MAF`, `NUM_OF_WUF_CFG`.
- Integration role: acts as the driver’s binary contract with firmware/hardware. It centralizes chip IDs (`ID_REV_CHIP_ID_*`) and is essential for interpreting USB control responses, composing TX/RX command words, and programming dataport/OTP/WoL blocks.
- Risks: duplicated defines exist (`GPIO_CFG1_GPIOD6_`, `PHY_DEV_ID_REV_SHIFT_` repeated), which is harmless if identical but is a maintenance smell; many bit names are hardware-specific and easy to misuse without reading call sites; subtle masks/shifts matter for endian-safe control path code.
- Study notes: read this alongside `lan78xx_reset()`, `lan78xx_fill_tx_cmd_words()`, `lan78xx_rx()`, and WoL helpers to see which fields are operationally important versus merely documented.
