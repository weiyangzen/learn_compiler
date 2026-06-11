## `sources/bpf-next/drivers/net/ethernet/ibm/ibmvnic.c`
Purpose: main implementation of the IBM Power virtual NIC driver. It manages CRQ/sCRQ control paths, long-term DMA buffer lifecycle, queue/NAPI/IRQ setup, login/capability negotiation with VIOS, data TX/RX, ethtool/netdev hooks, and reset/failover recovery.

Important symbols/configuration:
- Driver identity/module wiring: `ibmvnic_driver_name`, `MODULE_*`, `ibmvnic_netdev_ops`, `ibmvnic_ethtool_ops`, `ibmvnic_driver`.
- Control-plane sequencing: `ibmvnic_send_crq()`, `send_query_cap()`, `send_request_cap()`, `send_login()`, `ibmvnic_login()`, `ibmvnic_handle_crq()`.
- Queue setup/teardown: `init_crq_queue()`, `init_sub_crqs()`, `init_sub_crq_irqs()`, `release_sub_crqs()`, `reset_sub_crq_queues()`.
- Long-term DMA model: `alloc_long_term_buff()`, `alloc_ltb_set()`, `map_rxpool_buf_to_ltb()`, `map_txpool_buf_to_ltb()`.
- Data path: `replenish_rx_pool()`, `ibmvnic_poll()`, `ibmvnic_xmit()`, `ibmvnic_complete_tx()`.
- Reset/state machine: `do_reset()`, `do_hard_reset()`, `__ibmvnic_reset()`, `ibmvnic_reset()`, `wait_for_reset()`, `adapter_state_to_string()`.

Dependencies/integration:
- Deeply tied to Linux netdev/NAPI/ethtool APIs, DMA API, workqueues/tasklets/completions, CPU hotplug, and Power hypervisor interfaces (`plpar_hcall*`, `vio_*`, `xive_enabled()`).
- Uses protocol/ABI definitions and adapter layout from `ibmvnic.h`.
- Integrates with VIOS via CRQ/sCRQ messages and hypervisor interrupts rather than PCI/MMIO.

Risks:
- Reset/failover logic is intricate: multiple states, `rtnl`, RCU, spinlocks, workqueues, and completions interact; races around open/close/reset are the main maintenance hazard.
- DMA/long-term-buffer reuse is correctness-sensitive: mapping IDs, partial allocation reuse, and special reset cases avoid freeing on communication failure.
- TX/RX queue accounting is subtle: `free_map`, producer/consumer indices, `atomic_t used`, and indirect descriptor batching must stay consistent.
- Protocol parsing depends on endian conversions and buffer offsets from firmware responses; invalid/late responses are explicitly treated as fatal in some paths.

Study notes:
- Read in this order: probe/init (`ibmvnic_probe`, `ibmvnic_reset_init`), capability/login handshake, pool/LTB allocation, then TX/RX fast paths, then reset worker.
- The driver optimizes for persistent DMA mappings instead of per-packet map/unmap; that explains much of the pool/LTB complexity.
- `PARTIALSUCCESS`, `H_CLOSED`, and `H_PARAMETER` are important control-flow cases, not just errors.

## `sources/bpf-next/drivers/net/ethernet/ibm/ibmvnic.h`
Purpose: protocol and driver private ABI header. It defines CRQ/sCRQ message formats, capability/command enums, queue/buffer structs, reset/state enums, and the central `ibmvnic_adapter` state container used by `ibmvnic.c`.

Important symbols/configuration:
- Global constants: `IBMVNIC_MAX_QUEUES`, `IBMVNIC_MAX_IND_DESCS`, `IBMVNIC_SAFE_IND_DESC`, `IBMVNIC_TSO_BUF_SZ`, `IBMVNIC_TSO_BUFS`, `IBMVNIC_LTB_SET_SIZE`, `MAX_MAP_ID`.
- Wire-format structs/unions: `union ibmvnic_crq`, `union sub_crq`, `struct ibmvnic_login_buffer`, `struct ibmvnic_login_rsp_buffer`, `struct ibmvnic_query_ip_offload_buffer`, `struct ibmvnic_statistics`.
- Descriptor types/flags: `IBMVNIC_TX_DESC`, `IBMVNIC_HDR_DESC`, `IBMVNIC_HDR_EXT_DESC`, RX checksum/VLAN flags, TX offload flags.
- Protocol enums: `enum ibmvnic_commands`, `enum ibmvnic_capabilities`, `enum ibmvnic_rc_codes`, `enum ibmvnic_reset_reason`, `enum vnic_state`.
- Driver runtime objects: `ibmvnic_crq_queue`, `ibmvnic_sub_crq_queue`, `ibmvnic_rx_pool`, `ibmvnic_tx_pool`, `ibmvnic_long_term_buff`, `ibmvnic_adapter`.

