## `sources/bpf-next/include/uapi/linux/virtio_i2c.h`
Purpose: UAPI for virtio I2C adapter request/response headers. Key ABI is `struct virtio_i2c_out_hdr` (`addr`, padded `flags`) plus `struct virtio_i2c_in_hdr` (`status`), with feature bit `VIRTIO_I2C_F_ZERO_LENGTH_REQUEST` and per-message flags `VIRTIO_I2C_FLAGS_FAIL_NEXT`/`VIRTIO_I2C_FLAGS_M_RD`. Dependencies are `linux/const.h` and `linux/types.h`; integration role is frontend/backend agreement for virtqueue payload layout. Risk/study note: little-endian fields and flag semantics are the whole contract here; zero-length request support must be feature-gated.

## `sources/bpf-next/include/uapi/linux/virtio_ids.h`
Purpose: canonical virtio device ID registry. It defines stable IDs for transport/device matching, including `VIRTIO_ID_I2C_ADAPTER`, `VIRTIO_ID_SPI`, and transitional IDs in the `0x1000+` range. No structs, just numeric constants consumed across drivers, transports, and userspace tooling. Risk/study note: ID allocation is ABI; gaps and legacy transitional IDs must not be renumbered.

## `sources/bpf-next/include/uapi/linux/virtio_input.h`
Purpose: virtio input device config/event ABI. Important symbols are `enum virtio_input_config_select`, `struct virtio_input_config` with 128-byte union payload, device ID/absinfo structs, and `struct virtio_input_event` for event transport. Depends only on `linux/types.h`; integration role is config-space interpretation plus event queue payload definition. Risk/study note: `select`/`subsel` drive union interpretation, so mismatched size handling or endian conversion on `absinfo`/IDs breaks compatibility.

## `sources/bpf-next/include/uapi/linux/virtio_iommu.h`
Purpose: full virtio-iommu wire format, including config, attach/detach/map/unmap/probe requests, status codes, and fault reporting. Important symbols: feature bits `VIRTIO_IOMMU_F_*`, request type/status enums, mapping flags, `struct virtio_iommu_req_*`, flexible-array `virtio_iommu_req_probe`, and `struct virtio_iommu_fault`. Depends on `linux/types.h`; integration role is device/driver/backend ABI for DMA-domain management. Risks: many packed semantic assumptions without explicit `packed`; probe properties are variable-length and 8-byte aligned by contract, so parser correctness matters.

## `sources/bpf-next/include/uapi/linux/virtio_mem.h`
Purpose: virtio-mem device ABI for dynamic memory hotplug-like management. Key pieces are request/response types (`PLUG`, `UNPLUG`, `UNPLUG_ALL`, `STATE`), state/result enums, `struct virtio_mem_req`/`resp`, feature bits, and `struct virtio_mem_config` describing block size, region, usable size, plugged size, and requested size. Dependencies include `virtio_types.h`, `virtio_ids.h`, and `virtio_config.h`; integration role is control-queue protocol plus config-space contract. Risk/study note: this header mixes mutable and immutable config fields and relies on `__virtio*` types, so legacy/native-endian vs modern/little-endian behavior is central.

## `sources/bpf-next/include/uapi/linux/virtio_mmio.h`
Purpose: register map for the virtio MMIO transport. Important symbols are register offsets (`VIRTIO_MMIO_MAGIC_VALUE` through `VIRTIO_MMIO_CONFIG`), legacy-only guards (`VIRTIO_MMIO_NO_LEGACY`), shared-memory region registers, and interrupt bits `VIRTIO_MMIO_INT_*`. No structs; integration role is platform/SoC transport programming model for device discovery, feature negotiation, queue setup, and config access. Risk/study note: legacy vs modern register subsets are compile-time gated and must match device version expectations.

