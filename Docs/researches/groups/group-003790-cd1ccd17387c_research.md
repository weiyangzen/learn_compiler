## `sources/bpf-next/include/linux/mtd/ubi.h`
- Purpose: internal UBI kernel API for opening volumes, querying device/volume metadata, logical eraseblock I/O, and volume notifications.
- Important symbols: `UBI_ALL`, `UBI_MAX_SG_COUNT`, open modes (`UBI_READONLY`..`UBI_METAONLY`), `struct ubi_volume_info`, `struct ubi_device_info`, `struct ubi_sgl`, notification types, and core ops like `ubi_open_volume*()`, `ubi_leb_read/write/change/erase/map()`, `ubi_sync()`.
- Dependencies/integration: pulls in `linux/scatterlist.h` and `mtd/ubi-user.h`; exposes both metadata (`dev_t`, `struct device *`) and data-path APIs for filesystem/MTD-facing code.
- Risks/study notes: `ubi_sgl_init()` only resets cursors and explicitly does not initialize the underlying scatterlist; `used_bytes/used_ebs` semantics differ for static vs dynamic volumes; `upd_marker` and `corrupted` are mutually exclusive damage signals with different recovery meaning.

## `sources/bpf-next/include/linux/mtd/xip.h`
- Purpose: XIP-support glue for MTD, especially for code that must operate while flash is not in array mode.
- Important symbols: `__xipram`, required arch hooks from `asm/mtd-xip.h` (`xip_irqpending`, `xip_currtime`, `xip_elapsed_since`, `xip_iprefetch`, `xip_cpu_idle`).
- Dependencies/integration: enabled only under `CONFIG_MTD_XIP`; `CONFIG_XIP_KERNEL` relocates marked functions into `.xiptext`.
- Risks/study notes: fallback definitions keep code buildable but degrade runtime behavior; the warnings explicitly note that missing arch primitives can make the system unresponsive during erase/write operations.

## `sources/bpf-next/include/linux/mtio.h`
- Purpose: compat-ioctl helpers for tape drivers, defining 32-bit userspace layouts and copyout wrappers.
- Important symbols: `struct mtget32`, `struct mtpos32`, `MTIOCGET32`, `MTIOCPOS32`, `put_user_mtget()`, `put_user_mtpos()`.
- Dependencies/integration: bridges native kernel `struct mtget/mtpos` from `uapi/linux/mtio.h` to compat syscalls via `in_compat_syscall()`, `copy_to_user()`, and `put_user()`.
- Risks/study notes: only covers copy-to-user direction; callers still own ioctl dispatch and source struct population. The wrappers normalize failures to `-EFAULT`.

## `sources/bpf-next/include/linux/mutex.h`
- Purpose: public mutex API and initialization/locking macros for sleeping mutual exclusion.
- Important symbols: `mutex_init`, `DEFINE_MUTEX`, `mutex_lock*`, `mutex_trylock`, `mutex_unlock`, `atomic_dec_and_mutex_lock`, `devm_mutex_init`, and lock-guard helpers from `linux/cleanup.h`.
- Dependencies/integration: behavior splits on `CONFIG_PREEMPT_RT` and `CONFIG_DEBUG_LOCK_ALLOC/CONFIG_DEBUG_MUTEXES`; underlying storage comes from `mutex_types.h`.
- Risks/study notes: initialization path is configuration-sensitive (`mutex_init_generic`, lockdep init, RT init); API contracts are stricter than spinlocks and intended only for process context. Guard macros imply newer scoped-locking style is available and part of the intended integration surface.

## `sources/bpf-next/include/linux/mutex_api.h`
- Purpose: compatibility/shim header that simply re-exports `linux/mutex.h`.
- Important symbols: none beyond the include itself.
- Dependencies/integration: lets code include `mutex_api.h` without duplicating the full API definition.
- Risks/study notes: no independent logic here; any semantic changes come entirely from `mutex.h`.

