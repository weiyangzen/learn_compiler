# Chunk Research: chunk_f36a92646488_0001

Source: `sources/linux/drivers/net/wireless/intel/ipw2x00/ipw2200.c`
Line range: 1-9593

## Scope

This chunk covers the bulk of the Intel PRO/Wireless 2200/2915 driver's private implementation up to the start of `ipw_wx_set_wireless_mode`. It includes module metadata and parameters, register access helpers, sysfs/debug attributes, interrupt tasklet handling, firmware loading, EEPROM access, DMA queue setup, RX processing, scan and association state machines, crypto/QoS support, and most Wireless Extensions handlers.

## APIs And Entry Points

- Module-level declarations expose firmware requirements (`ipw2200-ibss.fw`, optional `ipw2200-sniffer.fw`, `ipw2200-bss.fw`) and define global parameters such as `cmdlog`, `debug`, `default_channel`, `network_mode`, `associate`, `auto_create`, `led_support`, `disable`, `bt_coexist`, `hwcrypto`, `roaming`, `antenna`, and optional monitor/promiscuous/QoS parameters.
- Hardware access APIs are private helpers around MMIO and indirect SRAM/register access: `_ipw_read32`, `_ipw_write32`, `_ipw_read_reg32`, `_ipw_write_reg32`, `_ipw_read_indirect`, `_ipw_write_indirect`, `ipw_set_bit`, and `ipw_clear_bit`.
- Interrupt control APIs are `ipw_enable_interrupts`, `ipw_disable_interrupts`, and internal `__ipw_enable_interrupts` / `__ipw_disable_interrupts`, mediated by `priv->irq_lock` and `STATUS_INT_ENABLED`.
- Host command APIs are centered on `__ipw_send_cmd`, `ipw_send_cmd_simple`, and `ipw_send_cmd_pdu`, with typed wrappers for system config, SSID, adapter address, scan, association, rates, power, RTS/fragment thresholds, retry limits, card disable, random seed, sensitivity, RSN, WEP/TKIP/CCMP, and QoS.
- Sysfs/debug surfaces in this range include driver `debug_level` and device attributes for event/error/cmd logs, optional radiotap interface/filter controls, scan age, LED enable, status/config/nic type, ucode version, RTC, EEPROM delay, direct/indirect register peek helpers, RF kill, speed scan, network stats, and channel listing.
- Firmware and hardware lifecycle APIs in this chunk include `ipw_reset_nic`, `ipw_load`, `ipw_load_ucode`, `ipw_load_firmware`, `ipw_stop_nic`, `ipw_start_nic`, `ipw_init_nic`, `ipw_stop_master`, and firmware DMA command-block helpers.
- DMA queue APIs cover TX queue init/free/reclaim and command submission plus RX queue allocation/reset/restock/replenish/free.
- Network state APIs include scan request/abort helpers, network filtering (`ipw_best_network`, `ipw_find_adhoc_network`), ad-hoc creation/merge/check, association/disassociation/roaming, QoS activation, RX notification handling, RX frame dispatch, and WEXT setters/getters through power management.

## Control Flow