## `sources/bpf-next/include/uapi/linux/virtio_net.h`
Purpose: very broad virtio-net UAPI covering feature negotiation, config space, RX/TX headers, control virtqueue commands, RSS/hash/offload/notification coalescing, and device statistics. Important symbols include many `VIRTIO_NET_F_*` feature bits, `struct virtio_net_config`, `struct virtio_net_hdr_v1` and legacy header variants, control command classes (`CTRL_RX`, `CTRL_MAC`, `CTRL_MQ`, `CTRL_STATS`, etc.), and stats reply record structs. Dependencies: `types.h`, `virtio_ids.h`, `virtio_config.h`, `virtio_types.h`, `if_ether.h`; integration role is the main guest/device ABI for networking data path and control plane. Risks: heavy legacy compatibility, packed layout, flexible/variable-length payloads, and feature-conditioned struct interpretation make this one of the highest ABI-complexity headers here.

## `sources/bpf-next/include/uapi/linux/virtio_pci.h`
Purpose: virtio PCI transport ABI, covering legacy I/O layout, modern PCI capabilities, common config, and newer admin-command structures. Important symbols are legacy offsets (`VIRTIO_PCI_HOST_FEATURES`, `QUEUE_PFN`, etc.), capability IDs (`COMMON_CFG`, `NOTIFY_CFG`, `SHARED_MEMORY_CFG`, `VENDOR_CFG`), `struct virtio_pci_cap*`, `virtio_pci_common_cfg`, `virtio_pci_modern_common_cfg`, and extensive admin command structs/opcodes. Dependencies: `linux/types.h`, `linux/const.h`; integration role is transport discovery/configuration over PCI and device-part/admin management. Risks: legacy and modern ABI live together; comments explicitly warn against `sizeof` on `virtio_pci_modern_common_cfg`, and the admin protocol adds many flexible-array payloads that need careful bounds handling.

## `sources/bpf-next/include/uapi/linux/virtio_pcidev.h`
Purpose: message ABI for a virtual PCI device control channel over virtio. Core symbols are `enum virtio_pcidev_ops` and `struct virtio_pcidev_msg` with flexible `data[]`; operations cover config reads/writes, BAR MMIO, memset, INTx, MSI, and PME. Depends on `linux/types.h`; integration role is emulating PCI config/MMIO/interrupt operations across a virtio transport. Risk/study note: fields are native-endian except operation payload data often representing little-endian MMIO/config contents, so callers must not assume uniform byte order.

## `sources/bpf-next/include/uapi/linux/virtio_pmem.h`
Purpose: minimal UAPI for virtio-pmem config and flush command/response. Key items are feature bit `VIRTIO_PMEM_F_SHMEM_REGION`, `VIRTIO_PMEM_SHMEM_REGION_ID`, `struct virtio_pmem_config`, request type `FLUSH`, and tiny req/resp structs. Depends on `types.h`, `virtio_ids.h`, `virtio_config.h`; integration role is exposing pmem range plus flush semantics. Risk/study note: semantics are intentionally sparse; actual persistence correctness depends on command ordering outside this header.

## `sources/bpf-next/include/uapi/linux/virtio_ring.h`
Purpose: core virtqueue ring ABI used by essentially all virtio devices. Important symbols are descriptor flags, event-suppression flags, feature bits `VIRTIO_RING_F_INDIRECT_DESC`/`EVENT_IDX`, legacy split-ring structs, packed-ring structs, alignment typedef tricks, and helper inlines `vring_init`, `vring_size`, `vring_need_event`. Dependencies: `linux/types.h`, `linux/virtio_types.h`; integration role is the foundational shared-memory queue format. Risks: alignment and endianness are critical; the typedef-based alignment comments explain why casual refactoring would silently break ABI.

## `sources/bpf-next/include/uapi/linux/virtio_rng.h`
Purpose: placeholder UAPI header for virtio RNG devices. It only includes `virtio_ids.h` and `virtio_config.h`, so the integration role is mostly type/ID discovery rather than device-specific structs. Risk/study note: absence of extra ABI here means the device relies on generic virtqueue/config conventions elsewhere.

