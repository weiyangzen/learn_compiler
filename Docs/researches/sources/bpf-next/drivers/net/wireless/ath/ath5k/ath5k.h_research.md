# Research: sources/bpf-next/drivers/net/wireless/ath/ath5k/ath5k.h

Source group: `group-002746-d6bdfd0402b2`
Grouped report: `Docs/researches/groups/group-002746-d6bdfd0402b2_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath5k/ath5k.h`
- Purpose: central ath5k driver contract. It defines chip IDs, register-access helpers, protocol/queue/rate enums, core state structs, capability flags, tuning constants, and nearly all cross-file function prototypes.
- Important symbols: `struct ath5k_hw` is the driver’s main runtime object, combining PCI/MMIO handles, mac80211 state, DMA descriptor pools, TX/RX queues, beacon state, ANI/calibration state, EEPROM-derived capabilities, TX power tables, and version-specific function pointers (`ah_setup_tx_desc`, `ah_proc_tx_desc`, `ah_proc_rx_desc`). `struct ath5k_txq`, `struct ath5k_tx_status`, `struct ath5k_rx_status`, `struct ath5k_capabilities`, `struct ath_bus_ops`, and the interrupt/queue/power/bandwidth enums are the other core interfaces.
- Dependencies/config: pulls in Linux PCI/MMIO/mac80211/cfg80211 types plus local `desc.h`, `eeprom.h`, `debug.h`, `ani.h`, and common Atheros definitions from `../ath.h`. AHB vs PCI register access is selected by `CONFIG_ATH5K_AHB`; big-endian descriptor swapping is selected by `__BIG_ENDIAN`; debug channel table sizing depends on `CHAN_DEBUG`.
- Integration role: every implementation file here depends on this header for hardware register access (`ath5k_hw_reg_read/write`, `AR5K_REG_*`), queue/rate/status layouts, and shared tunables such as retry counts, beacon intervals, calibration periods, and power defaults.
- Risks: very large monolithic header with many hardware magic values; several macros assume an in-scope variable named `ah` (`AR5K_TXPOWER_*`); `DECLARE_BITMAP(status, 4)` is paired with `ATH_STAT_RESET = 4`, so the logical bit count and named indices do not line up cleanly; hardware-tuning defaults are scattered as preprocessor constants, making behavior audit harder.
- Study notes: start from `struct ath5k_hw`, then trace its function pointers into `desc.c`, lifecycle into `attach.c`/`base.c`, and capabilities into `caps.c`. The header already reveals the driver architecture: MMIO helpers -> EEPROM/capability discovery -> DMA/descriptor engine -> mac80211 integration.
