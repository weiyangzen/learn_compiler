## `sources/bpf-next/include/uapi/linux/npcm-video.h`
Purpose: small V4L2 UAPI for the NPCM video capture/differentiation engine. Key ABI is `V4L2_CID_NPCM_CAPTURE_MODE`, `enum v4l2_npcm_capture_mode`, and `V4L2_CID_NPCM_RECT_COUNT`; it depends on `<linux/v4l2-controls.h>` and integrates as driver-private controls layered on the V4L2 control ID space. Risks/study: userspace must match control semantics to mode (`COMPLETE` vs `DIFF`), and the header intentionally omits behavior details in favor of external documentation.

## `sources/bpf-next/include/uapi/linux/nsfs.h`
Purpose: namespace filesystem ioctl ABI for interrogating namespace objects and mount-namespace metadata. Important pieces are the `NS_GET_*`/`NS_MNT_GET_*` ioctls, versioned structs `mnt_ns_info`, `nsfs_file_handle`, `ns_id_req`, and stable namespace identity enums (`init_ns_ino`, `init_ns_id`, `ns_type`); dependencies are `<linux/ioctl.h>` and `<linux/types.h>`. Risks/study: several structs carry explicit size/version constants for forward compatibility, some enum members are kernel-only, and callers must treat `ns_type` bit values as ABI-coupled to `CLONE_NEW*` semantics.

## `sources/bpf-next/include/uapi/linux/nsm.h`
Purpose: ioctl ABI for the NSM device, exposing raw request/response message exchange. Core symbols are `NSM_REQUEST_MAX_SIZE`, `NSM_RESPONSE_MAX_SIZE`, `struct nsm_iovec`, `struct nsm_raw`, and `NSM_IOCTL_RAW`; it depends on `<linux/ioctl.h>` and `<linux/types.h>`. Risks/study: the API is explicitly privileged (“only available with `CAP_SYS_ADMIN`”), and the buffer contract is entirely size/address based, so validation and bounds handling live outside this header.

## `sources/bpf-next/include/uapi/linux/ntsync.h`
Purpose: userspace ABI for emulating Windows NT synchronization primitives in the kernel. It defines creation/read/update structs for semaphores, mutexes, and events (`ntsync_*_args`), wait control via `struct ntsync_wait_args`, `NTSYNC_MAX_WAIT_COUNT`, and a full ioctl set for create/wait/release/set/reset operations. Risks/study: wait ABI is pointer-count based (`objs`, `count`) and mixes ownership/alert semantics into one struct, so compat and validation errors are easy if userspace assumes looser Windows behavior than the kernel implements.

## `sources/bpf-next/include/uapi/linux/nubus.h`
Purpose: legacy NuBus identification/resource catalog for drivers and userspace tools. The file is mostly enums for board categories, device/software/hardware IDs, and ROM resource IDs (`nubus_category`, `nubus_drsw`, `nubus_drhw`, `nubus_res_id` and category-specific variants), with only `<linux/types.h>` as a dependency. Risks/study: this is a data dictionary rather than an active protocol; correctness depends on matching historical ROM tuples and resource IDs exactly, and comments are part of the practical lookup guide.

## `sources/bpf-next/include/uapi/linux/nvme_ioctl.h`
Purpose: main NVMe userspace ioctl ABI for block passthrough, admin commands, and io_uring command submission. Important structs are `nvme_user_io`, `nvme_passthru_cmd`, `nvme_passthru_cmd64`, and `nvme_uring_cmd`; key integration points are `NVME_IOCTL_*` and `NVME_URING_CMD_*`, with `<linux/types.h>` as the only direct dependency. Risks/study: there are 32-bit vs 64-bit result/layout differences, vectored I/O reuses `data_len` as `vec_cnt`, and these structs are binary ABI surfaces where field width and padding must not drift.

