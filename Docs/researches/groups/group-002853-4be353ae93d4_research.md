## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt61pci.h`
- Purpose: hardware contract for the PCI `rt61pci` driver: PCI/RF IDs, CSR/EEPROM/BBP/RF address maps, firmware names, key-table layout, DMA descriptor bitfields, and EEPROM calibration fields.
- Important symbols: `HOST_CMD_CSR`/`MAC_CSR*`/`TXRX_CSR*`/`PHY_CSR*`/`SEC_CSR*`, key entry structs, `TXD_W*` and `RXD_W*` descriptor fields, `FIRMWARE_RT2561*`, `TXPOWER_FROM_DEV`/`TXPOWER_TO_DEV`.
- Dependencies/integration: assumes `FIELD8/16/32`, endian types, `clamp_t`, packed structs, and companion driver code that reads/writes registers and fills descriptors exactly to this ABI.
- Risks/study notes: many semantics are encoded only in comments; some fields are explicitly “guessed” (`BBP_R4` antenna semantics, `RXD_W4_ICV`), so descriptor/register interpretation is fragile. Compare against `rt73usb.h` to see how closely related rt2x00 chips diverge in register layout and descriptor size.

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt73usb.c`
- Purpose: device-specific USB driver logic for RT2571/RT2671: register/RF/BBP access, EEPROM validation, firmware loading, radio init/state changes, crypto key programming, mac80211 hooks, RX/TX descriptor handling, beacon handling, and link tuning.
- Important symbols: `rt73usb_bbp_*`, `rt73usb_rf_write`, `rt73usb_config_*`, `rt73usb_init_registers`, `rt73usb_init_bbp`, `rt73usb_write_tx_desc`, `rt73usb_fill_rxdone`, `rt73usb_probe_hw`, `rt73usb_rt2x00_ops`, `rt73usb_mac80211_ops`, RF tables `rf_vals_*`.
- Dependencies/integration: sits on `rt2x00` core plus `rt2x00usb` transport helpers, mac80211 callbacks, USB vendor requests, EEPROM/BBP/RF definitions from `rt73usb.h`, and Linux firmware loading.
- Risks: heavy reliance on magic register sequences, timing (`udelay/msleep`), and packed on-device formats; hardware crypto/key-slot bookkeeping is manual. Visible bug risk: LED init in `rt73usb_init_eeprom()` appears to reuse `value` from RF type when checking/storing LED mode instead of extracting `EEPROM_LED_LED_MODE`.
- Study notes: good entry points are probe path (`validate_eeprom` -> `init_eeprom` -> `probe_hw_mode`), power/radio path (`set_device_state`/`enable_radio`), and data path (`write_tx_desc`/`fill_rxdone`).

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt73usb.h`
- Purpose: RT73 USB register map and binary layout header; USB variant of the rt2x00 hardware contract.
- Important symbols: RF IDs (`RF5226` etc.), firmware constants (`FIRMWARE_RT2571`, `FIRMWARE_IMAGE_BASE`), MAC/TXRX/PHY/SEC CSR definitions, EEPROM field map, `hw_key_entry`, `hw_pairwise_ta_entry`, and USB descriptor fields (`TXD_W*`, `RXD_W*`).
- Dependencies/integration: consumed directly by `rt73usb.c`; requires core bitfield helpers and exact structure packing/endian handling.
- Risks/study notes: similar naming to `rt61pci.h` hides real hardware differences: beacon SRAM bases, WMM register offsets, firmware base, GPIO bits, and especially descriptor sizes (`6 * __le32` here vs larger PCI descriptors). This file is the authoritative ABI for USB TX/RX formatting.

## `sources/bpf-next/drivers/net/wireless/realtek/Kconfig`
- Purpose: top-level Realtek wireless menu gate.
- Important symbols/config: `config WLAN_VENDOR_REALTEK`, then `source` includes for `rtl818x`, `rtlwifi`, `rtl8xxxu`, `rtw88`, `rtw89`.
- Dependencies/integration: purely Kconfig composition; selecting this menu exposes downstream Realtek driver options.
- Risks/study notes: no runtime logic; useful mainly for tracing where driver build options enter the kernel config tree.

