## `sources/bpf-next/drivers/net/ethernet/emulex/benet/be_cmds.c`

- Purpose: implements the benet driver’s firmware command path over MCC queues and mailbox WRBs, plus async event handling, queue/object lifecycle, firmware/flash utilities, privilege-gated management commands, and resource/profile configuration.
- Important symbols:
  - Command transport/core: `be_mcc_notify()`, `be_mcc_wait_compl()`, `be_mcc_notify_wait()`, `be_mbox_notify_wait()`, `be_cmd_notify_wait()`, `be_process_mcc()`, `be_mcc_compl_process()`.
  - WRB helpers: `embedded_payload()`, `nonembedded_sgl()`, `fill_wrb_tags()`, `be_wrb_cmd_hdr_prepare()`, `be_cmd_page_addrs_prepare()`, `wrb_from_mbox()`, `wrb_from_mccq()`.
  - Privilege enforcement: `cmd_priv_map[]`, `be_cmd_allowed()`.
  - Async events: `be_async_link_state_process()`, `be_async_port_misconfig_event_process()`, `be_async_grp5_*()`, `be_async_dbg_evt_process()`, `be_mcc_event_process()`.
  - Major command families: queue creation/destruction (`be_cmd_eq_create`, `be_cmd_cq_create`, `be_cmd_mccq_create`, `be_cmd_txq_create`, `be_cmd_rxq_create`, `be_cmd_q_destroy`), interface/MAC/VLAN/RSS/QoS/WOL/beacon/PHY/resource-profile operations, plus firmware dump and flashing paths.
  - Flash/update paths split by ASIC generation: `be_flash_BEx()`, `be_flash_skyhawk()`, `lancer_fw_download()`, `be_fw_download()`.
- Dependencies/configuration:
  - Consumes protocol/layout definitions from `be_cmds.h`; uses register offsets/bitfields from `be_hw.h` via `be.h`.
  - Strongly depends on chip-family predicates (`BEx_chip`, `BE2_chip`, `BE3_chip`, `lancer_chip`, `skyhawk_chip`) to select command versions, transport, flash formats, and event semantics.
  - Uses Linux DMA APIs, MMIO (`ioread32/iowrite32`), completions, mutex/spinlock primitives, and PCI config access.
- Integration role:
  - This is the command/control plane for the whole driver: probe/init, runtime reconfiguration, ethtool operations, SR-IOV/resource partitioning, stats collection, and service firmware lifecycle all route through here.
  - Async completions update adapter state directly (`link_speed`, `pvid`, `hwmon_info`, `flash_status`, `qnq_vid`, OS2BMC flags), so upper layers rely on these side effects rather than separate polling.
- Risks:
  - Concurrency is delicate: mailbox uses `mbox_lock`, MCC uses `mcc_lock` and `mcc_cq_lock`; several commands are async and depend on `et_cmd_compl`, so missed completions or lock misuse would deadlock or leak queue slots.
  - Endianness and opaque pointer tagging are central: tags encode host pointers via `tag0/tag1`; completions are partially endian-converted and some event payloads explicitly are not.
  - Error handling is mixed: some async helpers only stash `flash_status`; `be_cmd_modify_eqd()` ignores per-batch return codes; some functions return firmware status words while others map to `-errno`.
  - Flashing paths can partially program images and contain retry/fallback behavior for old firmware; failure states include “reboot then retry” cases rather than clean rollback.
- Study notes:
  - Start with the transport helpers, then trace one embedded command and one DMA-backed nonembedded command.
  - The chip-family branches are not cosmetic; they define ABI/version differences.
  - Resource/profile commands parse descriptor blobs rather than fixed structs; helper scanners (`be_get_*_desc`) are key to understanding SR-IOV/QoS/VXLAN configuration.

## `sources/bpf-next/drivers/net/ethernet/emulex/benet/be_cmds.h`

- Purpose: defines the benet firmware command ABI: WRB/completion formats, opcodes, status codes, async event layouts, queue/object command structs, flash image metadata, resource/profile descriptors, and public command prototypes.
- Important symbols/configuration:
  - Core transport ABI: `struct be_mcc_wrb`, `struct be_mcc_compl`, `struct be_mcc_mailbox`, `MCC_WRB_*`, `CQE_FLAGS_*`, `base_status()`, `addl_status()`.
  - Opcode/subsystem namespace: `CMD_SUBSYSTEM_*`, `OPCODE_COMMON_*`, `OPCODE_ETH_*`, `OPCODE_LOWLEVEL_*`.
  - Async event ABI: `ASYNC_EVENT_CODE_*`, `ASYNC_EVENT_TYPE_*`, `struct be_async_event_*`, PHY misconfig state macros.
  - Request/response header ABI: `struct be_cmd_req_hdr`, `struct be_cmd_resp_hdr`.
  - Pseudo-`amap_*` structs model firmware bitfields byte-by-byte so driver code can use `AMAP_SET_BITS/GET_BITS`.
  - Large command families are represented explicitly: queue creation, stats, flashrom/object read-write, WOL, loopback, PHY info, HSW config, ext FAT logging, function/resource/profile descriptors.
- Dependencies:
  - Relies on kernel integer/endianness/network types and driver types declared elsewhere (`struct be_adapter`, `struct be_resources`, `struct be_vf_cfg`).
  - Hardware-facing layout correctness depends on `__packed`, fixed field sizes, and exact constant values; this header is effectively the driver/firmware contract.