## `sources/bpf-next/include/uapi/linux/nvram.h`
Purpose: minimal `/dev/nvram` ioctl and offset helper ABI. It exposes `NVRAM_INIT`, `NVRAM_SETCKS`, `NVRAM_FIRST_BYTE`, and `NVRAM_OFFSET(x)`, depending only on `<linux/ioctl.h>`. Risks/study: the offset helper is semantic, not safety-checked, so callers must know they are passing logical NVRAM offsets rather than absolute addresses.

## `sources/bpf-next/include/uapi/linux/omap3isp.h`
Purpose: large V4L2 userspace ABI for the TI OMAP3 image signal processor, covering private ioctls, private event IDs, statistics buffers, and configuration structs for AE/AWB, AF, histogram, CCDC, and preview blocks. Important symbols include the `VIDIOC_OMAP3ISP_*` ioctl family, `V4L2_EVENT_OMAP3ISP_*`, `omap3isp_stat_data` plus the compat-only `omap3isp_stat_data_time32`, and many pointer-heavy config structs that begin with common `buf_size`/`config_counter` fields to mirror kernel generic-stat expectations. Risks/study: this is a brittle binary ABI with `__user` pointers embedded inside nested structs, numerous range constants that userspace must honor, and explicit 32-bit time compatibility handling that matters for mixed-arch tooling.

## `sources/bpf-next/include/uapi/linux/omapfb.h`
Purpose: framebuffer/control ABI for OMAP display hardware. It defines an ioctl namespace (`OMAPFB_*` built on `OMAP_IO*`), capability and format flags, overlay/plane/memory structs (`omapfb_plane_info`, `omapfb_mem_info`, `omapfb_update_window`, etc.), and display/VRAM/tearsync query types. Risks/study: this mixes legacy framebuffer conventions with OMAP-specific overlay control, includes `size_t` and `void __user *` in `omapfb_memory_read`, and exposes many flag-based feature combinations that must match driver capabilities.

## `sources/bpf-next/include/uapi/linux/oom.h`
Purpose: constants for procfs OOM tuning ABI. The entire interface is the value ranges for `oom_score_adj` and legacy `oom_adj` (`OOM_SCORE_ADJ_MIN/MAX`, `OOM_DISABLE`, `OOM_ADJUST_MIN/MAX`). Risks/study: the file is tiny but security/behavior sensitive because these numeric values directly control whether a task is killable.

## `sources/bpf-next/include/uapi/linux/openat2.h`
Purpose: syscall argument ABI for `openat2(2)`. The core is `struct open_how` plus `RESOLVE_*` path-resolution flags that harden traversal behavior beyond classic `openat(2)`, with only `<linux/types.h>` as a dependency. Risks/study: the comments explicitly promise strict validation of unknown bits and mode misuse, so userspace must negotiate kernel support carefully and not assume open-style silent masking.

## `sources/bpf-next/include/uapi/linux/openvswitch.h`
Purpose: the main Open vSwitch generic-netlink UAPI, spanning datapaths, packets, vports, flows, actions, meters, conntrack limits, and tunnel metadata. Important integration symbols are the family/version names (`OVS_*_FAMILY`), command/attribute enums (`ovs_datapath_attr`, `ovs_packet_attr`, `ovs_vport_attr`, `ovs_flow_attr`, `ovs_action_attr`, etc.), and protocol structs for stats, keys, tunnel data, MPLS/VLAN actions, conntrack, meters, and NSH. Risks/study: this header is highly nested, endian-sensitive (`__be*` fields), and partially split by `__KERNEL__`, so tooling must serialize netlink attributes exactly and respect that some numeric slots are historically squatted or reserved for compatibility.

## `sources/bpf-next/include/uapi/linux/ovpn.h`
Purpose: auto-generated generic-netlink UAPI for the kernel OpenVPN family. Core pieces are family metadata (`OVPN_FAMILY_NAME`, `OVPN_FAMILY_VERSION`), enums for cipher algorithms, delete reasons, key slots, command IDs, and flat attribute ID spaces (`OVPN_A_*` groups). Risks/study: because the file is generated from YAML, numeric stability matters more than source aesthetics; consumers should treat it as schema output and keep generation source in sync rather than hand-edit assumptions here.

