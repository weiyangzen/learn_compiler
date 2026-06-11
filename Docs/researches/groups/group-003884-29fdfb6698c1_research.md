## `sources/bpf-next/include/uapi/linux/vfio.h`
- Purpose: primary userspace ABI for VFIO containers, groups, devices, and IOMMU operations via `/dev/vfio/*`; this header defines ioctl numbers, fixed structs, capability-chain conventions, and feature negotiation.
- Important symbols: `VFIO_GET_API_VERSION`, `VFIO_CHECK_EXTENSION`, `VFIO_SET_IOMMU`; device/group info structs (`vfio_group_status`, `vfio_device_info`, `vfio_region_info`, `vfio_irq_info`, `vfio_irq_set`); feature multiplexor `VFIO_DEVICE_FEATURE`; migration FSM (`enum vfio_device_mig_state`); legacy PCI/CCW/AP fixed region/IRQ indexes; Type1 and SPAPR IOMMU structs and ioctls.
- Dependencies/integration: depends on `linux/types.h`, `linux/ioctl.h`, `linux/stddef.h`; `vfio_zdev.h` explicitly extends its capability IDs; designed for kernel/userspace ABI growth through `argsz`, `flags`, `cap_offset`, and linked `vfio_info_cap_header` chains instead of embedding struct sizes in ioctl encodings.
- Risks/study notes: ABI consumers must zero reserved fields, set `argsz` correctly, and respect capability/feature flags before reading trailing fields or flexible arrays; many paths have legacy-vs-cdev semantics, migration has complex state/error rules, and several capabilities are marked deprecated but remain ABI-visible.

## `sources/bpf-next/include/uapi/linux/vfio_ccw.h`
- Purpose: s390 `vfio-ccw` region layouts for channel-subsystem devices exposed through VFIO.
- Important symbols: packed regions `ccw_io_region`, `ccw_cmd_region`, `ccw_schib_region`, `ccw_crw_region`; async command bits `VFIO_CCW_ASYNC_CMD_HSCH` and `VFIO_CCW_ASYNC_CMD_CSCH`.
- Dependencies/integration: only depends on `linux/types.h`; these structs correspond to device-specific region types/subtypes referenced from `vfio.h` for CCW devices.
- Risks/study notes: all structs are `__packed`, so userspace must not assume natural alignment; comments note some regions are capability-gated, so presence must be discovered from VFIO region metadata rather than assumed.

## `sources/bpf-next/include/uapi/linux/vfio_zdev.h`
- Purpose: defines zPCI-specific VFIO device-info capabilities for s390 Z devices.
- Important symbols: capability payloads `vfio_device_info_cap_zpci_base`, `_group`, `_util`, `_pfip`; shared flag `VFIO_DEVICE_INFO_ZPCI_FLAG_REFRESH`; versioning is documented inline by “End of version N” comments.
- Dependencies/integration: depends on `linux/types.h` and `linux/vfio.h`; these structs are payloads for capability IDs declared in `vfio.h` (`VFIO_DEVICE_INFO_CAP_ZPCI_*`).
- Risks/study notes: capability payload version is implicit in header/version fields plus struct length, so parsers must use the common VFIO cap header and `argsz` rather than hard-coded full-struct reads; `util_str[]` and `pfip[]` are flexible arrays with explicit size fields.

## `sources/bpf-next/include/uapi/linux/vhost.h`
- Purpose: ioctl ABI for userspace hypervisors configuring in-kernel vhost accelerators and vhost-vDPA devices.
- Important symbols: ownership/setup ioctls (`VHOST_SET_OWNER`, `VHOST_RESET_OWNER`, `VHOST_SET_MEM_TABLE`), vring setup/eventfd ioctls, worker-management ioctls (`VHOST_NEW_WORKER`, `VHOST_ATTACH_VRING_WORKER`), backend feature ioctls, and device-family extensions for net, scsi, vsock, and vDPA.
- Dependencies/integration: depends on `vhost_types.h` for almost every ioctl argument struct, plus `linux/ioctl.h`/`linux/types.h`; `VHOST_VIRTIO` is the shared ioctl class.
- Risks/study notes: ioctl numbers are stable ABI and shared across device types, so correct struct selection is critical; some commands are configuration-conditional or legacy-sensitive, and ownership ordering matters because many commands are only valid after `VHOST_SET_OWNER`.

