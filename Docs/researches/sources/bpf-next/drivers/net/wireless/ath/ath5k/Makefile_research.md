# Research: sources/bpf-next/drivers/net/wireless/ath/ath5k/Makefile

Source group: `group-002745-93b4d31b5abd`
Grouped report: `Docs/researches/groups/group-002745-93b4d31b5abd_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath5k/Makefile`
Purpose: build manifest for ath5k, assembling the core driver and conditionally adding debug/AHB/PCI objects.

Important symbols/configuration:
- Core object list: `caps.o`, `initvals.o`, `eeprom.o`, `gpio.o`, `desc.o`, `dma.o`, `qcu.o`, `pcu.o`, `phy.o`, `reset.o`, `attach.o`, `base.o`, `led.o`, `rfkill.o`, `ani.o`, `sysfs.o`, `mac80211-ops.o`.
- Conditional objects:
  - `debug.o` via `CONFIG_ATH5K_DEBUG`
  - `ahb.o` via `CONFIG_ATH5K_AHB`
  - `pci.o` via `CONFIG_ATH5K_PCI`
- `CFLAGS_base.o += -I$(src)` gives `base.o` an explicit include path adjustment.
- Final linkage: `obj-$(CONFIG_ATH5K) += ath5k.o`.

Dependencies:
- Bound directly to the Kconfig symbols in the sibling `Kconfig`.

Integration role:
- Defines which transport/backend code is present in a given kernel build and ensures ANI is always part of ath5k core.

Risks:
- `base.o`’s special include path suggests include-path sensitivity; refactors around local headers should preserve this.
- Bus support is not abstractly auto-detected; it is compile-time selected.

Study notes:
- This is the quickest inventory of ath5k’s internal module split.
