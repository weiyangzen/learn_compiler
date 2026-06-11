# Research: sources/bpf-next/drivers/net/wireless/realtek/rtl8xxxu/regs.h

Source group: `group-002858-7d9cb47c08cc`
Grouped report: `Docs/researches/groups/group-002858-7d9cb47c08cc_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtl8xxxu/regs.h`
- Purpose: master register map for `rtl8xxxu` USB Realtek chips, covering MAC/PHY/RF/power/USB/SIE/firmware/interrupt space plus RF6052 radio registers.
- Important symbols: dense `REG_*` address constants and matching bitfields like `REG_SYS_FUNC`, `REG_CR`, `REG_RCR`, `REG_MCU_FW_DL`, `REG_HIMR0/HISR0`, `REG_RESPONSE_RATE_SET`, `REG_BEACON_CTRL`, `REG_CAM_CMD`, USB interrupt bits, and RF6052 `MODE_AG_*`.
- Chip-specific configuration is heavily encoded here: many aliases share addresses across generations (`8723B`, `8192E/F`, `8710B`), and comments mark special access rules such as 8710B register offset remapping and indirect SYSON access.
- Dependencies: relies on kernel bit helpers like `BIT()` and `GENMASK()` from included Linux headers elsewhere; intended to be consumed by low-level MMIO/USB register helpers declared in `rtl8xxxu.h`.
- Integration role: this is the hardware contract for the rest of `rtl8xxxu`; firmware download, RX/TX DMA, beaconing, rate control, EFUSE access, RF programming, LED/GPIO, and coexistence logic all need these constants.
- Risks: same numeric address reused under different names depending on chip, comments note uncertain behavior (“presumably”, “seems to be”), and wrong chip selection would silently program the wrong hardware block.
- Study notes: read by register range rather than alphabetically: `0x0000-0x00ff` system/power, `0x0100-0x02ff` DMA/LLT, `0x0400-0x07ff` protocol/WMAC, `0x0800+` BB/RF, `0xfe00+` USB, then the RF6052 table at the end.