## `sources/bpf-next/include/linux/mutex_types.h`
- Purpose: defines the concrete `struct mutex` layout for non-RT and PREEMPT_RT kernels.
- Important symbols: `context_lock_struct(mutex)` fields for owner tracking, wait lock, optional optimistic spin queue, debug magic, and lockdep map; RT variant wraps `struct rt_mutex_base`.
- Dependencies/integration: depends on config toggles like `CONFIG_MUTEX_SPIN_ON_OWNER`, `CONFIG_DEBUG_MUTEXES`, `CONFIG_DEBUG_LOCK_ALLOC`, and `CONFIG_PREEMPT_RT`.
- Risks/study notes: comments explicitly forbid memset/copy-style initialization and document ownership/lifetime rules; layout divergence means code must treat mutexes opaquely and use only the API.

## `sources/bpf-next/include/linux/mux/consumer.h`
- Purpose: consumer-side API for selecting and releasing multiplexer states.
- Important symbols: `mux_control_select*_delay`, `mux_state_select*_delay`, try-select variants, `mux_control_deselect`, `mux_control_get/put`, and devm getters.
- Dependencies/integration: gated by `CONFIG_MULTIPLEXER`; forward-declares `struct mux_control` and `struct mux_state` so clients can consume the API without driver internals.
- Risks/study notes: disabled-config stubs return `-EOPNOTSUPP`, `ERR_PTR(-EOPNOTSUPP)`, or `NULL` depending on “required vs optional” semantics; callers must handle all three patterns correctly.

## `sources/bpf-next/include/linux/mux/driver.h`
- Purpose: driver-side API and data model for registering mux controller chips.
- Important symbols: `struct mux_control_ops`, `struct mux_control`, `struct mux_chip`, `mux_chip_alloc/register/unregister/free`, devm variants, `mux_chip_priv()`, `mux_control_get_index()`.
- Dependencies/integration: ties into the device model (`struct device` embedded in `mux_chip`) and DT idle-state bindings via `dt-bindings/mux/mux.h`.
- Risks/study notes: comments restrict what mux drivers may mutate before registration (`states`, `idle_state`) and forbid direct writes to `cached_state`; `mux[] __counted_by(controllers)` indicates flexible-array/bounds-awareness is ABI-relevant.

## `sources/bpf-next/include/linux/mv643xx_eth.h`
- Purpose: platform-data contract for the Marvell MV643xx Ethernet driver.
- Important symbols: register-offset constants, shared/port device names, `struct mv643xx_eth_shared_platform_data`, `struct mv643xx_eth_platform_data`, PHY address macros.
- Dependencies/integration: couples platform/board code to the Ethernet driver using `platform_device`, `device_node`, PHY settings, SRAM descriptor locations, and queue sizing.
- Risks/study notes: many fields are override knobs rather than negotiated capabilities; invalid queue/SRAM sizing can likely break descriptor placement. MAC address override is conditional on being valid.

## `sources/bpf-next/include/linux/mv643xx_i2c.h`
- Purpose: minimal platform-data header for the MV64xxx I2C controller.
- Important symbols: `MV64XXX_I2C_CTLR_NAME`, `struct mv64xxx_i2c_pdata` with `freq_m`, `freq_n`, and millisecond `timeout`.
- Dependencies/integration: intended for platform device registration / driver probe configuration.
- Risks/study notes: no validation helpers are present here; timing correctness depends entirely on caller-supplied divisors and timeout.

## `sources/bpf-next/include/linux/mvebu-pmsu.h`
- Purpose: exposes a PMSU DFS request hook for Armada/MVEBU v7 systems.
- Important symbols: `mvebu_pmsu_dfs_request(int cpu)`.
- Dependencies/integration: real implementation only exists under `CONFIG_MACH_MVEBU_V7`; otherwise the inline stub returns `-ENODEV`.
- Risks/study notes: callers must treat absence of platform support as a normal runtime case.