## `sources/bpf-next/include/uapi/linux/vhost_types.h`
- Purpose: shared struct/constant definitions backing the vhost ioctl ABI.
- Important symbols: vring structs (`vhost_vring_state`, `_file`, `_addr`, `_worker`), IOTLB messaging (`vhost_iotlb_msg`, `vhost_msg`, `vhost_msg_v2`), memory table structs, SCSI target config, vDPA config/range structs, and backend feature bits like `VHOST_BACKEND_F_IOTLB_MSG_V2`, `..._ASID`, `..._SUSPEND`.
- Dependencies/integration: depends on `linux/compiler.h`, `linux/virtio_config.h`, `linux/virtio_ring.h`; consumed directly by `vhost.h` ioctl definitions and by userspace vhost implementations.
- Risks/study notes: several APIs use flexible arrays or versioned message formats, so userspace must negotiate backend feature bits before choosing V1/V2 IOTLB messages or ASID semantics; comments document alignment requirements for guest memory tables and vring addresses.

## `sources/bpf-next/include/uapi/linux/videodev2.h`
- Purpose: the core V4L2 userspace ABI header for media/video devices, covering formats, buffers, controls, timings, events, tuner/audio metadata, and ioctl numbers.
- Important symbols/configuration: foundational enums (`v4l2_field`, `v4l2_buf_type`, `v4l2_memory`, colorspace/xfer/ycbcr/quantization enums), format structs (`v4l2_pix_format`, `_mplane`, `v4l2_format`), buffer structs (`v4l2_requestbuffers`, `v4l2_plane`, `v4l2_buffer`, `v4l2_exportbuffer`), control/query structs (`v4l2_control`, `v4l2_ext_control`, `v4l2_queryctrl`, `v4l2_query_ext_ctrl`), event structs, and the large ioctl table (`VIDIOC_*`).
- Dependencies/integration: depends on `linux/compiler.h`, `linux/ioctl.h`, `linux/types.h`, `linux/v4l2-common.h`, and `linux/v4l2-controls.h`; the header is explicitly dual user/kernel facing, with `__KERNEL__` conditionals for timeval/timespec and some enum aliases.
- Integration role: this is the canonical ABI contract between media drivers and applications like capture stacks, encoders/decoders, tuners, and camera frameworks; FOURCC macros and capability bits are the main cross-component vocabulary.
- Risks/study notes: this file is ABI-dense and heavily backward-compatible, so study should focus on negotiation patterns (`QUERYCAP`, `ENUM_FMT`, `TRY_FMT`, `REQBUFS`), packed structs, reserved-zero requirements, multiplanar vs single-plane differences, and legacy/deprecated aliases that still appear in userspace.

## `sources/bpf-next/include/uapi/linux/virtio_9p.h`
- Purpose: minimal virtio-9p device configuration ABI.
- Important symbols: feature bit `VIRTIO_9P_MOUNT_TAG` and packed config struct `virtio_9p_config` with `tag_len` plus flexible `tag[]`.
- Dependencies/integration: depends on `linux/virtio_types.h`, `virtio_ids.h`, and `virtio_config.h`; intended for virtio transport/device negotiation rather than ioctl use.
- Risks/study notes: `tag[]` is not NUL-terminated, so consumers must honor `tag_len`; endianness-sensitive fields use virtio-specific integer types.

