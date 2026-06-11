# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43/main.c

Source group: `group-002773-8c694b8dbd75`
Grouped report: `Docs/researches/groups/group-002773-8c694b8dbd75_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/main.c`
Purpose: this is the driver’s central control plane. It binds Broadcom 43xx wireless cores on BCMA/SSB/SDIO, exposes mac80211 callbacks, loads firmware/initvals, manages chip/PHY lifecycle, handles IRQ/workqueue paths, and programs shared memory/MMIO state for channels, beacons, keys, QoS, power save, and statistics.

Important symbols/configuration:
- Module params shape runtime behavior: `bad_frames_preempt`, `fwpostfix`, `hwpctl`, `nohwcrypt`, `hwtkip`, `qos`, `btcoex`, `verbose`, `pio`, `allhwsupport`.
- Static band/rate tables (`__b43_ratetable`, `b43_band_*`, channel tables) define exposed cfg80211 capabilities and are shared across devices.
- Low-level memory helpers (`b43_shm_{read,write}{16,32}`, `b43_ram_write`, `b43_hf_{read,write}`, `b43_tsf_{read,write}`) are the main ABI to on-chip SHM/RAM and firmware flags.
- Security path centers on `b43_key_write`, `b43_key_clear`, `rx_tkip_phase1_write`, and `b43_op_set_key`; QoS path on `b43_qos_*`; beacon/template path on `b43_write_beacon_template`, `b43_update_templates`.
- Lifecycle is split into attach/init/start/stop/exit/restart: `b43_wireless_core_attach`, `b43_wireless_core_init`, `b43_wireless_core_start`, `b43_wireless_core_stop`, `b43_wireless_core_exit`, `b43_chip_reset`.

Dependencies/integration:
- Depends heavily on mac80211/cfg80211 (`ieee80211_ops`, beacons, TX queues, channel/bss config), Linux firmware API, workqueues, IRQ APIs, and bus-specific BCMA/SSB/SDIO helpers.
- Integrates with internal b43 subsystems declared in included headers: PHY implementations, DMA/PIO engines, LED/debugfs/sysfs, xmit logic, and SDIO glue.
- Firmware selection is keyed by visible `core_rev` and `phy->type` in `b43_try_request_fw`; initvals and band-switch initvals are validated and pushed by `b43_write_initvals`.

Risks:
- Many hardware-quirk branches and TODO/FIXME markers indicate incomplete behavior, especially power save, PMQ/AP handling, Bluetooth coexistence disable, and some channel-width handling.
- Several tables and SHM offsets are firmware/ABI sensitive; mismatches can silently break rate, key, or beacon programming.
- AC-PHY support is wired through here, but visible PHY-side AC implementation is minimal, so successful attach does not imply feature-complete operation.
- Restart/error paths are aggressive: DMA fatal errors force PIO fallback and controller restart; firmware watchdog/debug IRQs can also restart.

Study notes:
- Read this file as layers: module/bus tables -> low-level MMIO/SHM helpers -> security/template/QoS helpers -> interrupt and periodic work -> mac80211 ops -> probe/remove.
- The most important state machine is `B43_STAT_UNINIT/INITIALIZED/STARTED` plus `wl->mutex` and `hardirq_lock`; many helpers assume the MAC is suspended or the device is initialized.
- Firmware loading and validation are central to bring-up; many later features branch on `dev->fw.opensource`, `dev->fw.pcm_request_failed`, and `dev->hwcrypto_enabled`.