## `sources/bpf-next/include/linux/mxm-wmi.h`
- Purpose: small interface for MXM WMI GPU adapter control/query calls.
- Important symbols: adapter constants (`MXM_MXDS_ADAPTER_*`) and functions `mxm_wmi_call_mxds()`, `mxm_wmi_call_mxmx()`, `mxm_wmi_supported()`.
- Dependencies/integration: consumer code uses this header as a feature probe and call surface into the MXM WMI driver.
- Risks/study notes: both discrete adapter constants are `0x0`, so caller intent must come from the specific API used, not the constant value alone.

## `sources/bpf-next/include/linux/namei.h`
- Purpose: core VFS pathname lookup and dentry-operation API surface.
- Important symbols: lookup flags (`LOOKUP_*`), `MAXSYMLINKS`, `MAX_NESTED_LINKS`, path helpers like `user_path_at()`, `kern_path()`, `vfs_path_lookup()`, creation/removal helpers, rename helpers, `mode_strip_umask()`, `retry_estale()`.
- Dependencies/integration: sits at the boundary of VFS pathwalk, dentry locking, mount traversal, namespace scoping, and ACL/umask behavior.
- Risks/study notes: flags combine pathwalk mode, final-component intent, and security scoping; misuse can change symlink, mount, or creation semantics materially. The start/end helper pairs imply strict lock/lifetime discipline around dentries and rename state.

## `sources/bpf-next/include/linux/nd.h`
- Purpose: internal NVDIMM/libnvdimm kernel API covering device drivers, namespaces, notification, and perf PMU integration.
- Important symbols: `enum nvdimm_event`, `enum nvdimm_claim_class`, `struct nvdimm_pmu`, `struct nd_device_driver`, namespace structs (`nd_namespace_common/io/pmem`), `nvdimm_read_bytes()`, `nvdimm_write_bytes()`, driver registration helpers.
- Dependencies/integration: depends on the device model, perf (`CONFIG_PERF_EVENTS`), badblocks tracking, resources, and `linux/ndctl.h`.
- Risks/study notes: namespace I/O is callback-driven through `rw_bytes`, so correctness depends on per-namespace implementation. Claiming is modeled via `claim` and `claim_class`; cross-personality ownership conflicts are part of the design surface.

## `sources/bpf-next/include/linux/ndctl.h`
- Purpose: tiny internal wrapper over the ndctl UAPI, adding kernel-only constants.
- Important symbols: `ND_MIN_NAMESPACE_SIZE = PAGE_SIZE`.
- Dependencies/integration: includes `uapi/linux/ndctl.h`; used by libnvdimm code that needs the minimum namespace size constant in kernel space.
- Risks/study notes: almost no logic here; the main point is to keep kernel code aligned with UAPI definitions.

## `sources/bpf-next/include/linux/net.h`
- Purpose: central kernel networking/socket API header, defining socket objects, protocol ops, family registration, and kernel socket helpers.
- Important symbols: `sockopt_t`, `enum socket_flags`, `enum sock_type`, `struct socket_wq`, `struct socket`, `read_descriptor_t`, `struct proto_ops`, `struct net_proto_family`, socket lifecycle functions (`sock_create*`, `sock_release`, `sock_sendmsg`, `kernel_*` helpers), ratelimited logging macros.
- Dependencies/integration: spans file/socket integration, poll/wait queues, RCU, uio/iov iterators, kernel messaging, and module aliasing for protocol families.
- Risks/study notes: `proto_ops` is a large ABI-like contract for protocol stacks; several callbacks have non-obvious invariants documented inline, especially `recvmsg` and the “sock lock already held” section. `sendpage_ok()` shows explicit VM assumptions that affect zero-copy/sendpage safety.