## `sources/bpf-next/include/uapi/linux/packet_diag.h`
Purpose: netlink socket-diagnostics ABI for `AF_PACKET` sockets. It defines request/response structs (`packet_diag_req`, `packet_diag_msg`), show flags (`PACKET_SHOW_*`), per-attribute payload structs like `packet_diag_info`, `packet_diag_mclist`, and `packet_diag_ring`, and a compact attribute enum. Risks/study: userspace must request only the data it can parse via `pdiag_show`, and ring/filter/fanout information is optional and shape-dependent on attribute presence.

## `sources/bpf-next/include/uapi/linux/papr_pdsm.h`
Purpose: packed libnvdimm/libndctl PAPR-specific DSM envelope and payload ABI. Key pieces are payload sizing constants, health/smart-inject structs, `enum papr_pdsm`, the `union nd_pdsm_payload`, and final packed exchange struct `nd_pkg_pdsm`, with dependency on `<linux/ndctl.h>`. Risks/study: layout is explicitly envelope-driven and `__packed`, so any reader must honor exact sizes/offsets and dispatch payload interpretation strictly from `nd_command`.

## `sources/bpf-next/include/uapi/linux/param.h`
Purpose: thin UAPI forwarding header for architecture-specific parameter constants. Its only real integration role is including `<asm/param.h>`. Risks/study: all semantics live in the arch header, so this file is just the stable include path.

## `sources/bpf-next/include/uapi/linux/parport.h`
Purpose: public constants for parallel-port hardware capabilities, IEEE 1284 modes, and status/control bits. The main content is mode/status/control macros, `parport_device_class`, and capability bitfields like `PARPORT_MODE_*` and `IEEE1284_MODE_*`; there are no structs or ioctls here. Risks/study: this is a shared vocabulary header, so value collisions and bit meanings matter more than code flow; userspace must already know which higher-level interfaces consume these flags.

## `sources/bpf-next/include/uapi/linux/patchkey.h`
Purpose: compatibility header defining `_PATCHKEY(id)` for OSS/soundcard consumers. It enforces indirect inclusion via `_LINUX_PATCHKEY_H_INDIRECT`, uses `<endian.h>` in userspace, and generates endian-specific tag values. Risks/study: direct inclusion is a hard error, and the macro’s value is byte-order dependent, so any binary protocol using it must not assume host-independent literal encoding.

## `sources/bpf-next/include/uapi/linux/pci.h`
Purpose: small PCI UAPI wrapper around core register definitions plus a few userspace-facing helpers. It provides `PCI_DEVFN`/`PCI_SLOT`/`PCI_FUNC`, `/proc/bus/pci` ioctls (`PCIIOC_*`), and `enum pci_hotplug_event`, while depending on `<linux/pci_regs.h>`. Risks/study: the ioctls are legacy and architecture-sensitive, and the compact devfn packing macros are foundational for any user/kernel agreement on BDF encoding.

## `sources/bpf-next/include/uapi/linux/pci_regs.h`
Purpose: exhaustive macro database for PCI/PCI-X/PCIe configuration space, capabilities, extended capabilities, and newer protocol overlays including DOE, IDE, and CXL DVSECs. The file’s important content is the offset/mask namespace (`PCI_*`, `PCI_EXP_*`, `PCI_EXT_CAP_*`, `PCI_DVSEC_*`, etc.), which other headers and tools consume to parse raw config space. Risks/study: this is pure ABI/spec encoding with no runtime checks, so mistakes are usually bitmask/offset/endian bugs; version-specific comments matter because some registers only exist for certain capability versions or device types.

## `sources/bpf-next/include/uapi/linux/pcitest.h`
Purpose: ioctl ABI for the PCI endpoint test driver. It defines operation codes for BAR discovery, IRQ mode tests, DMA-like copy/read/write tests, doorbells, and IRQ clearing, plus IRQ type enums and `struct pci_endpoint_test_xfer_param`. Risks/study: transfer sizing uses `unsigned long`, so cross-arch tooling should watch width assumptions, and test semantics are driver-specific even though the ioctl numbers are stable.

