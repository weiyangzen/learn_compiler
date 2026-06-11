## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/t4fw_api.h`

Purpose: this is the wire/ABI contract between Chelsio host drivers and adapter firmware. It defines firmware return codes, work-request opcodes, command opcodes, packed command/work-request structs, and the bitfield macros used to assemble and decode those messages.

Important symbols/configuration:
- `enum fw_retval`, `enum fw_wr_opcodes`, `enum fw_cmd_opcodes`: top-level status/opcode namespaces.
- Generic headers: `struct fw_wr_hdr`, `struct fw_cmd_hdr`, plus `FW_WR_*` and `FW_CMD_*` field macros.
- Queue/filter/offload control structs: `fw_filter_wr`, `fw_filter2_wr`, `fw_iq_cmd`, `fw_eq_*_cmd`, `fw_vi_*_cmd`, `fw_port_cmd`, `fw_rss_*`, `fw_sched_cmd`.
- Offload/TLS/crypto ABI: `fw_ofld_connection_wr`, `fw_ofld_tx_data_wr`, `fw_crypto_lookaside_wr`, `fw_tlstx_data_wr`.
- Firmware image metadata: `struct fw_hdr`, `FW_HDR_FW_VER_*`, `enum fw_hdr_chip`.
- Device log ABI: `struct fw_devlog_e`, `struct fw_devlog_cmd`, `PCIE_FW_PF_DEVLOG_*`.

Dependencies:
- Linux endian and fixed-width kernel types (`__be32`, `__u8`, etc.).
- Ethernet constants like `ETH_ALEN`.
- Shared driver headers are expected to use these layouts exactly; no helper functions live here.

Integration role:
- Shared by PF/VF/common Chelsio code as the canonical firmware protocol description.
- Drives mailbox commands, queue provisioning, VI/MAC programming, link/RSS/port queries, error reporting, and firmware binary compatibility parsing.

Risks:
- ABI is extremely layout-sensitive: field order, `len16` sizing, and endian conversions must match firmware exactly.
- The file contains many overlapping bitfield namespaces; misuse of the wrong macro family is easy.
- Visible maintenance hazard: `FW_ACL_VLAN_CMD_EN_G(x)` references `S_FW_ACL_VLAN_CMD_EN_S`, which is not defined in this snippet and looks inconsistent with neighboring macros.
- Large command unions and flexible arrays (`fw_flowc_wr`) require callers to size buffers carefully.

Study notes:
- Read it in layers: generic headers -> queue/resource commands -> VI/MAC/port commands -> offload/TLS/crypto -> firmware image/devlog.
- `*_LEN16_*` fields are central: firmware sizes many messages in 16-byte units.
- `FW_PARAMS_*` and `FW_PORT_CAP32_*` are the main capability/configuration vocabularies used elsewhere.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/t4fw_version.h`

Purpose: build-time firmware version policy for T4/T5/T6 chips.

Important symbols/configuration:
- Current expected firmware versions: `T4FW_VERSION_*`, `T5FW_VERSION_*`, `T6FW_VERSION_*`.
- Minimum acceptable versions: `T4FW_MIN_VERSION_*`, `T5FW_MIN_VERSION_*`, `T6FW_MIN_VERSION_*`.

Dependencies:
- Pure macro header; no code or external symbols.

Integration role:
- Likely consumed by compatibility checks in common driver code when comparing adapter firmware revisions against supported baselines.

Risks:
- Static constants can drift from actual firmware/API requirements.
- T5/T6 minimums are all zero here, so any real enforcement must come from other logic or newer policy elsewhere.

Study notes:
- Distinguish “target/current” version from “minimum supported” version.
- Version packing/unpacking is defined in `t4fw_api.h` via `FW_HDR_FW_VER_*`.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4vf/Makefile`

Purpose: Kbuild manifest for the VF driver.

Important symbols/configuration:
- `obj-$(CONFIG_CHELSIO_T4VF) += cxgb4vf.o`: driver is built only when the config option is enabled.
- `cxgb4vf-objs := cxgb4vf_main.o t4vf_hw.o sge.o`: final module is composed of PCI/netdev logic, VF hardware/firmware glue, and SGE queue handling.

Dependencies:
- Linux Kbuild.
- Assumes `t4vf_hw.c` and `sge.c` provide the lower-level helpers referenced from `cxgb4vf_main.c`.

Integration role:
- Defines the compilation unit split for the SR-IOV VF driver.

Risks:
- Very small surface here; primary risk is object list drift if symbols move between files without updating Kbuild.

