## `sources/bpf-next/include/uapi/linux/userio.h`
Purpose: tiny UAPI for `/dev/userio`, the userspace control channel for virtual `serio` devices.

- Important symbols: `enum userio_cmd_type` defines the command set (`REGISTER`, `SET_PORT_TYPE`, `SEND_INTERRUPT`); `struct userio_cmd` is the 2-byte wire format (`type`, `data`).
- Dependencies: `linux/types.h` for fixed-width UAPI integers.
- Integration role: userspace writes `struct userio_cmd` instances to the driver; the explicit `__packed__` is the ABI guarantee across architectures.
- Risks: the ABI is intentionally minimal, so semantics are encoded mostly by command type; callers must not rely on enum layout, only on the `__u8 type` field values.
- Study notes: this is a pure transport header; the meaning of `data` depends on the command and is not self-describing here.

## `sources/bpf-next/include/uapi/linux/utime.h`
Purpose: legacy UAPI definition for file access/modify time updates.

- Important symbols: `struct utimbuf { __kernel_old_time_t actime; modtime; }`.
- Dependencies: `linux/types.h`, specifically the legacy `__kernel_old_time_t`.
- Integration role: used by classic `utime`-style interfaces where userspace passes two timestamps.
- Risks: this is an old ABI shape and carries old-time-type semantics; time width and Y2038 concerns are the main thing to remember.
- Study notes: very small header, but important as an example of legacy time UAPI still preserved for compatibility.

## `sources/bpf-next/include/uapi/linux/utsname.h`
Purpose: exports historical and current UTS name layouts for uname-like system identity data.

- Important symbols: `__OLD_UTS_LEN` = 8, `__NEW_UTS_LEN` = 64; structs `oldold_utsname`, `old_utsname`, `new_utsname`.
- Dependencies: none beyond standard preprocessing.
- Integration role: preserves multiple ABI generations; `new_utsname` adds `domainname` and uses the modern 64-character fixed field size.
- Risks: fixed-size char arrays imply truncation and NUL-termination discipline matter; code must choose the correct historical struct when targeting old ABIs.
- Study notes: this file is entirely about ABI continuity, not behavior.

## `sources/bpf-next/include/uapi/linux/uuid.h`
Purpose: compatibility shim for UUID-related UAPI.

- Important symbols: none defined locally; it re-exports `linux/mei_uuid.h`.
- Dependencies: entirely on `linux/mei_uuid.h`.
- Integration role: lets users include `linux/uuid.h` while the actual type/macros live elsewhere.
- Risks: all semantics are indirect; this header alone gives no ABI details.
- Study notes: treat this as an aliasing/include-compat layer.

## `sources/bpf-next/include/uapi/linux/uvcvideo.h`
Purpose: UAPI for USB Video Class driver-specific controls and metadata buffers.

- Important symbols: control data types (`UVC_CTRL_DATA_TYPE_*`), control flags (`UVC_CTRL_FLAG_*`), UVC-specific V4L2 control IDs (`V4L2_CID_UVC_REGION_OF_INTEREST_*`), `struct uvc_xu_control_mapping`, `struct uvc_xu_control_query`, `UVCIOC_CTRL_MAP`, `UVCIOC_CTRL_QUERY`, and `struct uvc_meta_buf`.
- Dependencies: `linux/ioctl.h`, `linux/types.h`; it also assumes V4L2 control ID namespace definitions are available through include ordering.
- Integration role: bridges vendor/UVC extension-unit controls into V4L2, and defines the metadata-node payload format used alongside video capture.
- Risks: `__user` pointers in mappings/queries make this a pointer-bearing ioctl ABI; callers must zero reserved fields and manage userspace buffers correctly. `uvc_meta_buf` is variable-length and packed, so parsing must use `length` rather than `sizeof`.
- Study notes: the two main surfaces are extension-unit control plumbing and per-payload metadata capture. ROI auto flags are bitmasks, not enums.

## `sources/bpf-next/include/uapi/linux/v4l2-common.h`
Purpose: shared V4L2/subdev selection and EDID definitions.

