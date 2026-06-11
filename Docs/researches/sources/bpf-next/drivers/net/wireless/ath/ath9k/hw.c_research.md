# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/hw.c

Source group: `group-002762-2abde67ff459`
Grouped report: `Docs/researches/groups/group-002762-2abde67ff459_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/hw.c`
Purpose: core ath9k hardware engine. It handles chip identification, reset/power sequencing, EEPROM/capability discovery, PLL/channel programming, queue/DMA/interrupt initialization, TSF/timer management, GPIO, beacon timing, and general register-level hardware control.

- Important symbols/config:
  - Initialization/reset path: `ath9k_hw_init()`, `__ath9k_hw_init()`, `ath9k_hw_reset()`, `ath9k_hw_chip_reset()`, `ath9k_hw_set_reset_reg()`, `ath9k_hw_setpower()`.
  - Capability/config discovery: `ath9k_hw_read_revisions()`, `ath9k_hw_post_init()`, `ath9k_hw_fill_cap_info()`, `ath9k_hw_init_defaults()`, `ath9k_hw_init_config()`.
  - Channel/PHY plumbing: `ath9k_hw_channel_change()`, `ath9k_hw_init_pll()`, `ath9k_hw_set_clockrate()`, `ath9k_hw_apply_txpower()`, `ath9k_hw_init_global_settings()`.
  - RX/TX/beacon control: `ath9k_hw_setrxfilter()`, `ath9k_hw_beaconinit()`, `ath9k_hw_set_sta_beacon_timers()`, `ath9k_hw_setopmode()`, `ath9k_hw_set_dma()`.
  - TSF/generic timers/GPIO: `ath9k_hw_gettsf64()`, `ath9k_hw_settsf64()`, `ath9k_hw_reset_tsf()`, generic timer alloc/start/stop, GPIO request/get/set helpers.

- Dependencies/integration:
  - Uses the abstract register/bus ops from `hw.h`; on USB/HTC those are backed by WMI register RPCs from `htc_drv_init.c`.
  - Relies on family-specific callbacks attached through `hw-ops.h` wrappers and attach helpers.
  - Feeds capability and timing data upward to the HTC/mac80211 layers.

- Integration role:
  - This is the common hardware substrate shared across PCI and USB/HTC forms; USB-specific behavior mainly appears through bus type checks and alternate register access.
  - Reset logic preserves/restores TSF, applies chip-family workarounds, loads INI tables, recalibrates, restores chainmask/GPIO/LED state, and programs radar/MCI/BT coexistence features when available.
  - Capability fill populates `ath_hw.caps`, chainmasks, RFKill/GPIO properties, autosleep, EDMA/LDPC/DFS/PAPRD/MCI support, etc.

- Risks/study notes:
  - Large amounts of behavior are chip-revision gated; when tracing a bug, always identify `macVersion`, `macRev`, `devid`, and USB vs PCI path first.
  - Register buffering macros (`ENABLE_REGWRITE_BUFFER`, `REGWRITE_BUFFER_FLUSH`, RMW equivalents) materially change execution on HTC because writes become batched WMI commands.
  - Fast channel change (`ath9k_hw_do_fastcc`) has many preconditions and silent fallback to full reset; worth studying if channel switch performance matters.
  - Power/reset code touches many ordering-sensitive registers and delays; changes here are high risk for device bring-up and suspend/resume.