## `sources/bpf-next/include/uapi/linux/virtio_rtc.h`
Purpose: virtio RTC/time service wire format with read, capability, cross-timestamp, and alarm operations plus alarm notifications. Key symbols are request type namespaces (`READ`, `CFG`, `CLOCK_CAP`, `SET_ALARM`, etc.), common head/resp/notif headers, status codes, counter IDs, clock types, smearing flags, and union wrappers for requestq/responseq/alarmq. Depends on `linux/types.h`; integration role is structured request/response ABI for multi-clock virtual RTC devices. Risks: several fields intentionally mirror emerging shared conventions with `vmclock-abi`; clock/alarm semantics depend on precise message type matching and little-endian handling.

## `sources/bpf-next/include/uapi/linux/virtio_scmi.h`
Purpose: tiny virtio SCMI capability/queue definition header. Important symbols are feature bits `VIRTIO_SCMI_F_P2A_CHANNELS` and `VIRTIO_SCMI_F_SHARED_MEMORY`, plus queue indices `VIRTIO_SCMI_VQ_TX`/`RX`. Depends on `linux/virtio_types.h`; integration role is transport framing for SCMI messages implemented elsewhere. Risk/study note: there is no message struct here, so queue numbering and feature negotiation are the only local ABI.

## `sources/bpf-next/include/uapi/linux/virtio_scsi.h`
Purpose: virtio-scsi request/response/config/event ABI. Important symbols include request/response structs for SCSI commands and PI variants, TMF/AN control requests, `virtio_scsi_event`, `virtio_scsi_config`, feature bits, response codes, TMF subtypes, and async event reasons. Depends on `linux/virtio_types.h`; integration role is block/storage transport over virtqueues. Risks: packed structs and configurable `VIRTIO_SCSI_CDB_SIZE`/`SENSE_SIZE` make compile-time size expectations important.

## `sources/bpf-next/include/uapi/linux/virtio_snd.h`
Purpose: extensive virtio sound ABI covering config space, queue topology, common request/status/event headers, jack control, PCM control and I/O, channel maps, and mixer/control-element metadata. Important symbols are feature bit `VIRTIO_SND_F_CTLS`, queue enum, request/event/status code namespaces, `virtio_snd_config`, PCM format/rate enums, info/set-param structs, chmap positions, and control element descriptors/values/events. Depends on `linux/virtio_types.h`; integration role is complete userspace/kernel/backend contract for virtual audio devices. Risks: many enums are used as bit positions in masks, several large union/value structs exist, and control element payload interpretation is type-dependent.

## `sources/bpf-next/include/uapi/linux/virtio_spi.h`
Purpose: virtio SPI adapter ABI for controller capabilities and per-transfer descriptors/results. Important symbols are mode bits (`CPHA`, `CPOL`, `CS_HIGH`, `LSB_FIRST`, `LOOP`), `struct virtio_spi_config`, bus-width support masks, `struct spi_transfer_head`, and `struct spi_transfer_result`. Dependencies: `types.h`, `virtio_config.h`, `virtio_ids.h`, `virtio_types.h`; integration role is config-space capabilities plus per-transfer virtqueue metadata. Risks: capability fields are bit-encoded policy, transfer head has many timing parameters, and the include guard name typo (`_LINUX_VIRTIO_VIRTIO_SPI_H`) is harmless but notable.

## `sources/bpf-next/include/uapi/linux/virtio_types.h`
Purpose: defines `__virtio16/32/64` as endian-annotated transport types. The main rule is in comments: legacy mode uses native-endian `__u*`, modern virtio uses little-endian `__le*`. Depends on `linux/types.h`; integration role is shared type vocabulary for nearly all virtio UAPI headers. Risk/study note: this abstraction is easy to misuse if code assumes `__virtio*` always means little-endian.

## `sources/bpf-next/include/uapi/linux/virtio_vsock.h`
Purpose: virtio-vsock config/event/header ABI. Important symbols are feature `VIRTIO_VSOCK_F_SEQPACKET`, `struct virtio_vsock_config`, transport reset event ID, `struct virtio_vsock_hdr`, socket type/op enums, shutdown flags, and seqpacket end markers. Depends on `types.h`, `virtio_ids.h`, `virtio_config.h`; integration role is the transport packet format for AF_VSOCK over virtio. Risk/study note: all fields are packed little-endian; credit-based flow-control values in the header are ABI-significant.