## `sources/bpf-next/include/linux/net/intel/i40e_client.h`
- Purpose: client interface between the Intel i40e LAN driver and auxiliary clients such as RDMA.
- Important symbols: version macros/structs, `struct i40e_info`, `struct i40e_ops`, `struct i40e_client_ops`, queue/vector structs, `struct i40e_client`, `struct i40e_client_instance`, register/unregister functions.
- Dependencies/integration: binds `net_device`, `pci_dev`, MSI-X, auxiliary bus, virtchnl messaging, and QoS/vector metadata into a client-facing contract.
- Risks/study notes: interface versioning is explicit and should gate compatibility. Several embedded pointers (`qvlist_info`, `msix_entries`, `ops`) imply lifetime coordination between LAN core and client is critical.

## `sources/bpf-next/include/linux/net/intel/iidc_rdma.h`
- Purpose: generic IIDC RDMA auxiliary-device interface for Intel LAN core drivers.
- Important symbols: RDMA event bitmap types, reset/protocol enums, `struct iidc_rdma_core_dev_info`, auxiliary device/driver wrapper structs, `event_handler` callback.
- Dependencies/integration: uses the auxiliary bus to expose RDMA-capable LAN devices and notify consumers about MTU/TC/reset/error events.
- Risks/study notes: `DECLARE_BITMAP(type, IIDC_RDMA_EVENT_NBITS)` suggests events may be combined, not single-valued. `iidc_priv` is an untyped escape hatch and pushes type safety to the owning driver pair.

## `sources/bpf-next/include/linux/net/intel/iidc_rdma_ice.h`
- Purpose: ICE-specific IIDC RDMA extensions for queue-set management, resets, QoS, and MSI-X/vector handling.
- Important symbols: `struct iidc_rdma_qset_params`, QoS structs, `struct iidc_rdma_priv_dev_info`, and functions like `ice_add_rdma_qset()`, `ice_rdma_request_reset()`, `ice_alloc_rdma_qvector()`.
- Dependencies/integration: extends the generic IIDC core device info with ICE-specific QoS state, `net_device`, MMIO base, DCB/DSCP mappings, and queue topology IDs.
- Risks/study notes: TEID, QS handles, vport IDs, and TC mappings are tightly coupled control-plane identifiers; mis-synchronization with firmware or LAN core would be hard to debug.

## `sources/bpf-next/include/linux/net/intel/iidc_rdma_idpf.h`
- Purpose: IDPF-specific IIDC RDMA interface for vport devices, control, reset, VC messaging, and mapped memory exposure.
- Important symbols: `struct iidc_rdma_vport_dev_info`, vport auxiliary device/driver wrappers, `enum iidc_function_type`, `struct iidc_rdma_lan_mapped_mem_region`, IDPF helper functions.
- Dependencies/integration: layered on the auxiliary bus; relates per-vport RDMA consumers to both a vport auxiliary device and a core auxiliary device.
- Risks/study notes: little-endian fields in `iidc_rdma_lan_mapped_mem_region` and `num_memory_regions` make firmware/shared-memory ABI handling explicit. `__always_unused` on reset type hints some backends intentionally ignore parts of the generic API.

## `sources/bpf-next/include/linux/net/intel/libie/adminq.h`
- Purpose: firmware Admin Queue protocol definitions for Intel Ethernet “libie” code, including descriptors, command payloads, capability records, error codes, and logging opcodes.
- Important symbols: `LIBIE_CHECK_STRUCT_LEN`, `LIBIE_AQ_MAX_BUF_LEN`, many AQ payload structs, capability IDs, `enum libie_adminq_opc`, `struct libie_aq_desc`, AQ flag bits, `enum libie_aq_err`, `libie_aq_raw()`, `libie_aq_str()`.
- Dependencies/integration: pure ABI/binary-tooling header; uses packed fixed-width LE types and compile-time `static_assert` size checks to match firmware layout.
- Risks/study notes: this file is highly layout-sensitive; every struct length is asserted and should be treated as wire format. The command union in `libie_aq_desc` means opcodes and payload interpretation must stay perfectly aligned.