## `sources/bpf-next/drivers/net/wireless/realtek/Makefile`
- Purpose: top-level build dispatch for Realtek wireless drivers.
- Important symbols/config: `obj-$(CONFIG_RTL8180)`, `CONFIG_RTL8187`, `CONFIG_RTLWIFI`, `CONFIG_RTL8XXXU`, `CONFIG_RTW88`, `CONFIG_RTW89`.
- Dependencies/integration: ties Kconfig symbols to subdirectories.
- Risks/study notes: straightforward; use it to locate which subtree owns a given config symbol.

## `sources/bpf-next/drivers/net/wireless/realtek/rtl818x/Kconfig`
- Purpose: Kconfig for legacy `rtl818x` family drivers.
- Important symbols/config: `RTL8180` (PCI), `RTL8187` (USB), both depending on `MAC80211`; `EEPROM_93CX6` selected; hidden `RTL8187_LEDS` auto-enables LED support when possible.
- Dependencies/integration: drives compilation of `rtl818x/rtl8180` and `rtl818x/rtl8187`.
- Risks/study notes: help text documents device coverage and clarifies that Linksys `WUSB54GC-EU v2` belongs here while other revisions do not.

## `sources/bpf-next/drivers/net/wireless/realtek/rtl818x/Makefile`
- Purpose: subdirectory build router for `rtl8180/` and `rtl8187/`.
- Important symbols/config: `obj-$(CONFIG_RTL8180) += rtl8180/`, `obj-$(CONFIG_RTL8187) += rtl8187/`.
- Dependencies/integration: connects `rtl818x` Kconfig choices to concrete driver subtrees.
- Risks/study notes: none beyond build wiring.

## `sources/bpf-next/drivers/net/wireless/realtek/rtl818x/rtl8180/Makefile`
- Purpose: object composition for the PCI `rtl818x_pci` module.
- Important symbols/config: `rtl818x_pci-objs := dev.o rtl8225.o sa2400.o max2820.o grf5101.o rtl8225se.o`, `obj-$(CONFIG_RTL8180) += rtl818x_pci.o`, and `ccflags-y += -I $(src)/..`.
- Dependencies/integration: shows RF backend modules are linked into one driver and that headers are shared one directory up.
- Risks/study notes: RF selection is runtime, not build-time, because multiple backends are always linked.

## `sources/bpf-next/drivers/net/wireless/realtek/rtl818x/rtl8180/dev.c`
- Purpose: main PCI/mac80211 driver for RTL8180, RTL8185, and RTL8187SE: probe/remove, EEPROM parsing, DMA ring management, IRQ handlers, TX/RX path, MAC/ERP/filter config, software beaconing, and RF backend dispatch.
- Important symbols: `rtl8180_table`, rate/channel tables, queue maps, `rtl8180_handle_rx`, `rtl8180_handle_tx`, `rtl8180_tx`, `rtl8180_init_hw`, ring alloc/free helpers, `rtl8180_ops`, EEPROM access helpers, `rtl8180_probe`.
- Dependencies/integration: depends on PCI DMA, mac80211, `eeprom_93cx6`, memory-mapped CSR layout from `rtl8180.h`/`rtl818x.h`, and RF ops from `rtl8225`, `max2820`, `grf5101`, `sa2400`, `rtl8225se`.
- Risks: extensive per-chip-family branching in one file; many register writes are opaque “black magic”; beaconing is software-scheduled instead of hardware-native; RX/TX DMA ownership ordering relies on memory barriers; `desc_err` in `rtl8187se_interrupt()` is function-static, so it is shared across devices.
- Study notes: trace lifecycle in order: `probe` -> `eeprom_read` -> RF detect -> `start` -> ring init -> `init_hw`; then inspect RX/TX descriptor handling and chip-family-specific interrupt paths.

## `sources/bpf-next/drivers/net/wireless/realtek/rtl818x/rtl8180/grf5101.c`
- Purpose: GCT GRF5101 RF frontend implementation for RTL8180-class hardware.
- Important symbols: `grf5101_encode[]`, `write_grf5101`, `grf5101_rf_set_channel`, `grf5101_rf_init`, `grf5101_rf_stop`, `grf5101_rf_calc_rssi`, exported `grf5101_rf_ops`.
- Dependencies/integration: uses `rtl8180_write_phy`, analog parameter helpers, and `priv->channels[].hw_value` prepared by EEPROM parsing in `dev.c`.
- Risks/study notes: register programming is almost entirely magic constants plus sleeps; channel programming mixes BB and RF state, so misordering is easy to break. Useful contrast with `max2820.c` and `rtl8225.c` to understand the common RF ops interface.

