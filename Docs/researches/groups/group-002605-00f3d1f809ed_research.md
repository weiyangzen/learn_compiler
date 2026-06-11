## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfdk/dp.c`
- Purpose: core NFDK datapath for TX, RX, XDP-TX, NAPI polling, and control-vNIC traffic. Key symbols are `nfp_nfdk_tx()`, `nfp_nfdk_rx()`, `nfp_nfdk_poll()`, `nfp_nfdk_ctrl_tx_one()`, `nfp_nfdk_ctrl_poll()`, plus helpers for TSO/checksum/metadata/block alignment and TX completion.
- Important mechanics: TX builds variable-length descriptor chains in `struct nfp_nfdk_tx_desc`, inserts metadata (`NFDK_DESC_TX_CHAIN_META`) for port/VLAN/IPsec, handles GSO via `nfp_nfdk_tx_tso()`, and uses `data_pending` plus `NFDK_TX_DESC_BLOCK_CNT` boundaries to emit NOP-closing blocks. RX parses prepend metadata (`nfp_nfdk_parse_meta()`), updates checksum/hash/VLAN/IPsec state, optionally runs XDP, and either GROs locally or redirects to app-selected representors/control paths.
- Dependencies/integration/risk notes: tightly coupled to `nfp_net.h`, `nfp_net_dp.h`, `nfp_app.h`, crypto/IPsec helpers, Linux SKB/XDP/NAPI/DMA APIs, and the NFDK constants from `nfdk.h`; it is the main implementation behind `nfp_nfdk_ops`. Main study risks are descriptor-count bookkeeping, wrap/block-closure invariants, mixed head/frag DMA unmap error paths, XDP recycling via low bits in stored pointers, and metadata format sensitivity.

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfdk/ipsec.c`
- Purpose: tiny TX-side IPsec helper that augments NFDK TX metadata flags when hardware ESP checksum offload is available.
- Important symbols/deps/risk: `nfp_nfdk_ipsec_tx()` inspects `xfrm_input_state(skb)` and `ip_hdr(skb)`, then sets `NFDK_DESC_TX_L3_CSUM` for IPv4 and always `NFDK_DESC_TX_L4_CSUM` when `NETIF_F_HW_ESP_TX_CSUM` is present. Integration is via `dp.c`; study note is that this file only adjusts flags and assumes earlier IPsec metadata preparation already happened.

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfdk/nfdk.h`
- Purpose: NFDK datapath ABI header defining TX descriptor/buffer layouts, block sizing, metadata bitfields, and exported entry points for poll/TX/control/ring-fill/IPsec.
- Important symbols/config: `NFDK_TX_MAX_DATA_PER_HEAD`, `NFDK_TX_MAX_DATA_PER_DESC`, `NFDK_TX_DESC_BLOCK_CNT`, `NFDK_TX_DESC_STOP_CNT`, `NFDK_TX_DESC_GATHER_MAX`, descriptor flag bits (`NFDK_DESC_TX_*`), metadata packing fields (`NFDK_META_*`), `struct nfp_nfdk_tx_desc`, `struct nfp_nfdk_tx_buf`, and `nfp_nfdk_headlen_to_segs()`.
- Integration/risk notes: shared contract for `dp.c` and `rings.c`, with compile-time IPsec stub/real declaration split on `CONFIG_NFP_NET_IPSEC`. The low-bit pointer tagging macros for XDP buffer recycling are subtle and worth checking against alignment assumptions.

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfdk/rings.c`
- Purpose: NFDK ring lifecycle support and datapath ops registration. It allocates/frees/reset TX rings, prints descriptors for diagnostics, and publishes `nfp_nfdk_ops`.
- Important symbols/config: `nfp_nfdk_tx_ring_alloc()` scales TX ring entries by `NFDK_TX_DESC_PER_SIMPLE_PKT`; `nfp_nfdk_tx_ring_reset()` walks outstanding descriptors, unmaps DMA, frees SKBs, and handles NOP-closed blocks; `NFP_NFDK_CFG_CTRL_SUPPORTED` advertises the capability mask exposed through `nfp_dp_ops`.
- Integration/risk notes: depends on `nfp_net_tx_ring` state established by the common datapath and on `nfdk.h`’s descriptor accounting rules. Buffer alloc/free hooks are currently no-ops, so any future per-ring software-buffer state must fit that contract.

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_abi.h`
- Purpose: firmware/driver ABI declarations for PF mailbox commands and shared-buffer configuration payloads.
- Important symbols/config: mailbox symbol naming/offsets (`NFP_MBOX_*`, `NFP_MBOX_SYM_NAME`), command enum `nfp_mbox_cmd`, and little-endian payload structs such as `nfp_shared_buf`, `nfp_shared_buf_pool_id`, `nfp_shared_buf_pool_info_get`, and `_set`.
- Integration/risk notes: consumed from `nfp_main.c` and devlink/shared-buffer code; because this is binary ABI material, field sizes, offsets, and endianness are the primary study points.

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_app.c`
- Purpose: common application-layer dispatch for NFP app types, covering app selection, netdev/repr lookup, lifecycle start/stop, notifier hookup, representor pointer swaps, stats delegation, and control-message skb allocation.
- Important symbols/config: static `apps[]` table maps firmware app IDs to `app_nic`/`app_bpf`/`app_flower`/`app_abm`; `nfp_app_from_netdev()`, `nfp_app_ndo_init()/uninit()`, `nfp_app_start()/stop()`, `nfp_app_alloc()/free()`, and `nfp_app_netdev_event()` are the main dispatch points.
- Integration/risk notes: depends on `nfp_app_type` callbacks from `nfp_app.h`, representor helpers, and netdevice notifier semantics. The main risk surface is callback completeness and locking around `reprs[]` RCU updates versus RTNL/devlink lock expectations.

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_app.h`
- Purpose: central app abstraction contract. It defines app IDs, the large `struct nfp_app_type` callback table, `struct nfp_app`, and many inline wrappers used across the driver.
- Important symbols/config: callback families cover vNIC/repr lifecycle, control messages, TC/BPF/XDP offload, eswitch/SR-IOV, stats, and representor lookup; helpers like `nfp_app_ctrl_has_meta()`, `nfp_app_ctrl_rx()`, `nfp_app_bpf()`, and `nfp_app_dev_get()` are common integration points.
- Integration/risk notes: this header is the interface boundary between core driver code and per-app implementations. Study notes are the locking helpers (`assert_nfp_app_locked()`, `nfp_app_is_locked()`) and the distinction between control-vNIC messages with metadata vs raw data-vNIC control messages.

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_app_nic.c`
- Purpose: minimal NIC-app helpers for attaching a physical port object to a vNIC and populating its MAC address.
- Important symbols/deps: `nfp_app_nic_vnic_init_phy_port()` allocates and initializes `nn->port` from the PF ETH table; `nfp_app_nic_vnic_alloc()` uses that result and then calls `nfp_net_get_mac_addr()`.
- Integration/risk notes: depends on `nfp_port` allocation/init APIs and is used by NIC-style apps via the `nfp_app_type` table. Error handling treats “invalid port type” as a non-fatal “skip” signal, which is worth remembering when tracing vNIC enumeration.

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_asm.c`
- Purpose: microcode-assembly support routines for Netronome instruction encoding/patching: branch offsets, immediate extraction/modification, software-register encoding, and ustore ECC generation.
- Important symbols/config: `cmd_tgt_act[]` maps abstract command targets to token/opcode fields; `br_*` and `immed_*` manipulate encoded instructions; `swreg_to_unrestricted()` / `swreg_to_restricted()` translate the abstract `swreg` format to hardware operand encodings; `nfp_ustore_calc_ecc_insn()` computes ECC bits using fixed polynomials.
- Integration/risk notes: pairs with `nfp_asm.h` and is ABI/tooling-relevant for any BPF/offload compiler path. Risks are strict encoding assumptions, logged-but-nonfatal invalid operand cases returning zeroed encodings, and the distinction between restricted/unrestricted immediates and LMEM modes.

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_asm.h`
- Purpose: declarative header for Netronome instruction formats, operand encoding constants, abstract software-register representation, and assembler helper prototypes.
- Important symbols/config: extensive bitfield macros for branch/ALU/immediate/shift/load/command/multiply instructions; `swreg` encoding helpers (`reg_a`, `reg_b`, `reg_lm`, `reg_imm`, etc.); operand/result structs `nfp_insn_ur_regs` and `nfp_insn_re_regs`; ECC and CSR-related constants.
- Integration/risk notes: binary-tooling header consumed by `nfp_asm.c` and likely by offload code outside this subset. Study notes are the dual register-encoding schemes and how LMEM indexing/modifier bits are split across generic `swreg` fields.

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_devlink.c`
- Purpose: devlink integration for port split/unsplit, shared-buffer pool ops, eswitch mode forwarding, firmware/hardware version reporting, flash update, and devlink-port registration.
- Important symbols/config: `nfp_devlink_ops`, `nfp_devlink_port_ops`, port lane mutation via `nfp_devlink_set_lanes()`, version export helpers for HW info and NSP version tables, and `nfp_devlink_port_register()` which populates physical port attributes including switch ID.
- Integration/risk notes: depends on `nfp_app` eswitch callbacks, NSP accessors, shared-buffer APIs, ETH table state, and devlink locking/RTNL sequencing. Risks are user-visible configuration paths: split/unsplit arithmetic, NSP access failures, and keeping ETH-table-derived metadata in sync.

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_hwmon.c`
- Purpose: hwmon exposure for temperature and power sensors backed by NSP sensor reads.
- Important symbols/config: fixed thresholds `NFP_TEMP_MAX`, `NFP_TEMP_CRIT`, `NFP_POWER_MAX`; `nfp_hwmon_read()` gates visibility on `pf->nspi->sensor_mask`; `nfp_chip_info` defines one temp channel and three power channels.
- Integration/risk notes: simple wrapper over `nfp_hwmon_read_sensor()` and hwmon registration. Study notes are that unsupported sensors return `-EOPNOTSUPP`, and registration is skipped cleanly when hwmon or NSP sensor info is absent.

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_main.c`
- Purpose: top-level PF PCI driver: probe/remove/shutdown, firmware selection/loading/unloading, NSP initialization, board readiness wait, mailbox command transport, SR-IOV enable/disable, and integration of netdev/devlink/hwmon subsystems.
- Important symbols/config: `nfp_pci_device_ids`, `nfp_mbox_cmd()`, firmware search/load helpers (`nfp_net_fw_find()`, `nfp_fw_load()`), `nfp_pci_probe()`, `__nfp_pci_shutdown()`, and exported helpers like `nfp_pf_rtsym_read_optional()` / `nfp_pf_map_rtsym()` / `nfp_flash_update_common()`. Firmware policy keys such as `abi_drv_load_ifc`, `abi_drv_reset`, and `app_fw_from_flash` drive load behavior.
- Integration/risk notes: this is the driver orchestrator tying together `nfp_app`, `nfp_net`, devlink, hwmon, runtime symbols, NSP/MIP/RTSYM access, and SR-IOV state. Risks are lifecycle complexity, error-unwind correctness, multi-function firmware-load coordination (`ifcs`, `unload_fw_on_remove`), and dependence on external firmware symbols/hwinfo strings.

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_main.h`
- Purpose: shared PF-level declarations and the main `struct nfp_pf` definition used across the driver.
- Important symbols/config: `struct nfp_pf` aggregates PCI/CPP/app handles, mapped BAR areas, mailbox/rtsym state, firmware/debug info, vNIC/port lists, workqueue, shared-buffer state, and SR-IOV counters; function prototypes expose probe-time services, mailbox helpers, dump/shared-buffer/devlink registration, and speed conversion helpers.
- Integration/risk notes: this header is the central ownership map for PF-scoped state. For study, track which fields are mutable only under the devlink instance lock, as called out in the struct comment.

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_net.h`
- Purpose: primary netdev/datapath header defining common ring/vector/device structures, queue-controller accessors, RX/TX descriptor formats, metadata parse structures, and many inline helpers used by both NFD3 and NFDK paths.
- Important symbols/config: `struct nfp_net_tx_ring`, `nfp_net_rx_ring`, `nfp_net_r_vector`, `nfp_net_dp`, `nfp_net`; descriptor flag macros (`PCIE_DESC_RX_*`), queue macros (`D_IDX`, `nfp_qcp_*`), BAR accessors (`nn_readl` etc.), and function prototypes for reconfig, ring handling, TLS/IPsec/XDP, and debugfs.
- Integration/risk notes: almost every file in this subset depends on it. Study notes are the separation between PF-wide `nfp_pf` and vNIC-wide `nfp_net`, the free-running ring pointers plus masked indices, and the mixed ctrl-vNIC/data-vNIC behavior embedded in shared structs.

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_net_common.c`
- Purpose: common runtime logic for PF/VF netdevs: firmware BAR reconfiguration, IRQ/NAPI/vector setup, open/close, ring reconfiguration, feature toggles, RSS/IRQ moderation, XDP setup, multicast/VLAN mailbox operations, flow-steering programming, stats collection, and base netdev ops.
- Important symbols/config: reconfig state machine (`nfp_net_reconfig_*`, timer, posted vs sync updates), device lifecycle (`nfp_net_alloc/init/clean/free`, `nfp_net_set_config_and_enable()`, `nfp_net_clear_config_and_disable()`), feature/MTU/XDP paths, `nfp_nfd3_netdev_ops` and `nfp_nfdk_netdev_ops`, and helpers for TLS TX fallback, RSS key/table programming, queue/vector assignment, and flow-steering mailbox packing.
- Integration/risk notes: this file is the operational core above the datapath-specific `dp_ops`, consuming TLV caps, app callbacks, port APIs, XDP/XSK, TLS/IPsec, and firmware mailbox semantics. Biggest study risks are asynchronous reconfiguration concurrency, error recovery during live ring swaps, control-bit/capability interactions, and the split between common netdev ops and datapath-version-specific `xmit/poll/ctrl_poll`.

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_net_ctrl.c`
- Purpose: parses TLV capability blocks from the control BAR into `struct nfp_net_tlv_caps`.
- Important symbols/config: `nfp_net_tlv_caps_reset()`, `nfp_net_tlv_caps_parse()`, and `nfp_net_tls_parse_crypto_ops()`; supported TLVs include ME frequency, mailbox region, representor capability, CCM mailbox types, crypto ops, vNIC stats, and RX stream-scan crypto ops.
- Integration/risk notes: consumed during `nfp_net_alloc()` before most higher-level initialization, so parse failures are probe blockers. The visible risks are strict length/alignment validation and precedence rules between legacy/new crypto TLVs.