Study notes:
- Useful map of subsystem boundaries: main control path vs hardware/mailbox vs queue engine.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4vf/adapter.h`

Purpose: private core header for the VF driver, defining adapter/port/queue state and the OS-facing hooks the common VF code expects.

Important symbols/configuration:
- Queue and interrupt sizing constants: `MAX_NPORTS`, `MAX_PORT_QSETS`, `MSIX_*`, `MAX_INGQ`, `MAX_EGRQ`.
- Core state structs:
  - `struct port_info`: per-VI/per-port state.
  - `struct sge_fl`, `struct sge_rspq`, `struct sge_eth_rxq`, `struct sge_txq`, `struct sge_eth_txq`, `struct sge`: queue engine model.
  - `struct adapter`: top-level VF device state, PCI mappings, port array, locks, mailbox log, MAC hash list.
- Reverse-map helpers: `EQ_IDX`, `IQ_IDX`, `EQ_MAP`, `IQ_MAP`.
- Inline register I/O wrappers: `t4_read_reg`, `t4_write_reg`, `t4_read_reg64`, `t4_write_reg64`, plus fallback `readq`/`writeq`.
- Conversion helpers: `netdev2pinfo`, `adap2pinfo`, `netdev2adap`.

Dependencies:
- Linux networking, PCI, DMA, interrupt, spinlock, skb headers.
- Pulls in PF/common hardware definitions from `../cxgb4/t4_hw.h`.

Integration role:
- Shared internal ABI between `cxgb4vf_main.c`, queue code, and VF common code.
- Encodes how firmware queue IDs map to software queue objects and how one VF exposes a single Linux netdev/port model.

Risks:
- `MAX_NPORTS = 1` is a hard product assumption in this subset; code elsewhere still iterates generically.
- Queue reverse maps assume compact queue ID ranges derived from `base + cntxt_id`.
- Fallback `readq`/`writeq` composes 64-bit MMIO from two 32-bit accesses; that is portable but can matter for ordering/atomicity expectations.
- Many fields are initialized later; misuse before queue bring-up would be easy.

Study notes:
- The most important mental model is `adapter -> sge -> rxq/txq`, with firmware absolute queue IDs translated back through `egr_base`/`ingr_base`.
- `rspq_handler_t` is the main dispatch hook for response queue consumers.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4vf/cxgb4vf_main.c`

Purpose: main VF driver implementation: PCI probe/remove, firmware/adapter bring-up, interrupt mode selection, queue/RSS setup, netdev operations, ethtool support, and debugfs introspection.

Important symbols/configuration:
- Driver/module config: `DRV_DESC`, `DFLT_MSG_ENABLE`, module param `msi` with `MSI_MSIX`/`MSI_MSI`.
- Queue sizing limits: `MAX_TXQ_ENTRIES`, `MAX_RSPQ_ENTRIES`, `MAX_RX_BUFFERS`, minimums, `MIN_FL_RESID`.
- Bring-up path:
  - `adap_init0()` resets VF state, reads device/VPD/SGE/RSS/VF resources, initializes timers/counters, enables encapsulated CPL support.
  - `cfg_queues()`, `setup_sge_queues()`, `setup_rss()`, `adapter_up()`.
- Netdev operations: `cxgb4vf_open`, `cxgb4vf_stop`, `cxgb4vf_change_mtu`, `cxgb4vf_set_mac_addr`, `cxgb4vf_set_rxmode`, `cxgb4vf_get_stats`.
- Interrupt handling setup: `enable_msix()`, `request_msix_queue_irqs()`, `enable_rx()`, `fwevtq_handler()`.
- Ethtool surface: link settings/FEC/rings/coalescing/pause/stats/register dump/WoL.
- Debugfs readers: mailbox log, queue info/stats, VF resources, interfaces.
- PCI lifecycle: `cxgb4vf_pci_probe`, `cxgb4vf_pci_remove`, `cxgb4vf_pci_shutdown`.

Dependencies:
- Internal VF headers `t4vf_common.h`, `t4vf_defs.h`.
- PF register/message headers `t4_regs.h`, `t4_msg.h`.
- Many external helpers are assumed from other objects: `t4vf_*` mailbox/resource functions and SGE routines.

Integration role:
- This is the orchestration layer joining Linux PCI/netdev/ethtool/debugfs APIs to the Chelsio VF firmware ABI and the queue engine implementation.
- It translates firmware resources into Linux-visible queues, features, stats, and link state.

Risks:
- Probe path explicitly continues in “debug mode” after `adap_init0()` failure; later code guards many operations with `CXGB4VF_FW_OK`, but partial initialization paths are inherently delicate.
- Global module parameter `msi` is mutated during MSI-X fallback inside probe, which can affect subsequent devices, not just the current adapter.
- MAC filter handling falls back from TCAM to hash programming and maintains a software list; correctness depends on that list staying synchronized with firmware state.
- `fwevtq_handler()` trusts queue-ID mapping heavily; it has sanity checks, but firmware/queue corruption would hit runtime errors.
- Queue/ring settings become immutable after first full init (`CXGB4VF_FULL_INIT_DONE`), so management tooling must change them early.

Study notes:
- The high-level flow is: PCI probe -> firmware/resource discovery -> interrupt mode choice -> queue defaults -> netdev registration -> open -> adapter_up -> link/MAC/RSS enable.
- `fwevtq_handler()` is central for understanding asynchronous firmware interaction: firmware replies, encapsulated CPLs, and TX queue wakeups.
- Debugfs sections (`mboxlog`, `sge_qinfo`, `sge_qstats`, `resources`, `interfaces`) are valuable for runtime inspection because they expose the driver’s internal queue/resource model directly.