- Important symbols: selection targets (`V4L2_SEL_TGT_*`), selection flags (`V4L2_SEL_FLAG_*`), and `struct v4l2_edid`.
- Dependencies: `linux/types.h`.
- Integration role: common contract used by both `videodev2.h` and `v4l2-subdev.h`; `struct v4l2_edid` carries a userspace pointer for EDID transfer.
- Risks: `edid` is a raw pointer in UAPI, so ioctl handlers and callers must agree on buffer ownership/size. Non-kernel compatibility aliases are marked for future removal.
- Study notes: this header is mostly shared constants plus one pointer-bearing data structure.

## `sources/bpf-next/include/uapi/linux/v4l2-controls.h`
Purpose: the central V4L2 control-ID and control-payload UAPI, spanning classic user controls, codec controls, camera controls, radio/flash/JPEG controls, stateless codec decode controls, and HDR/colorimetry metadata.

- Important symbols: control-class bases (`V4L2_CTRL_CLASS_*`), dense control-ID namespaces (`V4L2_CID_*`), many enums for discrete control values, and large stateless decode payload structs such as `v4l2_ctrl_h264_*`, `v4l2_ctrl_hevc_*`, `v4l2_ctrl_vp8_frame`, `v4l2_ctrl_vp9_*`, `v4l2_ctrl_av1_*`, plus HDR structs `v4l2_ctrl_hdr10_cll_info` and `v4l2_ctrl_hdr10_mastering_display`.
- Dependencies: `linux/const.h`, `linux/types.h`; macros like `_BITUL`, `GENMASK`, and many comments assume surrounding V4L2/video UAPI context.
- Integration role: this is the identifier and payload vocabulary that userspace and drivers share for `VIDIOC_{G,S,TRY}_CTRL(S)`-style control exchange, including modern stateless hardware-decoder setup.
- Risks: this is heavily ABI-sensitive. Many structs have reserved fields that must be zeroed. Some controls are deprecated but kept for compatibility. Several payloads are dynamic-array or timestamp-indexed protocols, so callers must follow the exact control-specific contract. Old aliases are preserved, including typo compatibility names.
- Study notes: the file naturally breaks into domains:
  - Classic/user and camera controls: brightness, exposure, focus, white balance, flash, tuner, etc.
  - Stateful codec controls: bitrate/profile/GOP/QP-style knobs.
  - Stateless decode controls: parsed bitstream metadata for H.264, MPEG-2, HEVC, VP8, VP9, AV1, FWHT.
  - Colorimetry/HDR metadata: HDR10 CLL and mastering display descriptors.
  Focus study on struct layouts and flag semantics, because those are the hard ABI surfaces.

## `sources/bpf-next/include/uapi/linux/v4l2-dv-timings.h`
Purpose: predefined V4L2 digital-video timing initializers for CEA, DMT, CVT, and SDI modes.

- Important symbols: `V4L2_INIT_BT_TIMINGS` and the long list of `V4L2_DV_BT_*` macro initializers such as `V4L2_DV_BT_CEA_1920X1080P60`, `V4L2_DV_BT_DMT_1024X768P60`, `V4L2_DV_BT_SDI_720X487I60`.
- Dependencies: relies on many timing/flag/type macros defined elsewhere in the V4L2 DV timing UAPI (`V4L2_DV_BT_656_1120`, `V4L2_DV_FL_*`, `V4L2_DV_BT_STD_*`, polarity flags).
- Integration role: callers embed these macros to initialize `struct v4l2_dv_timings`/BT timing data without retyping pixel clocks, blanking intervals, aspect flags, and VIC identifiers.
- Risks: these are macro initializers, not functions; they depend on exact surrounding struct layout and can be fragile under type/context mismatch. The GCC compatibility branch exists specifically because anonymous-union initialization used to differ.
- Study notes: the file is effectively a catalog of canonical timings. The repeated shape makes it useful to compare what changes across standards: interlace flag, polarity, pixel clock, blanking, aspect, and VIC/HDMI VIC tags.

## `sources/bpf-next/include/uapi/linux/v4l2-mediabus.h`
Purpose: media-bus pixel format and frame-format UAPI for subdevices.

- Important symbols: `V4L2_MBUS_FRAMEFMT_SET_CSC`, `struct v4l2_mbus_framefmt`, and the userspace-only deprecated `enum v4l2_mbus_pixelcode` aliases generated from `MEDIA_BUS_FMT_*`.
- Dependencies: `linux/media-bus-format.h`, `linux/types.h`, `linux/videodev2.h`.
- Integration role: expresses a format on an internal media bus, including width/height/code plus colorspace, encoding, quantization, transfer function, and a small flag field.
- Risks: the YCbCr/HSV encoding field is a union, so interpretation depends on the format class. Reserved fields should be zeroed. The old `v4l2_mbus_pixelcode` enum is frozen and deprecated.
- Study notes: this header matters most when following pad-to-pad negotiation in media-controller/subdev pipelines rather than userspace capture node formats.