## `sources/bpf-next/include/uapi/linux/perf_event.h`
Purpose: primary perf userspace ABI covering event type IDs, attr configuration, sampling formats, record layouts, control ioctls, mmap metadata, branch records, and memory-source encodings. The central integration symbols are `struct perf_event_attr` with explicit size-version constants, `struct perf_event_mmap_page`, record/type enums (`PERF_RECORD_*`, `perf_type_id`, `perf_hw_id`, `perf_event_sample_format`), and `PERF_EVENT_IOC_*`. Risks/study: this is one of the most compatibility-sensitive Linux ABIs because it mixes bitfields, unions, endian-conditioned layouts, variable-length record payloads, and attr-size negotiation for forward/backward compatibility.

## `sources/bpf-next/include/uapi/linux/personality.h`
Purpose: userspace ABI for execution personality flags and legacy emulation modes. Important symbols are the upper-byte flag bits (`ADDR_NO_RANDOMIZE`, `READ_IMPLIES_EXEC`, etc.), `PER_CLEAR_ON_SETID`, and low-byte `PER_*` personality values with `PER_MASK`. Risks/study: many values are security relevant or alter memory-layout behavior, so they are not just historical curiosities; the clear-on-setid mask is the key policy hook in this file.

## `sources/bpf-next/include/uapi/linux/pfkeyv2.h`
Purpose: RFC 2367 PF_KEYv2 socket ABI for IPsec SADB messages and extensions. It defines packed message/extension structs (`sadb_msg`, `sadb_sa`, `sadb_lifetime`, `sadb_x_policy`, etc.), algorithm IDs, message types, SA states/types, and extension type numbers, depending only on `<linux/types.h>`. Risks/study: the file explicitly warns against arbitrary modification for standards compliance, uses packed structs plus network-order fields, and many payloads are variable-length tails that parsers must size from 64-bit-word units.

## `sources/bpf-next/include/uapi/linux/pfrut.h`
Purpose: ioctl ABI for platform firmware runtime update and associated telemetry/log retrieval. Core symbols are `PFRU_IOC_*`/`PFRT_LOG_IOC_*`, status enum `pfru_dsm_status`, and several fixed-layout structs for capsule headers, capability queries, communication buffers, update results, and log metadata/data info. Risks/study: the API exposes physical-address style fields and GUID-like raw byte arrays, so consumers need strict structure parsing and should treat status/ext_status as firmware-defined rather than self-describing.

## `sources/bpf-next/include/uapi/linux/pg.h`
Purpose: read/write protocol header ABI for the generic parallel-port ATAPI packet driver, with no ioctl surface. Important structs are `pg_write_hdr` and `pg_read_hdr`, plus operation markers `PG_MAGIC`, `PG_RESET`, `PG_COMMAND`, and `PG_MAX_DATA`. Risks/study: command flow is stateful (`write` then immediate `read`, except reset), packet size is fixed at 12 bytes, and the header comments are effectively part of the protocol contract.

## `sources/bpf-next/include/uapi/linux/phantom.h`
Purpose: ioctl ABI for Phantom haptic-device register access. It defines single-register and multi-register structs (`phm_reg`, `phm_regs`), old and newer ioctl variants (`PHN_GET_REG`/`PHN_GETREG`, etc.), a feature-notification ioctl `PHN_NOT_OH`, and a few control-byte constants. Risks/study: direct register programming can have device side effects, and the duplicate pointer vs value ioctl forms suggest ABI evolution/compat baggage that user code must choose correctly.

## `sources/bpf-next/include/uapi/linux/phonet.h`
Purpose: socket/protocol UAPI for the Phonet networking stack. It defines protocol numbers, socket options, ioctls, packed wire headers (`phonethdr`, `phonetmsg`), `sockaddr_pn`, and inline helpers for packing/unpacking Phonet address/object/port handles. Risks/study: address bits are split across fields (`spn_dev` carries both address and port bits), so the helper inlines are part of the real ABI discipline; packed structs and mixed-endian fields also matter for wire correctness.
