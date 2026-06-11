# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43legacy/b43legacy.h

Source group: `group-002781-d3a530675995`
Grouped report: `Docs/researches/groups/group-002781-d3a530675995_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43legacy/b43legacy.h`
Purpose: central hardware/driver definition header for legacy chips, containing MMIO/SHM constants, core structures, firmware formats, device state, and lightweight accessors.  
Important symbols/configuration: exhaustive register/flag definitions, legacy rate constants, firmware header/IV formats, `struct b43legacy_phy`, `struct b43legacy_dma/pio`, `struct b43legacy_wl`, `struct b43legacy_wldev`, security key metadata, and debug macros with behavior changing under `CONFIG_B43LEGACY_DEBUG`.  
Dependencies/integration: included almost everywhere; wraps SSB bus access, mac80211 state, firmware bookkeeping, LED/debug/rfkill/PHY embeddings, and compile-time DMA vs PIO selection via `b43legacy_using_pio()`.  
Risks/study notes: this file effectively defines the internal ABI between submodules; many magic offsets are silicon-specific; locking comments are important because code mixes `wl->mutex`, `irq_lock`, tasklets, and workqueues.