## `sources/bpf-next/include/uapi/linux/v4l2-subdev.h`
Purpose: userspace ioctl API for V4L2 subdevices and pad/stream configuration.

- Important symbols: `enum v4l2_subdev_format_whence`, structs for format/crop/selection/frame interval/routing/client capability, route flags (`V4L2_SUBDEV_ROUTE_FL_ACTIVE`), subdev capabilities (`V4L2_SUBDEV_CAP_*`), client capability flags (`V4L2_SUBDEV_CLIENT_CAP_*`), and the `VIDIOC_SUBDEV_*` ioctl set.
- Dependencies: `linux/const.h`, `linux/ioctl.h`, `linux/types.h`, `linux/v4l2-common.h`, `linux/v4l2-mediabus.h`.
- Integration role: this is the control plane for sensor/bridge/ISP subdevices in media-controller pipelines, including pad formats, enumerations, crop/selection, frame intervals, multiplexed streams, and route tables.
- Risks: several structs carry stream-aware fields that are only honored if the client advertises capability. The old crop API is explicitly obsolete. Many arrays are reserved and must be zeroed for forward compatibility.
- Study notes: the key distinction is between negotiation-time `TRY` state and live `ACTIVE` state. Routing and stream IDs are the modern multiplexed-stream extension points.

## `sources/bpf-next/include/uapi/linux/vbox_err.h`
Purpose: shared VirtualBox status/error code namespace for guest-host interfaces.

- Important symbols: `VINF_SUCCESS`, `VINF_HGCM_ASYNC_EXECUTE`, and many negative `VERR_*` constants grouped around generic, filesystem, networking, and miscellaneous failures.
- Dependencies: none.
- Integration role: these codes are returned through VirtualBox guest ioctls and request headers instead of native Linux `errno` values.
- Risks: these are a distinct status space, so callers must not confuse `VERR_*` with kernel syscall return codes. Success is `0`, async success is positive, failures are negative.
- Study notes: this file is pure numeric ABI; higher-level structs in the VBox headers surface these values in fields like `rc`.

## `sources/bpf-next/include/uapi/linux/vbox_vmmdev_types.h`
Purpose: shared VirtualBox VMMDev and HGCM type definitions used by guest-host requests and the `vboxguest` ioctl ABI.

- Important symbols: `VMMDEV_ASSERT_SIZE`, `enum vmmdev_request_type`, requestor bitmasks (`VMMDEV_REQUESTOR_*`), HGCM service location structs, HGCM parameter type enums, 32-bit and 64-bit HGCM parameter layouts, `vmmdev_hgcm_pagelist`, and the `VMMDEVREQ_HGCM_CALL` arch-dependent selector.
- Dependencies: `asm/bitsperlong.h`, `linux/types.h`.
- Integration role: defines the cross-arch binary layout for VirtualBox host-guest calls, especially HGCM RPC-style argument passing and page-list descriptions.
- Risks: this file is extremely ABI-sensitive. The compile-time size assertions show that exact struct sizes matter. There are separate 32-bit and 64-bit parameter encodings, and packed unions/pointer fields must match the host protocol exactly.
- Study notes: focus on three layers:
  - request typing and requestor classification;
  - service location descriptor;
  - HGCM parameter marshalling, including pagelist mode for buffer sharing.

## `sources/bpf-next/include/uapi/linux/vboxguest.h`
Purpose: Linux ioctl UAPI for the VirtualBox guest additions driver.

