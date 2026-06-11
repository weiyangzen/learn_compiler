# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192se/reg.h

Source group: `group-002872-7f9dad40de04`
Grouped report: `Docs/researches/groups/group-002872-7f9dad40de04_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192se/reg.h`
Purpose: central RTL8192SE hardware definition header. It names MMIO register offsets, RF/BB register addresses, EEPROM/EFUSE offsets, interrupt bits, CAM/security fields, firmware command constants, and rate/power-control bitfields.

Important symbols/configuration:
- Register blocks are grouped by function: system (`REG_SYS_ISO_CTRL`, `REG_SYS_FUNC_EN`), MAC command/control (`CMDR`, `RCR`, `TCR`), FIFO/queue control, security (`REG_RWCAM`, `REG_SECR`), PCIe DMA rings (`THPDA`..`RDQDA`), BB/RF pages (`RFPGA0_*`, `ROFDM*`, `RCCK0_*`, `RF_*`).
- RX/TX control masks drive runtime behavior: `RCR_*`, `TCR_*`, `IMR_*`, `TPPOLL_*`.
- Power/EEPROM constants feed calibration paths: `EEPROM_*`, `EFUSE_*`, `FW_*`, `RF6052_MAX`-adjacent power limits via other headers.
- Many symbolic aliases preserve old naming (`MACIDR0`, `IDR0`, `RPWM`, `PCI_RPWM`).

Dependencies: relies on kernel `BIT()` and shared driver enums/macros from surrounding rtlwifi code.

Integration role: this is the hardware ABI for the rest of `rtl8192se`; `rf.c`, `sw.c`, `trx.c`, and PHY/HW code use these constants to program registers and interpret EEPROM/firmware state.

Risks:
- Duplicated or overlapping definitions can confuse audits (`DBG_PORT`/`DBG_PORT_SWITCH`, repeated `RCR_MXDMA_OFFSET`, `RCR_FIFO_OFFSET`).
- Heavy use of magic numeric register addresses means any chip-revision mismatch is dangerous.
- Firmware command values (`FW_*`) are opaque binary protocol constants; correctness depends on undocumented FW expectations.

Study notes: trace users of `RCR_*`, `IMR_*`, `RFPGA0_*`, `ROFDM*`, and `EEPROM_*` first; they connect most directly to RX/TX behavior and calibration logic.