Dependencies/integration:
- Pulls in Linux types/macros implicitly from C users; many layouts are `__packed __aligned(8)`, so this file is effectively part of the VIOS/firmware ABI.
- `ibmvnic_adapter` embeds Linux kernel primitives directly: `completion`, `mutex`, `spinlock_t`, `tasklet_struct`, `work_struct`, `delayed_work`, `cpumask_var_t`, `DECLARE_BITMAP`.

Risks:
- ABI sensitivity is high: changing packed struct fields, alignment, enum values, or descriptor flag bits would affect firmware communication.
- Several constants are coupled to implementation comments and buffer math (`IBMVNIC_IO_ENTITLEMENT_DEFAULT`, LTB sizing comments, `IBMVNIC_IND_MAX_ARR_SZ`).
- `struct ibmvnic_rx_buff_add_desc` uses a 24-bit bitfield in a packed struct; endian/layout assumptions deserve caution.

Study notes:
- Treat this as the protocol map for the `.c` file.
- `ibmvnic_adapter` is the best index for understanding driver subsystems because it groups queues, pools, negotiated capabilities, reset bookkeeping, and completions in one place.

## `sources/bpf-next/drivers/net/ethernet/intel/Kconfig`
Purpose: Kconfig menu for Intel Ethernet drivers. It exposes per-driver build options, dependency rules, and optional feature toggles for Intel NIC families.

Important symbols/configuration:
- Vendor gate: `NET_VENDOR_INTEL` wraps all Intel driver options.
- Shared submenus: `source "drivers/net/ethernet/intel/libeth/Kconfig"` and `libie/Kconfig`.
- Main drivers: `E100`, `E1000`, `E1000E`, `IGB`, `IGBVF`, `IXGBE`, `IXGBEVF`, `I40E`, `I40EVF`, `ICE`, `FM10K`, `IGC`, plus `source .../idpf/Kconfig`.
- Feature toggles layered on primary drivers: `E1000E_HWTS`, `IGB_HWMON`, `IGB_DCA`, `IXGBE_HWMON`, `IXGBE_DCA`, `IXGBE_DCB`, `IXGBE_IPSEC`, `IXGBEVF_IPSEC`, `I40E_DCB`, `ICE_HWMON`, `ICE_SWITCHDEV`, `ICE_HWTS`, `IGC_LEDS`.
- Migration alias: `IAVF` is a silent symbol selected by `I40EVF` to preserve old config behavior while building `iavf`.

Dependencies/integration:
- Expresses kernel-feature coupling such as `PCI`, `PCI_MSI`, `PTP_1588_CLOCK_OPTIONAL`, `DEBUG_FS`, `NET_DEVLINK`, `PLDMFW`, `GNSS`, `DPLL`, `XFRM_OFFLOAD`, `LEDS_CLASS`.
- Several drivers `select` shared internal libraries (`LIBIE`, `LIBIE_ADMINQ`, `LIBETH_XDP`) and subsystem support.

Risks:
- Silent `select` chains can expand build surface unexpectedly.
- `IAVF`/`I40EVF` aliasing is easy to misread: `CONFIG_IAVF` mirrors `CONFIG_I40EVF`, but the user-facing prompt remains on `I40EVF`.
- Optional feature booleans often depend on built-in/module compatibility constraints like `!(DRIVER=y && FEATURE=m)`.

Study notes:
- For build reasoning, start from the target driver symbol, then trace `depends on` and `select`.
- This file is useful for mapping which Intel families share common internal libraries versus standalone code.

## `sources/bpf-next/drivers/net/ethernet/intel/Makefile`
Purpose: build manifest for Intel Ethernet drivers. It maps Kconfig symbols to subdirectories or objects compiled under `drivers/net/ethernet/intel/`.

Important symbols/configuration:
- Shared components: `obj-$(CONFIG_LIBETH) += libeth/`, `obj-y += libie/`.
- Driver mappings: `E100 -> e100.o`; most others map to directories (`e1000/`, `e1000e/`, `igb/`, `igc/`, `igbvf/`, `ixgbe/`, `ixgbevf/`, `i40e/`, `iavf/`, `fm10k/`, `ice/`, `idpf/`).

Dependencies/integration:
- Reflects the Kconfig namespace directly; build activation depends on those symbols being enabled.
- `libie/` is unconditional (`obj-y`), so its code is always built inside this subtree, unlike `libeth/`.

Risks:
- The unconditional `libie/` means it is part of the build regardless of individual Intel NIC selections; changes there have wider impact than per-driver directories.
- Symbol-to-directory mapping hides the `I40EVF` to `IAVF` naming transition at build time: the Makefile keys off `CONFIG_IAVF`, not `CONFIG_I40EVF`.

Study notes:
- Use alongside `Kconfig`: Kconfig explains when a symbol exists; this Makefile shows what source tree it activates.
- Good quick index for locating the actual implementation directory for a given Intel driver symbol.