## `sources/bpf-next/include/uapi/linux/virtio_balloon.h`
- Purpose: virtio balloon device feature/config/statistics ABI for guest memory inflation/deflation and reporting.
- Important symbols: feature bits `VIRTIO_BALLOON_F_*`, PFN granularity `VIRTIO_BALLOON_PFN_SHIFT`, config struct `virtio_balloon_config`, stat tags `VIRTIO_BALLOON_S_*`, and packed stat element `virtio_balloon_stat`.
- Dependencies/integration: depends on standard virtio headers and `linux/types.h`; used by guest drivers and hypervisors for config-space exchange plus virtqueue payloads.
- Risks/study notes: the comment explicitly calls out `virtio_balloon_stat` as packed for legacy ABI reasons and warns it is suboptimal; union field naming preserves backwards compatibility, so code should treat `free_page_hint_cmd_id`/`free_page_report_cmd_id` as the same slot.

## `sources/bpf-next/include/uapi/linux/virtio_blk.h`
- Purpose: virtio block device ABI including config space, request headers, discard/write-zeroes, and zoned block extensions.
- Important symbols/configuration: feature bits `VIRTIO_BLK_F_*`; packed `virtio_blk_config`; request header `virtio_blk_outhdr`; command opcodes `VIRTIO_BLK_T_*`; zoned structs (`virtio_blk_zone_descriptor`, `virtio_blk_zone_report`) and status codes `VIRTIO_BLK_S_*`.
- Dependencies/integration: depends on `linux/types.h`, `virtio_ids.h`, `virtio_config.h`, `virtio_types.h`; legacy fields/opcodes are conditionally exposed through `VIRTIO_BLK_NO_LEGACY`.
- Risks/study notes: request semantics mix bitflags and absolute opcodes, so callers must distinguish “direction bits” from standalone commands; config fields are feature-gated, and zoned-device support adds new status/error paths that older drivers must ignore unless negotiated.

## `sources/bpf-next/include/uapi/linux/virtio_bt.h`
- Purpose: virtio Bluetooth device configuration ABI.
- Important symbols: feature bits `VIRTIO_BT_F_VND_HCI`, `...MSFT_EXT`, `...AOSP_EXT`, `...CONFIG_V2`; enums for config type/vendor; config structs `virtio_bt_config` and `virtio_bt_config_v2`.
- Dependencies/integration: depends on `linux/virtio_types.h`; this is a small transport config contract rather than a full command protocol.
- Risks/study notes: v1 and v2 config layouts differ in alignment/padding, and feature bit `VIRTIO_BT_F_CONFIG_V2` must gate which layout is interpreted.

## `sources/bpf-next/include/uapi/linux/virtio_config.h`
- Purpose: common virtio transport-independent configuration/status and feature-bit definitions shared by all virtio devices.
- Important symbols: device status bits `VIRTIO_CONFIG_S_*`; reserved transport feature range `VIRTIO_TRANSPORT_F_START..END`; common feature bits like `VIRTIO_F_VERSION_1`, `VIRTIO_F_ACCESS_PLATFORM`, `VIRTIO_F_RING_PACKED`, `VIRTIO_F_IN_ORDER`, `VIRTIO_F_RING_RESET`, `VIRTIO_F_ADMIN_VQ`.
- Dependencies/integration: depends only on `linux/types.h`; almost every virtio UAPI header in this group includes it.
- Risks/study notes: several bits are legacy-conditional via `VIRTIO_CONFIG_NO_LEGACY`; `VIRTIO_F_ACCESS_PLATFORM` has reversed polarity compared with most features, which is easy to misuse when reading old code.

