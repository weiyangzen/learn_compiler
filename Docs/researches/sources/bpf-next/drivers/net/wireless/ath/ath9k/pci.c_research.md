# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/pci.c

Source group: `group-002763-f1b1fb13675c`
Grouped report: `Docs/researches/groups/group-002763-f1b1fb13675c_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/pci.c`
Purpose: PCI transport binding for ath9k. It declares supported device/subsystem IDs, exposes PCI bus ops, handles probe/remove/suspend/resume, configures DMA/IRQ/MSI, and registers the PCI driver.

Important symbols/configuration:
- `ath_pci_id_table[]`: very large mapping of vendor/device/subdevice IDs to `driver_data` quirk bits such as `ATH9K_PCI_BT_ANT_DIV`, `ATH9K_PCI_NO_PLL_PWRSAVE`, `ATH9K_PCI_WOW`, `ATH9K_PCI_AR9565_*`.
- Bus ops: `ath_pci_read_cachesize()`, `ath_pci_eeprom_read()`, `ath_pci_aspm_init()`, packaged in `ath_pci_bus_ops`.
- Probe/remove: `ath_pci_probe()`, `ath_pci_remove()`.
- PM hooks: `ath_pci_suspend()`, `ath_pci_resume()`.
- Registration: `ath_pci_driver`, `ath_pci_init()`, `ath_pci_exit()`.

Dependencies:
- Linux PCI core, DMA mask setup, BAR mapping (`pcim_iomap_regions`), MSI, IRQ registration.
- Common driver entry points `ath9k_init_device()`, `ath9k_deinit_device()`, `ath_isr`, `ath9k_fill_chanctx_ops()`.
- PCIe power-management/register helpers and ath9k ASPM/EEPROM/HW config helpers.

Integration role:
- Concrete instantiation of ath9k for PCI/PCIe devices.
- Supplies EEPROM read callback and ASPM init hook used by common init.
- Feeds `driver_data` quirks into `struct ath_softc`, later consumed in `init.c` platform setup.

Risks:
- The subsystem ID table is operational policy, not metadata; wrong entries change LED polarity, PLL powersave, antenna-diversity, WoW, etc.
- Probe enables MSI optionally before requesting IRQ; interrupt mode affects later hardware interrupt programming.
- ASPM handling has chipset- and BTCOEX-specific side effects, including clearing parent PCIe ASPM bits.

Study notes:
- Follow `driver_data` from this file into `ath9k_init_pcoem_platform()` in `init.c`.
- `ath_pci_eeprom_read()` is the bus-specific backing for calibration reads unless OF/NVMEM override.
- Suspend/resume intentionally only restore PCI-side state; full runtime restart happens elsewhere.
