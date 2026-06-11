## `sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_csr.h`
- Purpose: central hardware contract for the driver. It defines descriptor bit layouts, firmware version encoding/minimums, PCI IDs, mailbox descriptor format, and the full CSR/register map used by queueing, interrupt, parser/classifier, MAC/PCS/PTP, PCIe, and mailbox code.
- Important symbols/configuration: `CSR_BIT`/`CSR_GENMASK` and `DESC_BIT`/`DESC_GENMASK` normalize 32-bit CSR vs 64-bit descriptor fields; `FW_VER_CODE()` plus `MIN_FW_VER_CODE`, `MIN_FW_VER_CODE_LOG`, `MIN_FW_VER_CODE_HIST` gate firmware features; `FBNIC_QUEUE(n)` and per-queue offsets define the queue ABI; `FBNIC_IPC_MBX()` and mailbox descriptor masks define BAR4 FW messaging.
- Dependencies: kernel bitfield helpers (`GENMASK`, `FIELD_PREP`, `BIT_ULL`), `PAGE_SIZE`, and many users in `fbnic_fw.c`, `fbnic_irq.c`, `fbnic_ethtool.c`, `fbnic_debugfs.c`, and stats code rely on these exact masks/offsets.
- Integration role: all low-level MMIO reads/writes and descriptor decoding are built on this header; it is the shared vocabulary between software rings, firmware mailbox, stats collection, self-tests, and debug output.
- Risks: this file is ABI-like for the device. Any mask/index mistake corrupts descriptor parsing, queue control, or mailbox synchronization. A few computed fragment masks (`FBNIC_BD_*`) are page-size sensitive, so platform assumptions matter.
- Study notes: read it in layers: descriptor formats first, then interrupt/global blocks, then queue registers, then BAR4 mailbox/OTP. The section delimiter macros are useful for understanding hardware address regions and reg dump coverage.

## `sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_debugfs.c`
- Purpose: exports driver internals via `debugfs`, especially queue descriptors, TCAM state, firmware mailbox contents, firmware logs, and PCIe hardware stats.
- Important symbols/configuration: `fbnic_dbg_desc_open()` dispatches by ring doorbell offset to Tx work/completion, BDQ, or RCQ renderers; `fbnic_dbg_ring_show()` prints software and hardware ring pointers; `DEFINE_SHOW_ATTRIBUTE(...)` wraps most non-ring views; top-level per-device files are created in `fbnic_dbg_fbd_init()`.
- Dependencies: debugfs/seq_file APIs, `fbnic_ring` and queue helpers from `fbnic_txrx.h`, register/descriptor masks from `fbnic_csr.h`, firmware mailbox/log helpers from `fbnic_fw.*`, and TCAM/IP/MAC arrays from `fbnic.h`.
- Integration role: this is a diagnostic surface for live queue state and rule programming. The ring dump logic mirrors the descriptor formats in `fbnic_csr.h`, so it is a direct observability path for Tx/Rx issues.
- Risks: output is only as correct as the ring-type dispatch on `doorbell - csr_base`; a mismatched ring setup would decode with the wrong format. Most reads are lockless snapshots, so values can race with runtime updates. Firmware log dumping holds a spinlock while iterating and printing, which is safe in context here but worth noticing for long logs.
- Study notes: the descriptor printers are a compact guide to what the driver considers semantically important in each descriptor type. The mailbox debug view is especially useful for understanding `fbnic_fw.c`’s ring protocol.

## `sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_devlink.c`
- Purpose: wires the NIC into `devlink` for firmware version reporting, PLDM flash update, and health reporters for firmware and OTP faults.
- Important symbols/configuration: `fbnic_devlink_info_get()` publishes running/stored firmware and DSN serial; `fbnic_pldm_match_record()` adds anti-rollback filtering on top of generic PCI PLDM matching; `fbnic_flash_component()` implements chunked firmware transfer using mailbox completions; reporters `fw` and `otp` expose coredump/heartbeat/OTP state.
- Dependencies: `devlink`, `pldmfw`, PCI helpers, TLV/firmware mailbox APIs from `fbnic_fw.*`, and FW capability state in `fbd->fw_cap`.
- Integration role: this is the management-plane interface. It bridges kernel userspace control paths into the firmware mailbox protocol and ties firmware/OTP failures into standard devlink health reporting.
- Risks: the firmware upgrade loop is strict about offset/length sequencing; any firmware deviation becomes `-EFAULT`. `fbnic_pldm_match_record()` parses a vendor-defined descriptor by raw offsets and literal `"AntiRollbackVer"`, so format drift would silently skip protection. Coredump collection multiplexes many in-flight reads into one completion object and depends on exact response semantics.
- Study notes: the flash path uses two message classes: start/ack and repeated write-chunk requests. The health reporter dump path is a good map of the coredump mailbox protocol from driver perspective.