## `sources/bpf-next/include/uapi/linux/vm_sockets.h`
Purpose: generic AF_VSOCK userspace socket API, not transport-specific. Important symbols are socket options (`SO_VM_SOCKETS_*`), address constants (`VMADDR_CID_*`, `VMADDR_PORT_ANY`), `VMADDR_FLAG_TO_HOST`, version helpers, `struct sockaddr_vm`, `IOCTL_VM_SOCKETS_GET_LOCAL_CID`, and zerocopy cmsg identifiers. Dependencies: standard `sys/socket.h` outside kernel, plus `linux/socket.h` and `linux/types.h`; integration role is libc/userspace-visible socket ABI. Risks: 32/64-bit compatibility logic around `SO_VM_SOCKETS_CONNECT_TIMEOUT` is subtle, and `sockaddr_vm` size is intentionally tied to `struct sockaddr`.

## `sources/bpf-next/include/uapi/linux/vm_sockets_diag.h`
Purpose: sock_diag request/response ABI for enumerating AF_VSOCK sockets. It defines `struct vsock_diag_req` and `struct vsock_diag_msg` with family/type/state/shutdown/CID/port/cookie fields. Depends only on `linux/types.h`; integration role is netlink diagnostics tooling. Risk/study note: several request fields are documented as reserved/must be zero, so forward compatibility depends on callers honoring that.

## `sources/bpf-next/include/uapi/linux/vmclock-abi.h`
Purpose: shared-memory ABI for exposing live-migration-aware clock state to guests/userspace. Important symbols are `struct vmclock_abi`, magic/version, counter/time type enums aligned with virtio-rtc naming, seqcount-protected dynamic fields, disruption markers, flags for validity/error/monotonicity/notification, leap metadata, counter-period calibration, absolute time, and VM generation counter. Depends on `linux/types.h`; integration role is a vDSO-like host/guest timing contract. Risks: readers must implement seqcount-style sampling correctly, and fields mix constant region metadata with frequently updated state.

## `sources/bpf-next/include/uapi/linux/vmcore.h`
Purpose: UAPI for vmcore device-dump descriptors and recoverable hardware error categories. Important symbols are `VMCOREDD_NOTE_NAME`, `VMCOREDD_MAX_NAME_BYTES`, `struct vmcoredd_header`, and `enum hwerr_error_type`. Depends on `linux/types.h`; integration role is crash dump note formatting and device-specific dump metadata. Risk/study note: fixed-size name fields imply truncation/formatting constraints for dump producers.

## `sources/bpf-next/include/uapi/linux/vsockmon.h`
Purpose: capture-format header for vsock packet monitoring. Important pieces are `struct af_vsockmon_hdr`, op enum (`CONNECT`, `DISCONNECT`, `CONTROL`, `PAYLOAD`), and transport enum currently naming virtio transport with `struct virtio_vsock_hdr`. Depends on `linux/virtio_vsock.h`; integration role is pcap-like decoding boundary for AF_VSOCK traffic. Risk/study note: header intentionally duplicates some transport information; consumers must use `len`/`transport` before parsing transport-specific bytes.

## `sources/bpf-next/include/uapi/linux/vt.h`
Purpose: virtual terminal ioctl ABI. Key symbols are console limits, mode/state/resize/event structs, and ioctl numbers such as `VT_GETMODE`, `VT_ACTIVATE`, `VT_WAITEVENT`, and `VT_GETCONSIZECSRPOS`. Depends on `linux/ioctl.h` and `linux/types.h`; integration role is userspace control of Linux VTs. Risk/study note: comments note `VT_GETSTATE` limitation for consoles >=16 because state is returned in a `short`.

## `sources/bpf-next/include/uapi/linux/vtpm_proxy.h`
Purpose: ioctl ABI for creating proxy TPM devices. Important symbols are `enum vtpm_proxy_flags`, `struct vtpm_proxy_new_dev`, `VTPM_PROXY_IOC_NEW_DEV`, and vendor locality command constants. Dependencies: `linux/types.h`, `linux/ioctl.h`; integration role is userspace provisioning/control of virtual TPM proxy endpoints. Risk/study note: one ioctl both allocates and returns device identifiers/file descriptor metadata, so struct field directionality matters.

