## `sources/bpf-next/drivers/net/wireless/realtek/rtl8xxxu/8723b.c`
Purpose: chip-specific support for the RTL8723BU inside the generic `rtl8xxxu` mac80211 USB driver. This file contributes static register/RF initialization tables, power sequencing, efuse parsing, firmware selection, PHY/RF calibration, coexistence/antenna control, RSSI interpretation, LED control, and the final `rtl8723bu_fops` vtable that binds 8723BU behavior into the common core.

Important symbols/configuration:
- Static init tables:
  - `rtl8723b_mac_init_table`: byte writes for MAC register bring-up.
  - `rtl8723b_phy_1t_init_table`: baseband/PHY 1T setup.
  - `rtl8xxx_agc_8723bu_table`: AGC programming sequence.
  - `rtl8723bu_radioa_1t_init_table`: RF path A init values.
- Chip discovery and provisioning:
  - `rtl8723bu_identify_chip()` sets `chip_name`, path counts, multifunction flags, vendor decode, ROM revision, and USB endpoint layout.
  - `rtl8723bu_parse_efuse()` validates efuse ID `0x8129`, copies MAC address, and populates per-group TX power indexes/deltas plus crystal cap.
  - `rtl8723bu_load_firmware()` selects `rtl8723bu_bt.bin` vs `rtl8723bu_nic.bin` depending on `enable_bluetooth`.
- Bring-up/runtime:
  - `rtl8723bu_power_on()`, `rtl8723bu_power_off()`, `rtl8723bu_active_to_emu()`, `rtl8723b_emu_to_active()` implement device state transitions.
  - `rtl8723bu_init_phy_bb()`, `rtl8723bu_init_phy_rf()` apply BB/RF setup and RF lock calibration.
  - `rtl8723b_set_tx_power()` programs CCK/OFDM/MCS AGC registers from efuse-derived indices.
- Calibration/coexistence:
  - `rtl8723bu_phy_iq_calibrate()` and helpers perform repeated IQK runs, compare candidates, and program correction matrices.
  - `rtl8723b_enable_rf()` mixes RF enable with BT coexistence state, H2C commands, antenna path switching, and coexistence tables.
- Integration anchor:
  - `struct rtl8xxxu_fileops rtl8723bu_fops` advertises all chip hooks plus capabilities like `has_s0s1`, `has_tx_report`, `supports_ap`, descriptor sizes, page layout, and MAC init table.

Dependencies:
- Heavy reliance on common infrastructure from `rtl8xxxu.h`/`regs.h`: register constants, efuse/layout structs, H2C command structs, RF helpers, calibration helpers, USB endpoint configuration, RX/TX descriptor parsing, and common power/firmware routines.
- Linux kernel helpers/macros used throughout: `BIT()`, `u32_get_bits()`, `u8_get_bits()`, `strscpy()`, `ether_addr_copy()`, `memcpy()`, `mdelay()/msleep()/udelay()`, `dev_*()` logging.
- Bluetooth coexistence is integrated via shared registers and H2C commands, not isolated in a separate module here.

Integration role:
- This file is the 8723BU specialization layer under the `rtl8xxxu` umbrella. The common driver core owns control flow; this file supplies the chip-specific behavior and immutable register programming sequences via `rtl8723bu_fops`.
- It also bridges USB/Wi-Fi common code with 8723BU-specific coexistence quirks, antenna routing, and calibration logic.

Risks:
- Register programming is dominated by magic constants and vendor-derived sequences; correctness depends on exact ordering and hidden hardware assumptions.
- Several comments explicitly note uncertainty or vendor-driver behavior without full explanation (`0x0790`, package-type bits, antenna switch values), so maintenance risk is high.
- Timeouts in power-state polling return `-EBUSY`; failures here likely leave hardware partially initialized.
- Path B support is effectively absent despite some scaffolding; code warns that 2T is unsupported.
- IQK candidate selection code reads all `result[i]` rows in a loop just before using only the chosen candidate; that loop appears informational/no-op and is easy to misread during future edits.
- Kconfig says no power management/40 MHz support, but this file still contains complex state transitions and HT20/HT40 TX power handling; capability assumptions should be checked against core behavior, not this file alone.