## `sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_drvinfo.h`
- Purpose: tiny identity header for driver name/summary strings.
- Important symbols/configuration: `DRV_NAME` is `"fbnic"` and `DRV_SUMMARY` is the human-readable description.
- Dependencies: consumed elsewhere for registration/metadata; no logic here.
- Integration role: branding only, but typically feeds module/driver-visible strings and possibly debugfs root naming via other headers.
- Risks: negligible; string changes affect userspace-visible naming.
- Study notes: not interesting functionally, but useful when matching this driver in logs or sysfs/devlink output.

## `sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_ethtool.c`
- Purpose: implements a large `ethtool_ops` surface: register dumps, stats strings/data, coalescing, ring/channel reconfiguration, RSS/RXFH, ntuple classification, self-tests, timestamp info/stats, tunables, module EEPROM reads, and MAC/PHY/RMON stats.
- Important symbols/configuration: `fbnic_stat` tables drive string and stat extraction; clone/swap helpers (`fbnic_clone_create`, `fbnic_clone_swap`) enable live reconfiguration without mutating the active object until new resources are ready; RX NFC programming is handled by `fbnic_set_cls_rule_ins()`/`_del()` against action/IP/MAC TCAM state; `fbnic_ethtool_ops` advertises supported coalesce/ring/RSS capabilities.
- Dependencies: core netdev/ethtool APIs, FW mailbox for QSFP reads, register dump/self-test helpers, stats collection (`fbnic_get_hw_stats*`), phylink/MAC hooks, and many TCAM/RSS constants defined elsewhere.
- Integration role: this is the main operational control surface for admins. It translates ethtool models into hardware queues, RSS tables/keys, classifier TCAM entries, and firmware requests.
- Risks: reconfiguration paths are complex and rely on clone allocation plus queue-idle synchronization; failure recovery is carefully staged, but partial state mistakes would be high impact. RX classifier insertion mutates shared IP/MAC TCAM backing objects and currently forbids overwrite, which avoids leaks/conflicts but limits flexibility. Several stats readers assume fields are `u64` at known offsets and cast directly.
- Study notes: the file has three big themes: stats plumbing, live topology/ring changes via clone-and-swap, and classifier/RSS programming. The rule encode/decode paths are the best source for understanding the hardware action TCAM abstraction used by the driver.

## `sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_fw.c`
- Purpose: implements the firmware mailbox transport, completion tracking, TLV message send/receive paths, firmware capability parsing, heartbeat handling, coredump/QSFP/sensor/log/update protocols, and mailbox self-test.
- Important symbols/configuration: `__fbnic_mbx_wr_desc()` and `__fbnic_mbx_rd_desc()` encode the BAR4 descriptor protocol; `fbnic_mbx_map_msg()`/`fbnic_mbx_process_{tx,rx}_msgs()` manage DMA-backed mailbox rings; completion slots are keyed by message type via `fbnic_mbx_set_cmpl_slot()` and `fbnic_fw_get_cmpl_by_type()`; `fbnic_fw_tlv_parser[]` is the dispatch table from incoming TLV message type to parser callback.
- Dependencies: DMA mapping, page allocation, CSR/mailbox definitions from `fbnic_csr.h`, TLV helpers/types from `fbnic_tlv.h`, firmware log buffer code, and device state fields in `fbnic_dev`.
- Integration role: this is the control-plane backbone. Devlink flash, health reporters, hwmon sensor reads, firmware logs, ownership/heartbeat, EEPROM reads, and parts of MAC sync all depend on this transport working.
- Risks: completion matching is by message type, not request instance, so only one outstanding request per message class is supported and enforced. Mailbox readiness and BAR4 presence are critical; several paths degrade to `-ENODEV`. Ring ownership moves Rx buffers by recycling descriptor slots, so head/tail invariants must remain exact. Firmware capability parsing can disable Tx mailbox if management FW is below `MIN_FW_VER_CODE`.
- Study notes: start with mailbox ring lifecycle (`init`, `poll_tx_ready`, `poll`, `flush_tx`, `clean`), then read the parser table bottom-up to map each protocol. The log protocol supports batched history arrays, which is the most TLV-heavy parser here.