## `sources/bpf-next/drivers/net/wireless/realtek/rtl818x/rtl8180/grf5101.h`
- Purpose: tiny declaration header for the GRF5101 backend.
- Important symbols: `GRF5101_ANTENNA`, `extern const struct rtl818x_rf_ops grf5101_rf_ops`.
- Dependencies/integration: consumed by `dev.c` and `grf5101.c`.
- Risks/study notes: no logic; only RF-specific constants and linkage.

## `sources/bpf-next/drivers/net/wireless/realtek/rtl818x/rtl8180/max2820.c`
- Purpose: Maxim MAX2820 RF frontend implementation for RTL8180 hardware.
- Important symbols: `max2820_chan[]`, `write_max2820`, `max2820_rf_set_channel`, `max2820_rf_init`, `max2820_rf_stop`, `max2820_rf_calc_rssi`, exported `max2820_rf_ops`.
- Dependencies/integration: same RF ops contract as other backends; uses EEPROM-derived per-channel TX power and BB register writes from `rtl8180_write_phy`.
- Risks/study notes: init sequence is hardware-script style and lightly documented; power/antenna handling is partly in BB, partly in RF programming. Compare RSSI calculation here with GRF5101/RTL8225 paths; each frontend owns its own signal model.

## `sources/bpf-next/drivers/net/wireless/realtek/rtl818x/rtl8180/max2820.h`
- Purpose: declaration header for MAX2820 support.
- Important symbols: `MAXIM_ANTENNA`, `extern const struct rtl818x_rf_ops max2820_rf_ops`.
- Dependencies/integration: included by driver core and backend.
- Risks/study notes: constant-only header.

## `sources/bpf-next/drivers/net/wireless/realtek/rtl818x/rtl8180/rtl8180.h`
- Purpose: shared internal header for the RTL8180 PCI driver: queue counts, descriptor structs, private state, helper prototypes, and MMIO/PIO access wrappers.
- Important symbols: `rtl8180_tx_desc`, `rtl8180_rx_desc`, `rtl8187se_rx_desc`, `rtl8180_priv`, queue-count macros, RF/BB constants, inline `rtl818x_io*` helpers.
- Dependencies/integration: central ABI between `dev.c` and RF backend files; pulls in broader register layout via `rtl818x.h`.
- Risks/study notes: packed descriptor layouts are hardware-facing and must stay exact; `rtl8180_priv` mixes generic and chip-family-specific state, which explains much of the branching in `dev.c`.

## `sources/bpf-next/drivers/net/wireless/realtek/rtl818x/rtl8180/rtl8225.c`
- Purpose: RTL8225/RTL8225z2 RF frontend support, including raw RF bit-banging, calibration tables, TX-power tables, channel switching, init/stop sequences, and runtime frontend detection.
- Important symbols: `rtl8225_write`/`rtl8225_read`, RX gain and AGC tables, `rtl8225_rf_set_tx_power`, `rtl8225_rf_init`, `rtl8225z2_rf_init`, `rtl8180_detect_rf`, exported ops `rtl8225_ops`/`rtl8225z2_ops`.
- Dependencies/integration: uses `rtl8180_write_phy`, low-level RFPins registers from the main CSR map, EEPROM channel power values, and returns a `rtl818x_rf_ops` consumed by `dev.c`.
- Risks: the heaviest concentration of magic values in this subset; several TODO/FIXME comments indicate uncertain sequencing; detection heuristics rely on readback of RF regs after scripted writes, so clone/revision variance is a likely failure point.
- Study notes: if investigating signal quality or per-channel power behavior, this is the most table-driven RF backend and the main place where CCK/OFDM power policy is encoded.

## `sources/bpf-next/drivers/net/wireless/realtek/rtl818x/rtl8180/rtl8225.h`
- Purpose: small helper/declaration header for RTL8225 support.
- Important symbols: analog parameter constants (`RTL8225_ANAPARAM_*`), `rtl8180_detect_rf()`, and inline `rtl8225_write_phy_ofdm` / `rtl8225_write_phy_cck`.
- Dependencies/integration: wraps `rtl8180_write_phy` with OFDM/CCK-specific formatting and exposes RF detection to `dev.c`.
- Risks/study notes: the inline helpers show that CCK writes are just PHY writes with bit `0x10000` added, which is a useful shortcut when reading the backend init scripts.
