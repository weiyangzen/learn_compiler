# Chunk Research: chunk_9423770698db_0002

Source path: `sources/linux/drivers/net/wireless/intel/ipw2x00/ipw2200.c`
Line range: 9594-11969

## Scope

This chunk covers the final driver-facing section of `ipw2200.c`: private Wireless Extensions controls, wireless statistics, netdev transmit plumbing, promiscuous/radiotap support, ethtool hooks, IRQ entry, deferred work setup, security and rate configuration, regulatory geography tables, device up/down lifecycle, cfg80211/wiphy band registration, PCI probe/remove/PM/shutdown, driver init/exit, and module parameters.

The requested range starts in the middle of the `ipw_wx_set_wireless_mode()` declaration. The function name and `static int` line are immediately before the chunk at line 9593; the body and behavior are visible in this chunk.

## APIs And Entry Points

- `ipw_wx_set_wireless_mode()` body, visible from line 9594, validates private `set_mode` input against `IEEE_MODE_MASK`, rejects 802.11a on non-`IPW_2915ABG` adapters, updates `priv->ieee->mode`, `freq_band`, `modulation`, and `abg_true`, rebuilds supported rates, disassociates/reassociates, sends supported rates, and updates band LEDs.
- `ipw_wx_get_wireless_mode()` reports `priv->ieee->mode` as a padded private ioctl string such as `802.11bg (6)` and sets `wrqu->data.length`.
- `ipw_wx_set_preamble()` and `ipw_wx_get_preamble()` expose private preamble control through `CFG_PREAMBLE_LONG`; switching to long preamble triggers disassociation/reassociation.
- Optional `ipw_wx_set_monitor()` under `CONFIG_IPW2200_MONITOR` toggles monitor netdev type (`ARPHRD_IEEE80211_RADIOTAP`, `ARPHRD_IEEE80211`, or `ARPHRD_ETHER`), schedules adapter restart on mode transitions, and applies a requested channel.
- `ipw_wx_reset()` schedules `adapter_restart`; `ipw_wx_sw_reset()` performs `ipw_sw_reset(priv, 2)`, frees/reloads firmware via `ipw_adapter_restart()`, reapplies software RF-kill state, disables WEP through `libipw_wx_set_encode()`, and reassociates when RF-kill is clear.
- `ipw_wx_handlers[]`, the private ioctl enum, `ipw_priv_args[]`, `ipw_priv_handler[]`, and `ipw_wx_handler_def` bind standard WE ioctls, private commands, private argument metadata, and `ipw_get_wireless_stats()` into the netdev wireless handler table.
- `ipw_get_wireless_stats()` backs `/proc/net/wireless` and `SIOCGIWSTATS`; it returns invalid zeroed quality values when not associated and populated quality/RSSI/noise/missed-beacon/retry/undecryptable counters when associated.
- `init_sys_config()` initializes `struct ipw_sys_config` defaults, clamps the global `antenna` module parameter, and controls host filtering/decryption, CRC, noise stats, CTS-to-self, Bluetooth collision threshold, and silence threshold.
- `ipw_net_open()` and `ipw_net_stop()` simply start and stop the transmit queue.
- `ipw_tx_skb()` is the low-level libipw TX callback implementation. It transforms a `struct libipw_txb` into a firmware TFD, maps payload chunks for DMA, advances the TX queue write pointer, and stops the netdev queue when space falls below the high watermark.
- `ipw_net_is_queue_full()` reports TX queue pressure to libipw, selecting a QoS queue when `CONFIG_IPW2200_QOS` is enabled.
- Optional `ipw_handle_promiscuous_tx()` mirrors outbound frames to the radiotap monitor interface according to `priv->prom_priv->filter`.
- `ipw_net_hard_start_xmit()` is installed as `priv->ieee->hard_start_xmit`; it serializes TX with `priv->lock`, optionally mirrors TX to radiotap, calls `ipw_tx_skb()`, and turns on the activity LED on successful acceptance.
- `ipw_net_set_multicast_list()` is an empty multicast hook. `ipw_net_set_mac_address()` validates a new Ethernet address, marks `CFG_CUSTOM_MAC`, updates `priv->mac_addr`, and schedules adapter restart.
- Ettool hooks include `ipw_ethtool_get_drvinfo()`, `ipw_ethtool_get_link()`, `ipw_ethtool_get_eeprom_len()`, `ipw_ethtool_get_eeprom()`, `ipw_ethtool_set_eeprom()`, and `ipw_ethtool_ops`.
- `ipw_isr()` is the shared PCI IRQ top half: it validates interrupt ownership, disables further device interrupts, acknowledges masked INTA bits, stores `priv->isr_inta`, schedules `irq_tasklet`, and returns `IRQ_HANDLED`.
- Work helpers `ipw_bg_rf_kill()`, `ipw_bg_link_up()`, `ipw_bg_link_down()`, `ipw_bg_up()`, and `ipw_bg_down()` wrap core routines under `priv->mutex`.
- `ipw_setup_deferred_work()` initializes waitqueues, all delayed/workqueue items, the QoS work item when enabled, and the IRQ tasklet.
- `shim__set_security()` copies libipw security deltas into `priv->ieee->sec`, updates privacy/auth capability bits, marks `STATUS_SECURITY_UPDATED`, and loads hardware crypto keys when host encryption is disabled.
- `init_supported_rates()` builds `struct ipw_supported_rates` from current band/modulation state.
- `ipw_config()` sends the post-firmware device configuration sequence: TX power, adapter address, system config, rates, optional RTS threshold, optional QoS activation, random seed, host-complete transition, LED/radio setup, missed-beacon reset, and WEP key programming.
- `ipw_geos[]` is the built-in regulatory geography table. `ipw_set_geo()` chooses an entry from EEPROM country code bytes and falls back to the restricted entry on unknown SKUs.
- `ipw_up()`, `ipw_deinit()`, and `ipw_down()` implement main device lifecycle. They allocate command logging, load firmware/microcode/eeprom, parse MAC/geography, handle RF-kill gates, retry configuration up to `MAX_HW_RESTARTS`, schedule scans, abort scans/disassociate on shutdown, disable interrupts, stop NIC, clear status bits, and control LEDs.
- `ipw_wdev_init()` translates the selected libipw geography into cfg80211 `wiphy` 2.4 GHz/5 GHz bands, channel flags, bitrate tables, cipher suites, device binding, and `wiphy_register()`.
- `card_ids[]`, `MODULE_DEVICE_TABLE()`, `ipw_sysfs_entries[]`, and `ipw_attribute_group` define PCI matching and per-device sysfs exposure.
- Optional promiscuous netdev APIs `ipw_prom_open()`, `ipw_prom_stop()`, `ipw_prom_hard_start_xmit()`, `ipw_prom_alloc()`, and `ipw_prom_free()` create and manage an `rtap%d` radiotap netdev.
- `ipw_netdev_ops` binds normal netdev operations, with TX handed to `libipw_xmit`.
- `ipw_pci_probe()` is the PCI driver probe path; `ipw_pci_remove()` is removal/cleanup.
- `ipw_pci_suspend()`, `ipw_pci_resume()`, `ipw_pci_shutdown()`, `ipw_pci_pm_ops`, `ipw_driver`, `ipw_init()`, `ipw_exit()`, module parameters, `module_exit()`, and `module_init()` form the PCI/module integration.