## `sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_fw.h`
- Purpose: public firmware/mailbox interface header for the driver, defining mailbox state structs, firmware capability/version state, completion payload unions, message IDs, attribute IDs, version formatting helpers, and exported FW API entry points.
- Important symbols/configuration: `struct fbnic_fw_mbx`, `struct fbnic_fw_cap`, and `struct fbnic_fw_completion` are the key shared state types; `FBNIC_FW_VER_MAX_SIZE`, `FBNIC_FW_LOG_MAX_SIZE`, `FBNIC_FW_MAX_LOG_HISTORY`, and `FBNIC_MBX_RX_TO_SEC` set protocol/storage limits; `fbnic_mk_full_fw_ver_str` encodes the version-string ABI.
- Dependencies: relies on `FBNIC_IPC_MBX_DESC_LEN` and version-field masks from `fbnic_csr.h`; consumers include devlink, ethtool EEPROM support, hwmon/MAC sensor plumbing, and log/debugfs code.
- Integration role: this header is the contract between mailbox implementation and the rest of the driver. It also defines the firmware TLV namespace used by both request builders and response parsers.
- Risks: message/attribute IDs are protocol ABI. Any mismatch with firmware breaks feature negotiation or response parsing. The flexible-array union members in `struct fbnic_fw_completion` require careful allocation sizing by callers.
- Study notes: treat the enums as a protocol catalog. The header plus `fbnic_fw_tlv_parser[]` in `fbnic_fw.c` gives a complete visible map of supported FW interactions.

## `sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_fw_log.c`
- Purpose: manages an in-memory circular firmware log buffer and controls firmware log streaming enable/disable behavior.
- Important symbols/configuration: `fbnic_fw_log_enable()` gates historical-log requests on `MIN_FW_VER_CODE_HIST`; `fbnic_fw_log_init()` allocates a `vmalloc` buffer of `FBNIC_FW_LOG_SIZE`; `fbnic_fw_log_write()` stores variable-length log entries in-place and evicts overlapping older entries from the tail.
- Dependencies: firmware mailbox log request support (`fbnic_fw_xmit_send_logs()`), capability/version state in `fbd->fw_cap`, and data structures from `fbnic_fw_log.h`.
- Integration role: it is the persistence layer behind firmware log consumption, debugfs `fw_log`, and devlink health report mirroring.
- Risks: the ring buffer is hand-managed with raw pointer arithmetic and overlap eviction; correctness depends on alignment and entry placement logic. Log messages arriving before init are rejected with an error. Historical log enabling is intentionally conservative because of older-FW flooding behavior documented in `fbnic_csr.h`.
- Study notes: the list is ordered with newest entries added at the head, and readers like debugfs iterate in reverse to print oldest-to-newest or vice versa depending on traversal choice.

## `sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_fw_log.h`
- Purpose: declares firmware log buffer types, sizing, formatting, and public APIs.
- Important symbols/configuration: `FBNIC_FW_LOG_SIZE` is fixed at 512 KiB; `FBNIC_FW_LOG_FMT` defines userspace/debugfs presentation format; `struct fbnic_fw_log_entry` uses a flexible array `msg[]`; `fbnic_fw_log_ready()` is the readiness predicate.
- Dependencies: used by FW mailbox parser code, debugfs, and devlink reporter mirroring.
- Integration role: lightweight interface boundary around log storage and formatting.
- Risks: `FBNIC_FW_LOG_FMT` embeds field widths/types that must match call sites. Flexible-array entries and the intrusive list make the implementation sensitive to memory layout assumptions.
- Study notes: this header plus `fbnic_fw_log_write()` explains why log timestamps are stored as raw milliseconds and formatted later.

## `sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_hw_stats.c`
- Purpose: snapshots hardware counters into monotonically increasing software counters, handling 32-bit and split 64-bit MMIO stats across many hardware blocks.
- Important symbols/configuration: `fbnic_hw_stat_rst32/rd32` and `fbnic_hw_stat_rst64/rd64` implement reset-relative accumulation; `fbnic_stat_rd64()` handles unstable upper/lower/upper reads with a degraded fallback; block-specific reset/read helpers cover TMI, TTI, RPC, RXB, per-queue RDE, PCIe, PHY, and MAC stats.
- Dependencies: register addresses from `fbnic_csr.h`, stats layouts from `fbnic_hw_stats.h`, and MAC-specific stat hooks via `fbd->mac`.
- Integration role: all ethtool hardware/PCIe/PHY stats and some debug/devlink reporting consume these accumulated counters. It also preserves continuity across resets by storing previous register snapshots.
- Risks: 64-bit split-counter reads can lose lower bits when counters advance too fast; the code explicitly warns and returns upper bits only in that case. Locking is split: most blocks use `hw_stats.lock`, but MAC stats rely on RTNL-based serialization after registration.
- Study notes: the design intentionally reports deltas from first observed hardware values rather than absolute register contents. `fbnic_get_hw_stats32()` is the cheaper fast path; `fbnic_get_hw_stats()` adds the 64-bit parts.