- Firmware load path: `ipw_load` selects firmware by `ieee->iw_mode`, requests and validates the image, allocates/resets RX queue state, disables/acks interrupts, stops and resets the NIC, zeroes SRAM, DMA-loads boot firmware, starts and waits for init-done, loads microcode, stops the NIC, DMA-loads runtime firmware, initializes TX queues, starts the NIC again, handles parity retry, waits for firmware init, reads/copies EEPROM, enables interrupts, replenishes RX buffers, and releases or caches firmware depending on `CONFIG_PM`.
- Interrupt path: `ipw_irq_tasklet` reads and masks interrupt causes, merges cached `priv->isr_inta`, then handles RX transfer by calling `ipw_rx`, host command completion by reclaiming `txq_cmd` and waking `wait_command_queue`, data TX completion by reclaiming the corresponding TX queue, RF kill by clearing association and scheduling down/link work, and fatal firmware errors by capturing logs, clearing init/command state, notifying userspace if encrypted association existed, and scheduling adapter restart.
- Host command path: callers build a `host_cmd` or PDU wrapper, `__ipw_send_cmd` serializes on `STATUS_HCMD_ACTIVE`, optionally records command log data, enqueues a host-command TFD through `ipw_queue_tx_hcmd`, waits up to `HOST_COMPLETE_TIMEOUT` for the command-completion interrupt to clear the status bit, and reports timeout or RF-kill abort.
- Scan flow: WEXT or internal events schedule `request_scan`, `request_direct_scan`, or `request_passive_scan`; `ipw_request_scan_helper` serializes through `priv->mutex`, rejects or queues concurrent/RF-kill/abort-pending scans, builds `ipw_scan_request_ext`, selects active/passive/direct scan types, sends optional SSID commands, submits `IPW_CMD_SCAN_REQUEST_EXT`, marks `STATUS_SCANNING`, and arms `scan_check`. Scan notifications clear scanning state, wake waiters, schedule association/roam/follow-up scans, and emit wireless scan events.
- Association flow: `ipw_associate` filters scan results under `ieee->lock`, optionally creates an ad-hoc network from the free list, and calls `ipw_associate_network`. The association builder updates ESSID/BSSID/channel, auth mode, RSN capabilities, firmware mode, capability/preamble bits, supported rates, system config, sensitivity, QoS, and then submits `IPW_CMD_ASSOCIATE`. Notifications transition `STATUS_AUTH`, `STATUS_ASSOCIATING`, `STATUS_ASSOCIATED`, `STATUS_DISASSOCIATING`, schedule link work, and handle failures.
- Roaming flow: missed beacon notifications call `ipw_handle_missed_beacon`, which may abort scans, disassociate, or mark `STATUS_ROAMING` and request a scan. `ipw_roam` first selects a better matching network and quietly disassociates, then on the second pass reassociates to the stored candidate and clears roaming.
- RX flow: `ipw_rx` consumes RX queue entries up to the firmware read index, syncs DMA, parses `RX_FRAME_TYPE` or `RX_HOST_NOTIFICATION_TYPE`, builds `libipw_rx_stats`, optionally mirrors to promiscuous/radiotap paths, filters network and duplicate data frames, updates RSSI averages and packet counters, dispatches management frames to `libipw_rx_mgt`, dispatches data frames to `libipw_rx`, frees or transfers SKB ownership, unmaps DMA, returns buffers to `rx_used`, and restocks/replenishes queues.
- WEXT control flow in this chunk covers setting/getting frequency, infrastructure/ad-hoc/monitor mode, range, AP BSSID, ESSID, nick, sensitivity thresholds, rates, RTS, TX power/RF kill, fragmentation, retries, scan, legacy encode, and power management. Most setters take `priv->mutex`, update `priv`/`ieee` state, send firmware commands where needed, and trigger disassociation/reassociation or adapter restart when the operating mode changes.

## State And Data

- Global module state: `ipw_debug_level`, module parameters, static rate tables, QoS default parameter tables, optional promiscuous `rtap_iface`, and PM-only cached firmware pointers.
- Main driver state is held in `struct ipw_priv`: status/config bitfields, PCI/MMIO base, netdev/libipw pointers, firmware ordinal table addresses, EEPROM shadow, command log/error log, deferred work items, TX/RX queues, association request/current network/BSSID/ESSID/channel, station table, statistics, quality averages, security and QoS state, scan flags, RF kill flags, LED masks, and WEXT-configurable thresholds.
- Locking uses `priv->mutex` for process/workqueue state transitions, `priv->lock` for status and device interactions in interrupt/tasklet paths, `priv->irq_lock` for interrupt mask/status, `rxq->lock` for RX buffer lists/indexes, and `priv->ieee->lock` for libipw network list and associated network data.
- Firmware-visible state includes SRAM regions, ordinal tables, firmware event/error logs, EEPROM SRAM image, DMA command blocks, TX/RX descriptor rings, station table entries, system config, supported rates, association request structures, QoS parameter sets, and crypto key commands.
- Workqueue state is central: delayed/work items include LED blinking, adapter restart, scan checks/events/requests, RF kill polling, association/disassociation/roaming, system config, QoS activation, ad-hoc checks, merge networks, and RX replenish.

## Dependencies