## Control Flow

Wireless Extension control flow enters through `ipw_wx_handler_def`. Standard WE ioctls dispatch through `ipw_wx_handlers[]`, while private commands dispatch through `ipw_priv_handler[]` according to the private enum and argument metadata. Most private setters take `priv->mutex`, mutate `priv` or `priv->ieee`, then either disassociate/reassociate synchronously or schedule deferred adapter restart work.

TX flow is split between libipw and driver-specific hardware submission. `libipw_xmit` reaches `priv->ieee->hard_start_xmit`, which is assigned to `ipw_net_hard_start_xmit()` during probe. That function takes `priv->lock`, optionally mirrors the frame to the promiscuous radiotap interface, then calls `ipw_tx_skb()`. `ipw_tx_skb()` rejects packets when not associated, chooses a station id in ad-hoc mode or station zero in infrastructure mode, builds the TFD control/header/security/QoS fields, DMA maps payload chunks, updates the queue write pointer register, and may stop the netdev queue.

IRQ flow is intentionally short in the hard IRQ handler. `ipw_isr()` checks `STATUS_INT_ENABLED`, filters shared interrupts by reading `IPW_INTA_RW` and `IPW_INTA_MASK_R`, disables device interrupts, acknowledges owned interrupt bits, records the INTA value, and schedules `irq_tasklet`. The actual interrupt processing is outside this chunk in `ipw_irq_tasklet()`.