Study notes:
- Read `rtl8723bu_fops` first to map what the core expects from a chip backend.
- Then trace bring-up in this order: `identify_chip` -> `load_firmware` -> `power_on` -> `init_phy_bb` -> `init_phy_rf` -> `enable_rf`.
- For RF quality/calibration work, focus on `rtl8723bu_phy_iq_calibrate()` and its helpers; they are the most algorithmic parts in an otherwise table-driven file.
- For board-specific behavior, efuse parsing plus `set_tx_power()` explain how manufacturing data affects runtime RF settings.

## `sources/bpf-next/drivers/net/wireless/realtek/rtl8xxxu/Kconfig`
Purpose: exposes the `RTL8XXXU` driver and optional untested-device matching to the kernel configuration system.

Important symbols/configuration:
- `config RTL8XXXU`
  - `tristate`: driver may be built-in, module, or omitted.
  - `depends on MAC80211 && USB`
  - `depends on LEDS_CLASS`
  - Help text positions it as a mac80211-based alternative to vendor drivers and lists supported chip families, including RTL8723BU.
- `config RTL8XXXU_UNTESTED`
  - `bool`
  - depends on `RTL8XXXU`
  - enables detection for unverified Realtek USB device IDs.

Dependencies:
- Build-time dependency on `MAC80211`, `USB`, and LED class support.
- `RTL8XXXU_UNTESTED` is purely subordinate to the main driver symbol.

Integration role:
- Controls whether the `rtl8xxxu` object in the Makefile is built and whether additional device detection paths are enabled.
- The help text sets user expectations: limited feature set, coexistence with `rtlwifi`, and module name `rtl8xxxu`.

Risks:
- Help text says the driver lacks 40 MHz channels and power management; if code evolves without updating Kconfig help, user-visible capability documentation may drift.
- `LEDS_CLASS` is mandatory, so deployments without LED support cannot enable the driver even if the core WLAN path would otherwise work.

Study notes:
- Use this file to understand feature gating and supported-build prerequisites before reading the implementation.
- Compare help-text claims against the fileops/capability flags in chip files if researching feature mismatches.

## `sources/bpf-next/drivers/net/wireless/realtek/rtl8xxxu/Makefile`
Purpose: defines the `rtl8xxxu` kernel object and the chip-specific translation units linked into it.

Important symbols/configuration:
- `obj-$(CONFIG_RTL8XXXU) += rtl8xxxu.o`: top-level object is only built when Kconfig enables the driver.
- `rtl8xxxu-y := core.o 8192e.o 8723b.o 8723a.o 8192c.o 8188f.o 8188e.o 8710b.o 8192f.o`
  - `core.o` is the shared implementation.
  - `8723b.o` is the file above, providing RTL8723BU support.
  - Other objects indicate the driver uses one module with per-chip backends rather than separate modules per chipset.

Dependencies:
- Directly tied to `CONFIG_RTL8XXXU` from `Kconfig`.
- Object composition shows compile-time dependency between core code and all included chip backends.

Integration role:
- This is the build-system glue that assembles a single `rtl8xxxu` module from the common core plus selected chip-family source files.
- It implies chip dispatch is runtime-selected within one binary, likely through device ID matching and per-chip fileops.

Risks:
- Every enabled build includes all listed chip backends, so regressions in one chip file can break the shared module build.
- The object list is manual; adding a new chip backend requires touching this file, so omissions here can silently strand implementation files outside the build.

Study notes:
- This file is the fastest way to identify the module’s composition and the set of chip-specific source files worth surveying next.
- Pair it with `rtl8723bu_fops`-style definitions in each chip file to understand the shared backend pattern.