## `sources/bpf-next/include/uapi/linux/wait.h`
Purpose: exported wait/waitid flag and selector constants. Important symbols are `WNOHANG`, `WEXITED`, `WNOWAIT`, clone/thread/all modifiers, and `P_ALL/P_PID/P_PGID/P_PIDFD`. No structs or dependencies beyond the include guard; integration role is libc/kernel agreement on wait option bit values. Risk/study note: pure ABI constants, so any renumbering would be catastrophic.

## `sources/bpf-next/include/uapi/linux/watch_queue.h`
Purpose: notification-pipe/watch-queue ABI for event delivery and filtering. Important symbols are `O_NOTIFICATION_PIPE`, queue ioctls, notification type/subtype enums, `struct watch_notification`, filter structs with subtype bitmaps, removal extension, and `struct key_notification`. Dependencies: `types.h`, `fcntl.h`, `ioctl.h`; integration role is generic kernel-to-userspace event transport. Risks: `watch_notification` uses bitfields in a 32-bit word and variable-length record interpretation via `WATCH_INFO_LENGTH`, so parser portability and bounds checking matter.

## `sources/bpf-next/include/uapi/linux/watchdog.h`
Purpose: generic watchdog userspace ioctl/status ABI. Important symbols are `struct watchdog_info`, `WDIOC_*` ioctls, option/status flags (`WDIOF_*`, `WDIOS_*`), and the ioctl base. Dependencies: `linux/ioctl.h`, `linux/types.h`; integration role is uniform userspace control across watchdog drivers. Risk/study note: `WDIOC_SETOPTIONS` is declared `_IOR`, which is historical ABI, not an invitation to “fix” it.

## `sources/bpf-next/include/uapi/linux/wireguard.h`
Purpose: generated generic-netlink UAPI for WireGuard device/peer/allowed-IP configuration. Important symbols are `WG_GENL_NAME`, `WG_KEY_LEN`, device/peer/allowedip flag enums, attribute enums, and command enum (`GET_DEVICE`, `SET_DEVICE`). No structs are emitted here; integration role is netlink schema constants for user tools and kernel. Risk/study note: auto-generated from YAML, so manual edits are explicitly disallowed and numbering stability matters.

## `sources/bpf-next/include/uapi/linux/wireless.h`
Purpose: legacy Wireless Extensions userspace ABI. It defines a very large ioctl/event namespace, capability flags, parameter structs (`iw_param`, `iw_point`, `iw_freq`, `iw_quality`, etc.), WPA-related payloads, wireless statistics, `union iwreq_data`, `struct iwreq`, `iw_range`, private ioctl descriptors, and event layout macros. Dependencies include `types.h`, `socket.h`, `if.h`, and `stddef.h`; integration role is ioctl-based wireless control and event transport predating cfg80211/nl80211. Risks: extremely broad, pointer-bearing, 32/64-bit-sensitive ABI with many historical quirks preserved for compatibility.

## `sources/bpf-next/include/uapi/linux/wmi.h`
Purpose: ioctl ABI for ACPI-WMI passthrough, especially Dell SMBIOS/WMI calls. Important symbols are `WMI_IOC`, `struct wmi_ioctl_buffer`, `calling_interface_buffer`, `dell_wmi_extensions`, `dell_wmi_smbios_buffer`, whitelisted class/select/token constants, and `DELL_WMI_SMBIOS_CMD`. Dependencies: `linux/ioctl.h`, `linux/types.h`; integration role is vendor firmware mediation through the WMI bus. Risks: packed/volatile fields reflect firmware side effects; only whitelisted operations are intended.

## `sources/bpf-next/include/uapi/linux/wwan.h`
Purpose: minimal rtnetlink attribute namespace for WWAN links. It exposes `IFLA_WWAN_LINK_ID` and max calculations. No structs or extra dependencies; integration role is link-kind-specific netlink attribute numbering. Risk/study note: intentionally tiny, but attribute IDs are ABI.