Lifecycle flow starts at `ipw_init()`, which registers `ipw_driver` and then creates the driver-level `debug_level` sysfs file. PCI core calls `ipw_pci_probe()` for matched IDs. Probe allocates the libipw netdev/private state, enables PCI and DMA, maps BAR0, initializes work, resets hardware, requests IRQ, installs libipw/netdev/wireless/ethtool hooks, creates sysfs attributes, calls `ipw_up()`, registers cfg80211 wiphy state, registers the netdev, and optionally registers the radiotap netdev. Errors unwind through labeled cleanup blocks.

`ipw_up()` handles resume/probe/restart bring-up. It ages cached networks after suspend, refuses exit-pending state, allocates command log storage if requested, retries firmware load/configuration up to five times, initializes ordinals, restores or parses the MAC address, applies geography, exits early for software or hardware RF-kill, calls `ipw_config()`, and schedules a scan on success. On config failure it calls `ipw_down()` before retrying.

Shutdown/removal flow is layered. `ipw_down()` temporarily sets `STATUS_EXIT_PENDING`, optionally calls `ipw_deinit()`, disables interrupts, preserves only RF-kill/exit bits, stops carrier and NIC, and powers LEDs off. `ipw_pci_remove()` sets exit-pending under the mutex, calls `ipw_down()`, removes sysfs, unregisters netdevs, frees RX/TX queues and command log, synchronously cancels all work items, frees ad-hoc MAC hash entries and error state, releases IRQ/BAR/PCI resources, unregisters wiphy, frees band arrays/libipw, and releases firmware.

PM flow is smaller: suspend calls `ipw_down()`, detaches the netdev, and records suspend time; resume re-disables PCI retry timeout, reattaches the netdev, computes elapsed suspend time for network aging, and schedules `priv->up`. Shutdown calls `ipw_down()` and disables the PCI device.

## State And Data Effects

- `priv->ieee` fields changed here include `mode`, `freq_band`, `modulation`, `abg_true`, security keys/flags/auth/enabled/encrypt/level, RSSI calibration constants, spy flag, libipw callbacks, and cfg80211 `wdev.wiphy` band/cipher/device fields.
- `priv->config` is updated for custom MAC and long preamble. `priv->capability` is updated for shared-key auth and privacy.
- `priv->status` is read and written heavily: association gates statistics/TX, RF-kill gates bring-up/reassociation, `STATUS_SECURITY_UPDATED` records security changes, `STATUS_INIT` marks configured firmware, and `STATUS_EXIT_PENDING` coordinates shutdown and scan rescheduling.
- `priv->sys_config` is initialized and then adjusted for Bluetooth coexistence, promiscuous capture, and ad-hoc broadcast SSID probe behavior before being sent to firmware.
- TX state includes `priv->txq[]`, per-queue `first_empty`, TFD descriptors, `txq->txb[]` ownership, DMA mappings, firmware queue write registers, and netdev queue stop/start pressure.
- Promiscuous state includes `priv->prom_net_dev`, `priv->prom_priv`, radiotap filter bits, monitor netdev type, and system-config accept-all flags.
- Statistics state includes `priv->wstats`, quality/noise/RSSI averages, `average_missed_beacons`, `last_tx_failures`, and libipw undecryptable discard counters.
- EEPROM state is exposed through ethtool. Reads copy from `p->eeprom`; writes update the in-memory EEPROM image and write every byte to `IPW_EEPROM_DATA` via `ipw_write8()`.
- Hardware/PCI state includes PCI command/mastering, 32-bit DMA masks, BAR mapping, PCI retry-timeout config byte in dword `0x40`, IRQ registration, interrupt registers, NIC start/stop, firmware/microcode loading, host-complete transition, and radio/LED commands.
- Workqueue/tasklet state is centralized in `ipw_setup_deferred_work()` and drained in `ipw_pci_remove()`.
- Regulatory state comes from EEPROM country-code matching into `ipw_geos[]`, then cfg80211 channel arrays are allocated and populated with channel frequencies, numbers, max powers, and no-IR/radar flags.
- Module parameters at the end bind global runtime knobs: radio disable, association, ad-hoc creation, LED support, debug level, channel limit, optional radiotap interface, optional QoS controls, network mode, Bluetooth coexistence, hardware crypto, command log size, roaming, and antenna selection.