## `sources/bpf-next/include/linux/net/intel/libie/fwlog.h`
- Purpose: firmware logging control/data structures and optional runtime API for libie-based drivers.
- Important symbols: `enum libie_fwlog_level`, `struct libie_fwlog_cfg`, ring-buffer structs, `struct libie_fwlog` with embedded tagged API group, and `libie_fwlog_init/deinit/reregister/get_fwlog_data()`.
- Dependencies/integration: built on top of `adminq.h`; integrates with PCI devices, debugfs, and a driver-supplied `send_cmd` callback. Availability is gated by `CONFIG_LIBIE_FWLOG`.
- Risks/study notes: config distinguishes requested registration vs observed registration state via option bits. The ring state (`index/head/tail/size`) is visible but no locking semantics are shown here, so concurrency rules live elsewhere.

## `sources/bpf-next/include/linux/net/intel/libie/pctype.h`
- Purpose: enumerates hardware packet-classifier type IDs used for RSS/hash enable programming and virtchnl communication.
- Important symbols: `enum libie_filter_pctype` values for IPv4/IPv6/FCoE/L2 packet classes.
- Dependencies/integration: intended for code that programs HENA-like registers or exchanges pctype bitmasks with firmware/virtchnl peers.
- Risks/study notes: comments call out gaps/reserved values and hardware support differences for XL710/X710, so consumers must not assume a dense or universally supported enum space.

## `sources/bpf-next/include/linux/net/intel/libie/rx.h`
- Purpose: receive-path constants and packet-type parsing helper for libie drivers.
- Important symbols: `LIBIE_MAX_RX_BUF_LEN`, `LIBIE_RX_BUF_LEN()`, `LIBIE_MAX_RX_FRM_LEN()`, `LIBIE_MAX_MTU`, `LIBIE_RX_PT_NUM`, `libie_rx_pt_lut`, `libie_rx_pt_parse()`.
- Dependencies/integration: built atop `net/libeth/rx.h`; converts hardware packet type indexes into parsed `struct libeth_rx_pt` records.
- Risks/study notes: `libie_rx_pt_parse()` clamps out-of-range packet types to entry 0, so bad descriptor values fail soft rather than fault. MTU/frame limits are expressed as the min of SW and HW constraints.

## `sources/bpf-next/include/linux/net_tstamp.h`
- Purpose: in-kernel helpers and extended data structures for hardware timestamping configuration.
- Important symbols: software/hardware flag masks, `struct hwtstamp_provider_desc`, `struct hwtstamp_provider`, `struct kernel_hwtstamp_config`, conversion helpers, `kernel_hwtstamp_config_changed()`.
- Dependencies/integration: wraps `uapi/linux/net_tstamp.h` and ethtool netlink generated enums; bridges legacy ioctl-visible `struct hwtstamp_config` to a richer kernel-only representation.
- Risks/study notes: `kernel_hwtstamp_config` carries extra routing metadata (`source`, `qualifier`, `ifr`, `copied_to_user`) not representable in UAPI, so lower drivers using only legacy structs can silently lose context.

## `sources/bpf-next/include/linux/netdev_features.h`
- Purpose: canonical network device feature-bit definitions, masks, and helper iteration utilities.
- Important symbols: `netdev_features_t`, `NETIF_F_*_BIT` enum, feature macros, `find_next_netdev_feature()`, `for_each_netdev_feature`, masks like `NETIF_F_GSO_MASK`, `NETIF_F_CSUM_MASK`, `NETIF_F_ONE_FOR_ALL`, `NETIF_F_ALL_FOR_ALL`, `netdev_base_features()`.
- Dependencies/integration: used across net/core, drivers, ethtool, and upper/lower device feature negotiation; comments explicitly tie new bits to docs and feature string tables elsewhere.
- Risks/study notes: bit positions are ABI-adjacent because userspace tooling and feature string arrays depend on them. Group masks encode semantic propagation rules across stacked devices, so changing them affects inheritance and negotiation behavior system-wide.