## `sources/bpf-next/include/uapi/linux/x25.h`
Purpose: userspace ABI for Linux X.25 sockets, facilities, routing, and related ioctls. Important symbols are protocol-private ioctls, `X25_QBITINCL`, packet size codes, address/sockaddr structs, subscription/facility/DTE/call userdata/cause structs, and facility-mask bits. Dependencies: `linux/types.h`, `linux/socket.h`; integration role is control plane for an older networking stack. Risks: comments acknowledge backward-compatibility-driven awkward struct sizing, especially fixed 200-byte device fields.

## `sources/bpf-next/include/uapi/linux/xattr.h`
Purpose: exported xattr flags, optional syscall argument struct, namespace prefixes, and well-known attribute names. Important symbols are `XATTR_CREATE`, `XATTR_REPLACE`, `struct xattr_args` gated by `__UAPI_DEF_XATTR`, namespace prefix constants, and security/system attribute names like `XATTR_NAME_SELINUX`/`XATTR_NAME_POSIX_ACL_ACCESS`. Dependencies: `linux/libc-compat.h`, `linux/types.h`; integration role is userspace/kernel naming and syscall ABI. Risk/study note: some content is conditional on libc-compat macros, so inclusion context changes visible definitions.

## `sources/bpf-next/include/uapi/linux/xdp_diag.h`
Purpose: sock_diag-like interface for XDP sockets. Important symbols are request/response structs, `XDP_SHOW_*` query flags, diag attribute enum, and payload structs for info, ring config, UMEM, and stats. Depends on `linux/types.h`; integration role is netlink diagnostics and observability for AF_XDP. Risk/study note: show-mask driven extensibility means consumers should tolerate partial attribute sets.

## `sources/bpf-next/include/uapi/linux/xfrm.h`
Purpose: very large netlink/UAPI surface for IPsec/XFRM state, policy, lifetime, replay, algorithms, marks, offload, migration, defaults, and multicast groups. Important symbols include `xfrm_address_t`, `xfrm_id`, selectors, lifetime structs, replay structs, algorithm payload structs, message enums `XFRM_MSG_*`, attribute enums `XFRMA_*`, SA/policy/user message structs, offload/default-policy structs, and nlgroup enums. Dependencies: `linux/in6.h`, `linux/types.h`, `linux/stddef.h`; integration role is the central userspace control plane for kernel IPsec. Risks: size stability is explicitly critical, many structs include flexible arrays, and numerous enums/flags cross-reference each other.

## `sources/bpf-next/include/uapi/linux/xilinx-v4l2-controls.h`
Purpose: vendor V4L2 control ID definitions for Xilinx video IP blocks, especially the test pattern generator. Important symbols are `V4L2_CID_XILINX_BASE`, `V4L2_CID_XILINX_TPG`, and many TPG-specific control IDs for motion, box, zplate, noise, crosshairs, etc. Depends on `linux/v4l2-controls.h`; integration role is userspace control enumeration for media drivers. Risk/study note: control IDs are flat numeric ABI; this file contains no struct schema.

## `sources/bpf-next/include/uapi/linux/zorro.h`
Purpose: Amiga Zorro bus UAPI and board identification helpers. Important symbols are manufacturer/product extraction macros, `ZORRO_ID()`, `zorro_id`, GVP masks/flags, and packed ROM/config structs (`Node`, `ExpansionRom`, `ConfigDev`). Depends on `linux/types.h` and includes `linux/zorro_ids.h`; integration role is bus/device identification and board metadata layout. Risks: big-endian fields and packed historical structs mean host-endian assumptions are unsafe.

## `sources/bpf-next/include/uapi/linux/zorro_ids.h`
Purpose: exhaustive list of Zorro manufacturer/product IDs. It is effectively a big constant registry consumed by `zorro.h` and matching code. Integration role is hardware identification; study note: ordering is intentionally curated and comments call out collisions/unofficial IDs, so it is reference data rather than logic.