## `sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_hw_stats.h`
- Purpose: defines the software-side hardware statistics data model and exported stat APIs.
- Important symbols/configuration: `struct fbnic_stat_counter` stores the accumulated value plus previous raw register state and a `reported` flag; block structs mirror hardware domains (`phy`, `mac`, `tmi`, `tti`, `rpc`, `rxb`, `hw_q`, `pcie`); `struct fbnic_hw_stats` embeds the aggregate plus a spinlock.
- Dependencies: `FBNIC_PCS_MAX_LANES`, `FBNIC_MAX_QUEUES`, and RXB queue-count constants from `fbnic_csr.h`; ethtool RMON limits for MAC histograms.
- Integration role: shared schema for `fbnic_hw_stats.c`, ethtool stat extraction, pause/MAC/PHY reporting, and PCIe debugfs output.
- Risks: offset-based stat extraction in `fbnic_ethtool.c` depends on these structs remaining layout-stable. The note comments matter: several MAC-oriented structs are not refreshed by generic `fbnic_get_hw_stats()`.
- Study notes: this file is best read alongside `fbnic_ethtool.c`’s `fbnic_stat` tables to see which subfields are exposed to userspace.

## `sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_hwmon.c`
- Purpose: registers a minimal `hwmon` device exposing temperature and voltage readings through the driver’s MAC/sensor abstraction.
- Important symbols/configuration: `fbnic_hwmon_sensor_id()` maps hwmon sensor type to driver sensor ID (`FBNIC_SENSOR_TEMP`, `FBNIC_SENSOR_VOLTAGE`); `fbnic_hwmon_is_visible()` exposes only read-only input attributes; `fbnic_hwmon_read()` delegates to `fbd->mac->get_sensor()`.
- Dependencies: `CONFIG_HWMON`, hwmon core APIs, and MAC sensor support declared outside this file.
- Integration role: this is a thin adapter from generic hwmon sysfs to the device-specific sensor acquisition path, which likely reaches firmware or MAC-specific hardware logic through `fbd->mac`.
- Risks: only two sensor classes are supported; unsupported types return `-EOPNOTSUPP`. Registration failure is downgraded to `dev_notice`, so monitoring can be absent without probe failure.
- Study notes: this file is intentionally small; the meaningful behavior is in the MAC backend selected elsewhere.

## `sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_irq.c`
- Purpose: manages MSI-X allocation, wrapper helpers for requesting/freeing IRQs, firmware mailbox IRQ bringup/teardown, MAC/PCS link IRQ, NAPI vector IRQ sharing, and an offline MSI-X self-test.
- Important symbols/configuration: `fbnic_fw_request_mbx()` requests the firmware vector and calls `__fbnic_fw_enable_mbx()` to initialize/poll the mailbox; `fbnic_mac_request_irq()` wires the PCS cause to `FBNIC_PCS_MSIX_ENTRY`; `fbnic_msix_test()` systematically exercises mask/set/clear behavior on non-NAPI vectors; `fbnic_alloc_irqs()` sizes MSI-X allocation from non-NAPI vectors plus up to `min(num_online_cpus(), FBNIC_MAX_RXQS)`.
- Dependencies: PCI MSI-X APIs, mailbox transport (`fbnic_mbx_*`), MAC link hooks, queue/NAPI clean handler from `fbnic_txrx.h`, and interrupt register definitions from `fbnic_csr.h`.
- Integration role: this is the interrupt lifecycle hub. It bridges PCI IRQ vectors to firmware mailbox processing, link events, and per-NAPI queue processing, and it provides the hardware interrupt validation used by ethtool self-tests.
- Risks: mailbox shutdown order matters: IRQ disable/mask, then `fbnic_mbx_flush_tx()`, then clean. The MSI-X self-test manipulates live interrupt state and assumes exclusive control during the offline test. `fbnic_fw_request_mbx()` assigns `fbd->fw_msix_vector` even after enable failure, so callers must follow the return code carefully.
- Study notes: split the file into three domains: firmware IRQ, MAC IRQ, generic/NAPI IRQ helpers. The self-test is a precise description of the interrupt semantics the driver expects from the device.