## `sources/bpf-next/include/uapi/linux/virtio_console.h`
- Purpose: virtio console/multiport configuration and control-message ABI.
- Important symbols: feature bits `VIRTIO_CONSOLE_F_SIZE`, `...MULTIPORT`, `...EMERG_WRITE`; packed config `virtio_console_config`; control message `virtio_console_control`; control event IDs like `PORT_ADD`, `PORT_READY`, `RESIZE`, `PORT_NAME`.
- Dependencies/integration: depends on standard virtio headers; used over control/data virtqueues rather than ioctls.
- Risks/study notes: port IDs use `VIRTIO_CONSOLE_BAD_ID` as sentinel; config/event handling is feature-dependent, especially multiport and emergency-write support.

## `sources/bpf-next/include/uapi/linux/virtio_crypto.h`
- Purpose: large virtio crypto accelerator ABI for control-queue session management and data-queue crypto operations across cipher, hash, MAC, AEAD, and asymmetric services.
- Important symbols/configuration: service IDs/opcode composer `VIRTIO_CRYPTO_OPCODE`; control/data headers (`virtio_crypto_ctrl_header`, `virtio_crypto_op_header`); per-service session parameter structs; request envelopes `virtio_crypto_op_ctrl_req` and `virtio_crypto_op_data_req`; device config `virtio_crypto_config`; status/result codes `VIRTIO_CRYPTO_*`.
- Dependencies/integration: depends on standard virtio headers and `linux/types.h`; intended to sit directly on virtqueues, with little-endian wire fields (`__le32`, `__le64`) throughout.
- Risks/study notes: this ABI is structurally complex, with many unioned request bodies and algorithm ID namespaces; callers must match service/opcode/algo/session body correctly, and many fixed-size “padding” regions exist solely to freeze layout for binary compatibility.

## `sources/bpf-next/include/uapi/linux/virtio_fs.h`
- Purpose: virtio-fs configuration ABI.
- Important symbols: packed `virtio_fs_config` containing fixed-size UTF-8 `tag[36]` and `num_request_queues`; shared-memory capability ID `VIRTIO_FS_SHMCAP_ID_CACHE`.
- Dependencies/integration: depends on standard virtio headers; ties into virtio PCI shared-memory capability naming through the cache SHM ID comment.
- Risks/study notes: `tag` is NUL-padded but not conceptually a C string of arbitrary length; queue count is config-space negotiated and should gate request-queue setup.

## `sources/bpf-next/include/uapi/linux/virtio_gpio.h`
- Purpose: virtio GPIO command/config ABI, including optional IRQ support.
- Important symbols: feature bit `VIRTIO_GPIO_F_IRQ`; request types `VIRTIO_GPIO_MSG_*`; direction and IRQ-type enums encoded as macros; config `virtio_gpio_config`; request/response structs for normal GPIO ops and IRQ ops.
- Dependencies/integration: depends on `linux/types.h`; this header defines message payload layouts for virtqueue exchange.
- Risks/study notes: response structs are very small and status-driven, so transport code must not assume richer payloads; `GET_NAMES` returns a flexible array, requiring caller-side buffer sizing from `gpio_names_size`.

## `sources/bpf-next/include/uapi/linux/virtio_gpu.h`
- Purpose: virtio GPU device ABI for 2D, 3D/virgl, cursor, EDID, UUID, blob, and shared-memory resource operations.
- Important symbols/configuration: feature bits `VIRTIO_GPU_F_*`; command/response enum `virtio_gpu_ctrl_type`; common header `virtio_gpu_ctrl_hdr`; 2D structs (`resource_create_2d`, `set_scanout`, `transfer_to_host_2d`), 3D/context structs, capset queries, blob resource structs, config `virtio_gpu_config`, and format enum `virtio_gpu_formats`.
- Dependencies/integration: depends only on `linux/types.h` in this snippet; integrates with virtqueues and shared-memory IDs (`VIRTIO_GPU_SHM_ID_HOST_VISIBLE`) and optionally virgl/venus/gfxstream capsets.
- Risks/study notes: many commands are fence-aware via `VIRTIO_GPU_FLAG_FENCE`; blob and capset paths are feature-gated and use variable-length trailing data, so correct negotiation and buffer sizing are essential.


