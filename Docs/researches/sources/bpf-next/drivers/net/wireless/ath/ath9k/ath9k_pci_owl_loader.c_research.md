# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/ath9k_pci_owl_loader.c

Source group: `group-002759-e4b0fe8b4196`
Grouped report: `Docs/researches/groups/group-002759-e4b0fe8b4196_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/ath9k_pci_owl_loader.c`
- Purpose: standalone PCI driver/module for “Owl emulation devices” that cannot be initialized by early PCI quirks because calibration/init data is only available later from firmware or NVMEM.
- Important symbols/configuration: `struct owl_ctx` tracks the probed PCI device, async completion, work item, and optional NVMEM cell; `ath9k_pci_fixup()` validates EEPROM/calibration data (`AR5416_EEPROM_MAGIC`), ioremaps BAR0, writes register/value pairs, then disables the temporary device; `owl_rescan()` removes and rescans the PCI device so it reappears with the proper product ID.
- Dependencies: uses PCI core, firmware loader, workqueues, NVMEM API, completions, and MMIO helpers. `owl_nvmem_probe()` prefers an NVMEM cell named `"calibration"` and falls back to `request_firmware_nowait()` with an auto-generated filename `ath9k-eeprom-pci-%s.bin`.
- Integration role: this module is a bootstrap shim for boards whose ath9k EEPROM/calibration lives outside standard PCI ROM storage. After fixup it hands control back to the normal ath9k PCI driver via rescan.
- Risks: `ath9k_pci_fixup()` trusts the EEPROM payload format as a sequence of packed `{ reg, low_val, high_val }` records terminated by `~0`; malformed but size-valid data can program arbitrary device registers; `owl_remove()` waits only for `eeprom_load` completion, not explicit work cancellation, so sequencing depends on the completion being signaled early in both async paths.
- Study notes: this file is separate from normal ath9k runtime and is mostly platform enablement. The key flow is `probe -> NVMEM or firmware async load -> MMIO register replay -> PCI remove/rescan`, not ongoing device management.
