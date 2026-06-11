# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/htc_drv_init.c

Source group: `group-002762-2abde67ff459`
Grouped report: `Docs/researches/groups/group-002762-2abde67ff459_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/htc_drv_init.c`
Purpose: module/bootstrap layer for the `ath9k_htc` USB/HTC driver. It exposes module parameters, builds the `ath_hw`/`ath9k_htc_priv` state, wires register access through WMI, connects HTC services, and registers the device with mac80211.

- Important symbols/config:
  - Module params: `ath9k_debug`, `htc_modparam_nohwcrypt`, `ath9k_htc_btcoex_enable`, `ath9k_ps_enable`, `htc_use_dev_fw`, optional LED blink config.
  - Power-save adapter ops: `ath9k_htc_ps_ops` bridges generic ATH power calls to HTC-specific wake/restore functions.
  - Register transport hooks: `ath9k_regread`, `ath9k_multi_regread`, `ath9k_regwrite*`, `ath9k_reg_rmw*` populate `ah->reg_ops`, so all `REG_*` macros in `hw.c` route over WMI/firmware instead of MMIO.
  - USB bus hooks: `ath9k_usb_bus_ops` supplies cache-size and EEPROM read behavior for the USB variant.
  - Capability setup: `ath9k_set_hw_capab()` fills mac80211/wiphy feature bits, interface combinations, headroom, antennas, and bands from EEPROM/hardware caps.

- Dependencies/integration:
  - Consumes HTC host services from `htc_hst.c` via `htc_connect_service()`/`htc_init()`.
  - Uses `hw.c`/`hw.h` core initialization via `ath9k_hw_init()`, queue setup, capability probing, and reset/power APIs.
  - Registers `ath9k_htc_ops` from `htc_drv_main.c` into `ieee80211_alloc_hw()`.
  - RX/TX subsystems come from `htc_drv_txrx.c`.

- Notable flow:
  - `ath9k_htc_probe_device()` allocates mac80211 hw, waits for firmware target ready, initializes WMI, binds HTC services, initializes device state, then marks `priv->initialized = true`.
  - `ath9k_init_htc_services()` maps WMI/BEACON/CAB/UAPSD/MGMT/data ACs to HTC endpoints and sets firmware credits differently for AR7010 vs others.
  - `ath9k_init_firmware_version()` enforces minimum FW version and toggles `HTC_FWFLAG_NO_RMW` for older firmware, changing later register-write behavior.

- Risks/study notes:
  - `ath9k_multi_regread()` uses fixed local arrays of 8 entries and does not validate `count`; safe use depends on callers never exceeding 8.
  - Buffered register writes/RMW use atomic nesting counters plus mutex-protected flushes; read this together with `hw.h`’s `REG_*` macros to understand how large init/reset sequences are batched over firmware.
  - Error unwinding is layered and important: partial failures after WMI/HTC setup deallocate URBs/WMI before freeing hw.