## `sources/bpf-next/include/uapi/misc/amd-apml.h`
Purpose: ioctl ABI for AMD APML/SBRMI mailbox, CPUID, MCA/MSR, and register-transfer operations. Important symbols are message structs (`apml_mbox_msg`, `apml_cpuid_msg`, `apml_mcamsr_msg`, `apml_reg_xfer_msg`), ioctl base `SB_BASE_IOCTL_NR`, and four `SBRMI_IOCTL_*` commands. Depends on `linux/types.h`; integration role is userspace access to platform management sideband protocols. Risks: several fields are overloaded input/output unions encoded into integers, so bit-level interpretation is essential.

## `sources/bpf-next/include/uapi/misc/fastrpc.h`
Purpose: Qualcomm FastRPC ioctl ABI for DSP process creation, invocation, DMA allocation, and memory mapping. Important symbols are the `FASTRPC_IOCTL_*` set, mapping flags enum, process-attribute enum, `FASTRPC_ATTR_SECUREMAP`, and structs for invoke arguments, init/create, mmap/unmap, mem_map/unmap, and capability query. Depends on `linux/types.h`; integration role is userspace RPC transport/control into DSP domains. Risks: many pointers are `__u64`, versioning is per-struct field rather than one global ABI version, and there is at least one typo-like field name (`vesion`) that is part of ABI.

## `sources/bpf-next/include/uapi/misc/mrvl_cn10k_dpi.h`
Purpose: ioctl ABI for Marvell CN10K DPI engine configuration. Important symbols are `DPI_MAX_ENGINES`, config structs for MPS/MRRS and engine FIFO/MOLR, and ioctl numbers `DPI_MPS_MRRS_CFG`/`DPI_ENGINE_CFG`. Depends on `linux/types.h`; integration role is low-level device tuning from userspace. Risk/study note: small, fixed-layout config structs imply strict ioctl payload sizing.

## `sources/bpf-next/include/uapi/misc/ocxl.h`
Purpose: OpenCAPI Accelerator (ocxl) userspace ABI for attach, IRQ management, metadata, feature discovery, and kernel event reporting. Important symbols are event types and payload structs, attach/metadata/p9-wait/features/irq-fd structs, and `OCXL_IOCTL_*` definitions. Dependencies: `linux/types.h`, `linux/ioctl.h`; integration role is AFU context lifecycle and event handling. Risks: metadata struct is versioned but fixed-size with reserved expansion slots, so callers must gate field use on `version`.

## `sources/bpf-next/include/uapi/misc/pvpanic.h`
Purpose: very small ABI exposing pvpanic event bits. Important symbols are `PVPANIC_PANICKED`, `PVPANIC_CRASH_LOADED`, and `PVPANIC_SHUTDOWN`, defined with `_BITUL`. Depends on `linux/const.h`; integration role is guest-to-hypervisor panic/shutdown signalling. Risk/study note: pure bit definitions, typically consumed by MMIO/IO device implementations elsewhere.

## `sources/bpf-next/include/uapi/misc/uacce/hisi_qm.h`
Purpose: Hisilicon queue-manager extension ABI layered on top of UACCE. Important symbols are `struct hisi_qp_ctx`, `struct hisi_qp_info`, API version strings, and ioctls `UACCE_CMD_QM_SET_QP_CTX`/`SET_QP_INFO`. Depends on `linux/types.h`; integration role is accelerator-specific queue provisioning parameters. Risk/study note: version strings indicate evolving user ABI families; queue context/info must match underlying hardware algorithm type.

## `sources/bpf-next/include/uapi/misc/uacce/uacce.h`
Purpose: base UACCE userspace accelerator framework ABI. Important symbols are queue lifecycle ioctls `UACCE_CMD_START_Q`/`PUT_Q`, device flag `UACCE_DEV_SVA`, and `enum uacce_qfrt` for MMIO vs shared regions. Dependencies: `linux/types.h`, `linux/ioctl.h`; integration role is common control plane for userspace accelerator queues. Risk/study note: compact header, but SVA/PASID semantics are foundational for all device-specific extensions layered above it.
