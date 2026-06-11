# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192se/sw.c

Source group: `group-002872-7f9dad40de04`
Grouped report: `Docs/researches/groups/group-002872-7f9dad40de04_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192se/sw.c`
Purpose: software-side initialization and module registration for the RTL8192SE PCI driver.

Important symbols/configuration:
- `rtl92s_init_aspm_vars()` seeds PCIe ASPM policy knobs in `struct rtl_pci`.
- `rtl92se_fw_cb()` is the async firmware-load completion path for `rtlwifi/rtl8192sefw.bin`.
- `rtl92s_init_sw_vars()` initializes DM defaults, RX config (`RCR_*`), IRQ masks (`IMR_*`), power-save policy, firmware buffer allocation, and async firmware request.
- `rtl8192se_hal_ops` wires this chipset into generic rtlwifi callbacks.
- `rtl92se_hal_cfg` maps rtlwifi abstract register IDs to 8192SE register constants and security/interrupt/rate capabilities.
- Module metadata exposes PCI IDs and module params (`swenc`, `ips`, `swlps`, `fwlps`, `aspm`, debug knobs).

Dependencies:
- Tied to rtlwifi core types and callbacks from `wifi.h`, `core.h`, `pci.h`, plus chip-local `phy`, `dm`, `fw`, `hw`, `trx`, `led`.
- Uses kernel firmware API and module macros.

Integration role: this is the chip binding layer that plugs RTL8192SE into the common rtlwifi PCI framework.

Risks:
- Firmware loading is async; consumers must respect `firmware_loading_complete`.
- `rtl92se_is_tx_desc_closed()` ignores its `index` parameter and checks `ring->idx`, so callers must match that behavior.
- RX acceptance mask is permissive (`RCR_ACRC32`, `RCR_AICV`, PHY status capture), which is intentional for driver processing but increases descriptor churn.

Study notes: `rtl92se_hal_cfg.maps[]` is the quickest way to understand how generic rtlwifi operations land on 8192SE hardware.