- Kernel APIs: PCI DMA mapping/pools, firmware loader, workqueues/delayed work, tasklets, spinlocks/mutexes, wait queues, SKBs, netdev stats/carrier/queue APIs, sysfs attributes, module parameters, random bytes, jiffies/time helpers, endian helpers, and wireless extensions.
- Wireless stack dependencies: `libipw` data structures and helpers (`libipw_rx`, `libipw_rx_mgt`, scan result parsing/get-scan, security setters/getters, geo/channel/rate helpers, network lists, QoS data) and cfg80211 wiphy RF-kill reporting.
- Local headers `ipw2200.h` and `ipw.h` define register constants, descriptor formats, firmware command IDs, status/config bits, notification layouts, QoS/security constants, and private structs used heavily throughout this chunk.
- Optional compile-time paths depend on `CONFIG_IPW2200_DEBUG`, `CONFIG_IPW2200_MONITOR`, `CONFIG_IPW2200_PROMISCUOUS`, `CONFIG_IPW2200_RADIOTAP`, `CONFIG_IPW2200_QOS`, and `CONFIG_PM`.
- Later chunks are needed for netdev TX, netdev operations, link-up/down, work initialization, security shim callbacks, final WEXT/private handler tables, PCI probe/remove/suspend/resume/shutdown, module init/exit, and module parameter declarations.

## Risks And Edge Cases

- `ipw_get_fw` returns `-EINVAL` after `request_firmware` without releasing `*raw` on size/corruption validation failure, so callers may leak firmware memory in those error cases unless later cleanup covers the partially returned pointer.
- `ipw_load_firmware` uses `BUG_ON(total_nr > CB_NUMBER_OF_ELEMENTS_SMALL)` after incrementing `total_nr`; oversized firmware chunks can panic the kernel instead of failing gracefully.
- Several paths use `BUG()` / `BUG_ON()` for invalid channel/mode assumptions (`ipw_adhoc_create`, QoS association defaults, WEXT get frequency), which is risky for malformed regulatory/network state.
- `ipw_wx_set_scan` leaves `work` as `NULL` when `wrqu->data.length == sizeof(struct iw_scan_req)` but no direct ESSID flag and no passive type are selected, then unconditionally calls `schedule_delayed_work(work, 0)`.
- `ipw_compatible_rates` appears to copy `network->rates[i]` instead of `network->rates_ex[i]` when an extended mandatory rate is masked, which may insert the wrong rate into the supported-rate list.
- Many sysfs register accessors accept unchecked user-supplied register offsets and use `sscanf`/`simple_strtol`, making them powerful debug knobs with limited validation.
- RX/TX DMA paths rely on careful SKB ownership transfer: `libipw_rx` success nulls `rxb->skb`, while failure keeps it for cleanup; promiscuous copies and net-stats management frames create alternate ownership paths.
- Host command serialization depends on `STATUS_HCMD_ACTIVE` being cleared by interrupt completion, fatal-error handling, or reset. Lost interrupts lead to timeout and manual status clear.
- Scan and association state is split across interrupt, workqueue, and WEXT contexts. The code uses locks, but there are many deferred transitions where stale `STATUS_*` bits or scheduled work ordering can produce duplicate scans, delayed association, or restart loops.
- Hardware crypto handling is subtle: TKIP keeps host MIC/encrypt/decrypt involvement while CCMP/WEP may use firmware keys; `ipw_rebuild_decrypted_skb` mutates SKBs after hardware decrypt based on security level and host decrypt flags.

## Unresolved Cross-Chunk References

- `ipw_wx_set_wireless_mode` starts at line 9593 and continues beyond this chunk; its behavior and the remaining private WEXT handlers must be resolved in the next chunk.
- WEXT handler arrays and private ioctl registration are beyond this range, so this chunk identifies handler implementations but not their final indexing/export surface.
- Netdev open/stop/xmit/queue-full/multicast/MAC-address operations are declared or referenced here but implemented later; TX data path interaction with QoS queue selection is only partially visible.
- Link-up/link-down work, `ipw_config`, `init_supported_rates`, `shim__set_security`, `ipw_up`, `ipw_down`, work setup, PCI probe/remove, PM, shutdown, and module init/exit are outside this chunk and are needed to complete lifecycle analysis.
- `ipw_prom_alloc` / `ipw_prom_free` are forward-declared and sysfs-controlled in this chunk, but their netdev allocation/free behavior appears later.
- The interrupt service routine that schedules `ipw_irq_tasklet` is outside this chunk; this chunk only covers the tasklet's handling logic.