## Dependencies

- This chunk depends on type and macro definitions from `ipw2200.h`, libipw, cfg80211, PCI, netdev, ethtool, wireless extensions, DMA, workqueue, tasklet, and kernel module APIs.
- Many functions called here are defined earlier in `ipw2200.c`: association/disassociation, scanning, firmware load/reset, queue allocation/free/reclaim, IRQ tasklet processing, LED helpers, statistics gathering/reset, QoS helpers, station table helpers, RF-kill helpers, system/host command senders, hardware crypto key setup, EEPROM parsing, NIC stop/load helpers, and sysfs attribute implementations.
- `ipw_wx_handlers[]` references numerous WE handlers defined before this chunk, including frequency, mode, sensitivity, scan, ESSID, rate, RTS/frag, TX power, retry, encryption, power, spy, genie, MLME, auth, and encode-ext handlers.
- `ipw_wdev_init()` depends on `libipw_get_geo()` returning the geography selected by `ipw_set_geo()` during `ipw_up()`, plus global bitrate arrays `ipw2200_bg_rates`, `ipw2200_a_rates`, and cipher suite data defined outside this range.
- Probe depends on `alloc_libipw()`/`free_libipw()` ownership conventions: `struct ipw_priv` is driver-private memory, while `netdev_priv(net_dev)` is the libipw object assigned to `priv->ieee`.
- TX cleanup depends on reclaim/free logic outside the chunk to unmap DMA chunks and free `libipw_txb` objects after firmware completion.
- The PCI ID table and module aliases depend on PCI core matching. The `0x104f` entry additionally depends on PCI class matching to avoid the documented conflict with `i40e`.
- Optional code paths depend on build-time configuration: `CONFIG_IPW2200_MONITOR`, `CONFIG_IPW2200_RADIOTAP`, `CONFIG_IPW2200_QOS`, and `CONFIG_IPW2200_PROMISCUOUS`.

## Risks And Invariants