- Integration role:
  - Central shared ABI layer used by `be_cmds.c`, `be_ethtool.c`, and likely queue/rx/tx setup code elsewhere.
  - Also exposes capability and descriptor constants used for policy decisions, not just marshaling.
- Risks:
  - Any field-size or packing mistake breaks firmware communication silently.
  - Several structs intentionally overlap request/response payload sizing; callers must allocate the exact expected DMA buffer sizes.
  - Legacy and newer firmware generations reuse names with versioned semantics; command-version selection in `.c` must match these layouts.
- Study notes:
  - Treat this as protocol documentation first, C header second.
  - The `amap_*` definitions explain many otherwise opaque bit manipulations in `be_cmds.c`.
  - The flash/resource descriptor portions are especially important for binary-tooling and firmware update analysis.

## `sources/bpf-next/drivers/net/ethernet/emulex/benet/be_ethtool.c`

- Purpose: implements the driver’s `ethtool_ops`, mapping user-facing ethtool queries/actions to benet command handlers and adapter state.
- Important symbols:
  - Stats metadata tables: `et_stats[]`, `et_rx_stats[]`, `et_tx_stats[]`, `et_self_tests[]`, `be_priv_flags[]`.
  - Core ops: `be_get_drvinfo()`, `be_get_ethtool_stats()`, `be_get_stat_strings()`, `be_get_sset_count()`.
  - Runtime tuning: `be_get_coalesce()/be_set_coalesce()`, `be_get_pauseparam()/be_set_pauseparam()`, `be_get_channels()/be_set_channels()`, RSS helpers (`be_get_rxfh*`, `be_set_rxfh*`).
  - Firmware/serviceability: dump/eeprom helpers, `be_do_flash()`, `be_self_test()`, WOL getters/setters, module EEPROM access.
  - Final registration: `const struct ethtool_ops be_ethtool_ops`.
- Dependencies/configuration:
  - Calls deep into `be_cmds.c` for link status, flow control, beacon, WOL, flash, dump, EEPROM/VPD, transceiver pages, RSS config, and queue reconfiguration.
  - Uses per-queue stats layout from driver-private structs in `be.h`; `u64_stats_fetch_begin/retry` protects concurrent stats reads.
  - RSS behavior depends on driver-maintained `adapter->rss_info` state and hardware constraints, especially for BEx UDP hashing support.
- Integration role:
  - User-space management surface for this driver. Nearly all administrative operations exposed via ethtool end up here, then translate into firmware commands or cached adapter state updates.
  - Also converts hardware/firmware-specific concepts into standard ethtool representations: supported media, port type, WOL, dump semantics, self-tests, ring/channel counts.
- Risks:
  - Some helpers trust adapter-cached state after first query (`phy.link_speed`, cached supported/advertising modes), so stale cache is possible if async updates are missed.
  - `be_set_rxfh()` does not validate indir entries against queue bounds in this file; correctness depends on ethtool core/user input discipline and surrounding assumptions.
  - Dump/VPD access paths differ significantly between Lancer and older chips; privilege checks gate some operations but not all stats/config reads.
- Study notes:
  - The stats tables are the map from internal counters to exported strings; changes to struct layout or stat order need careful synchronization.
  - Link settings logic combines live firmware queries with PHY/cable-type interpretation from transceiver EEPROM pages.
  - This file is a good guide to which firmware commands are considered stable/admin-facing.

## `sources/bpf-next/drivers/net/ethernet/emulex/benet/be_hw.h`

- Purpose: collects low-level hardware register offsets, doorbell bitfields, POST/SLIPORT status values, descriptor formats, and queue completion layouts used by the benet driver.
- Important symbols/configuration:
  - Mailbox/SLIPORT registers: `MPU_MAILBOX_DB_*`, `SLIPORT_*`, `PHYSDEV_CONTROL_*`, POST stage constants.
  - Doorbells: `DB_EQ_*`, `DB_CQ_*`, `DB_TXULP1_*`, `DB_RQ_*`, `DB_MCCQ_*`.
  - Capability/config constants: `BE_FUNCTION_CAPS_*`, PM offsets, UE status registers.
  - Hardware descriptors: `struct be_eq_entry`, `struct be_eth_wrb`, `struct be_eth_hdr_wrb`, `struct be_eth_tx_compl`, `struct be_eth_rx_d`, `struct be_eth_rx_compl`.
  - Pseudo-`amap_*` bitfield models for TX/RX completion parsing.
- Dependencies:
  - Used by command code and datapath code for MMIO programming and descriptor parsing.
  - Layouts assume exact silicon-defined packing and bit numbering; they are not generic kernel abstractions.
- Integration role:
  - This header is the silicon-facing half of the ABI, complementing `be_cmds.h`’s firmware-facing command ABI.
  - Queue notify paths in `be_cmds.c` directly consume the doorbell/register constants here.
- Risks:
  - Register and descriptor constants are extremely sensitive to chip generation and queue-id width; misuse can ring the wrong queue or mis-ack interrupts/completions.
  - The pseudo-bitfield structs are only meaningful with the driver’s accessor macros; direct field access would be invalid.
- Study notes:
  - Separate the concerns mentally: mailbox/MCC/doorbells for control path, RX/TX/EQ/CQ descriptors for datapath.
  - The register comments are unusually informative and explain the multi-step mailbox protocol and EQ rearm-delay encoding.