- Important symbols: `struct vbg_ioctl_hdr`, `VBG_IOC_VERSION`, per-ioctl payload structs (`vbg_ioctl_driver_version_info`, `vbg_ioctl_hgcm_connect`, `vbg_ioctl_hgcm_disconnect`, `vbg_ioctl_hgcm_call`, `vbg_ioctl_wait_for_events`, `vbg_ioctl_change_filter`, `vbg_ioctl_acquire_guest_caps`, `vbg_ioctl_set_guest_caps`, `vbg_ioctl_check_balloon`, `vbg_ioctl_write_coredump`), and the `VBG_IOCTL_*` macros.
- Dependencies: `asm/bitsperlong.h`, `linux/ioctl.h`, `linux/vbox_err.h`, `linux/vbox_vmmdev_types.h`.
- Integration role: wraps VMMDev/HGCM operations in Linux ioctls, with a common header mirroring the VMMDev request header to reduce duplicate validation.
- Risks: mixed in/out union payloads require the caller to populate the correct side. `rc` in `vbg_ioctl_hdr` uses VirtualBox status codes, not Linux errno. HGCM call layout depends on process bitness via different ioctl numbers and trailing parameter arrays.
- Study notes: this header is the practical userspace entry point; the most important recurring pattern is `vbg_ioctl_hdr` followed by a unioned request/response body.

## `sources/bpf-next/include/uapi/linux/vdpa.h`
Purpose: generic-netlink UAPI for managing vDPA devices and management devices.

- Important symbols: family identity (`VDPA_GENL_NAME`, `VDPA_GENL_VERSION`), `enum vdpa_command`, and `enum vdpa_attr` with attributes for mgmtdev identity, device identity/capabilities, net config, negotiated/provisioned features, vendor attributes, and block-device config.
- Dependencies: none in this header.
- Integration role: defines the command/attribute vocabulary used by netlink tooling to create, delete, inspect, and configure vDPA devices.
- Risks: attribute ordering is ABI. `VDPA_ATTR_PAD` is explicitly reserved for 64-bit alignment. Callers must match attribute type comments (`u32`, `u64`, string, binary).
- Study notes: the header is schema-like: commands plus typed attributes. The visible evolution trend is expansion from base device info into transport-specific net/block configuration and vendor extensions.

## `sources/bpf-next/include/uapi/linux/vduse.h`
Purpose: UAPI for VDUSE, the userspace-driven vDPA/virtio device framework.

- Important symbols: API version constants, control-device ioctls (`VDUSE_GET_API_VERSION`, `VDUSE_SET_API_VERSION`, `VDUSE_CREATE_DEV`, `VDUSE_DESTROY_DEV`), device ioctls for IOTLB, config, virtqueue setup/info/eventfds, UMEM registration, and control-message structs used with `read(2)`/`write(2)` on `/dev/vduse/$NAME`.
- Dependencies: `linux/types.h`; ioctl encoding macros are used but not included here directly.
- Integration role: splits responsibility between a global control device and per-device char devices. Userspace creates the device, registers memory/IOTLB mappings, configures virtqueues, services control requests, and injects interrupts.
- Risks: flexible-array structs (`vduse_dev_config`, `vduse_config_data`) require careful sizing. Several structures are version-gated by API version 1 (`ngroups`, `nas`, ASID-aware variants). Virtqueue state differs between split and packed rings, and request/response matching uses `request_id`.
- Study notes: this is both ioctl ABI and message ABI. The core concepts are virtqueue lifecycle, IOVA/IOTLB ownership, and userspace servicing of kernel-emitted device requests.

## `sources/bpf-next/include/uapi/linux/vesa.h`
Purpose: exports VESA display power-management blanking modes.

- Important symbols: `enum vesa_blank_mode` with aliases `VESA_NO_BLANKING`, `VESA_VSYNC_SUSPEND`, `VESA_HSYNC_SUSPEND`, `VESA_POWERDOWN`, `VESA_BLANK_MAX`.
- Dependencies: none.
- Integration role: gives stable symbolic values for monitor power/blanking states.
- Risks: values are intentionally both enum members and macros; code should not duplicate numeric assumptions when symbolic constants exist.
- Study notes: `VESA_POWERDOWN` is composed from the suspend bits, so the enum doubles as a small bitmask space.

## `sources/bpf-next/include/uapi/linux/veth.h`
Purpose: tiny UAPI enum for veth link attributes.

- Important symbols: `VETH_INFO_UNSPEC`, `VETH_INFO_PEER`, `VETH_INFO_MAX`.
- Dependencies: none.
- Integration role: likely used as a netlink attribute namespace when describing/configuring a veth peer endpoint.
- Risks: extremely small namespace, so extension is by enum growth; userspace should respect `VETH_INFO_MAX`.
- Study notes: this file is intentionally minimal and schema-like, similar to other rtnetlink attribute headers.