- `priv->mutex` is the normal serialization boundary for configuration, up/down, RF-kill work, and link work. `priv->lock` protects TX/RF-kill fast-path state, and `priv->irq_lock` protects interrupt enable/ownership checks. Changes in this area must preserve lock ordering and avoid sleeping while holding spinlocks.
- The requested chunk starts after the first line of `ipw_wx_set_wireless_mode()`. Any per-function merge should restore line 9593 context before treating the declaration as complete.
- `ipw_tx_skb()` assumes `txb->fragments[0]` exists and contains a complete 802.11 header. Header length is derived from frame control and then subtracted from every fragment length; malformed or unexpected TXB layout would corrupt lengths and DMA mapping.
- TX DMA mappings are created without visible `dma_mapping_error()` checks in this chunk. Correctness relies on platform assumptions or cleanup/error handling outside the visible code.
- The fragment coalescing fallback in `ipw_tx_skb()` only runs when `txb->nr_frags` exceeds the TFD chunk limit. If `alloc_skb(GFP_ATOMIC)` fails, the descriptor is still submitted with only the initial chunk count while `tfd->u.data.len` remains the full payload size. This is a visible robustness risk unless upstream libipw fragmentation guarantees make the path unreachable or harmless.
- `ipw_tx_skb()` clears `IEEE80211_FCTL_MOREFRAGS` in the original header before copying it into the TFD. That mutates the TXB header buffer, so consumers must not expect the original fragmentation bit afterward.
- Hardware crypto behavior depends on `txb->encrypted`, `host_encrypt`, `priv->ieee->sec.level`, key sizes, and active key indices being coherent. Incorrect security state can set firmware flags for CCMP/TKIP/WEP incorrectly or request ACK behavior unexpectedly for multicast CCMP.
- `shim__set_security()` updates libipw security fields without taking `priv->mutex` locally. It is installed as a callback, so callers must provide suitable serialization or tolerate concurrent status/security changes.
- `ipw_ethtool_set_eeprom()` writes the full EEPROM image to device memory after copying the requested slice. Access must stay under the mutex and preserve `IPW_EEPROM_IMAGE_SIZE` bounds; misuse can alter persistent/device configuration state.
- `ipw_isr()` disables interrupts and relies on the tasklet to process and re-enable them. Any path that drops or fails to run the tasklet could leave device interrupts disabled.
- `ipw_wdev_init()` allocates channel arrays and registers the wiphy after `ipw_up()` selected geography. Failure cleanup frees channel arrays but does not null the pointers in this chunk; later cleanup paths must avoid double-free after failed init, and successful paths must free exactly once.
- Probe error labels encode ownership order. Moving operations across labels requires updating unwind order for sysfs, IRQ, BAR mapping, PCI regions, PCI enable, wiphy, channel arrays, registered netdevs, and optional promiscuous netdevs.
- `ipw_pci_remove()` unregisters the normal netdev before synchronously cancelling work. Because earlier removal sets `STATUS_EXIT_PENDING` and calls `ipw_down()`, queued work should be inert, but any worker using `priv->net_dev` after unregister would be sensitive to this ordering.
- Suspend and shutdown call `ipw_down()` without the local mutex wrapper used by most other paths in this chunk. Correctness depends on PM/core serialization and absence of racing driver operations.
- Regulatory channel data is static and comments warn it is tested only for specific Intel adapters/geographies. Changing `ipw_geos[]` affects both firmware behavior and cfg80211-advertised bands.
- `ipw_prom_open()` and `ipw_prom_stop()` call `ipw_send_system_config()` after directly changing `priv->sys_config` and do not take `priv->mutex` inside the functions. Netdev open/stop serialization must be enough or external locking is required.

## Unresolved Cross-Chunk References

- The first line of `ipw_wx_set_wireless_mode()` is outside the requested range at line 9593.
- All standard WE handlers referenced by `ipw_wx_handlers[]` are defined earlier and need earlier chunks to describe their validation, locking, and state changes.
- Core firmware command helpers, queue helpers, scan/association helpers, RF-kill helpers, LED helpers, QoS helpers, station-table helpers, and sysfs attribute implementations are outside this chunk.
- `struct ipw_priv`, `struct ipw_prom_priv`, `struct ipw_sys_config`, TFD layout definitions, status/config/capability bits, module-parameter globals, and register constants are declared outside this chunk, mostly in `ipw2200.h` or earlier file sections.
- RX processing and interrupt bottom-half behavior are unresolved here; `ipw_isr()` only schedules `ipw_irq_tasklet()`.
- TX reclaim/unmap semantics are outside this chunk, so DMA lifetime and `txq->txb[]` cleanup are inferred but not proven here.
- `ipw_load()`, `ipw_sw_reset()`, `ipw_adapter_restart()`, `ipw_down()` callers before this chunk, and firmware image ownership are only partially visible.
- The final per-file module metadata such as description, license, firmware names, and author appear before this chunk; this range contains only the later module parameters and init/exit wiring.
