## `sources/bpf-next/include/uapi/drm/xe_drm.h`
- Purpose: primary Xe DRM uAPI header. It defines ioctl numbers, query payloads, execution/memory-management structs, observation/OA/EU-stall interfaces, and RAS identifier enums. This is ABI-critical and explicitly constrained for backward compatibility.
- Important symbols/configuration: `DRM_XE_*` ioctl ordinals and `DRM_IOCTL_XE_*` encodings; extensibility via `drm_xe_user_extension` and `drm_xe_ext_set_property`; device queries (`DRM_XE_DEVICE_QUERY_*`) returning flexible-array payloads like engines, mem regions, GT list, topology, OA units, EU stall; core runtime objects include GEM (`drm_xe_gem_create`), VM (`drm_xe_vm_create`, `drm_xe_vm_bind*`, `drm_xe_madvise`, `drm_xe_vm_get_property`), exec queues, syncs, exec submission, user fences, observation streams.
- Dependencies/integration: depends on generic DRM UAPI (`drm.h`) and Linux fixed-width types. It is the contract between userspace driver stacks and the kernel Xe driver for scheduling, address-space control, profiling, protected content, and telemetry.
- Risks: many flexible arrays and pointer-as-`__u64` fields require strict size probing and alignment; numerous MBZ/reserved fields imply forward-compat validation; bitmasks often index returned region/GT arrays directly, so userspace must not assume ordering; PAT/coherency/compression semantics are generation-specific and easy to misuse.
- Study notes: mentally group the file into query path, memory/VM path, exec/sync path, observation path, then PXP/RAS. Pay attention to two-step “size=0 then allocate” query patterns and to extension-chain usage, which is the main ABI evolution mechanism.

## `sources/bpf-next/include/uapi/fwctl/bnxt.h`
- Purpose: device-specific FWCTL supplement for Broadcom BNXT.
- Important symbols/configuration: `enum fwctl_bnxt_commands` advertises inline/query/send command classes; `struct fwctl_info_bnxt` exposes `uctx_caps`.
- Dependencies/integration: extends generic `fwctl.h` discovery data for `FWCTL_DEVICE_TYPE_BNXT`; only includes `<linux/types.h>`.
- Risks: this header is intentionally minimal, so capabilities interpretation must come from driver-side documentation or companion code.
- Study notes: treat it as a device-info schema, not a full RPC format definition.

## `sources/bpf-next/include/uapi/fwctl/cxl.h`
- Purpose: CXL-specific FWCTL RPC payload definitions for mailbox commands.
- Important symbols/configuration: `struct fwctl_rpc_cxl` wraps CXL mailbox request header (`opcode`, `flags`, `op_size`) plus typed unions for feature commands; `struct fwctl_rpc_cxl_out` returns `size`, `retval`, and either typed supported-features output or raw payload via flexible array.
- Dependencies/integration: depends on `<cxl/features.h>` for typed mailbox payloads and plugs into generic `FWCTL_RPC` from `fwctl.h`.
- Risks: union overlays mean opcode must match the payload shape; output may be typed only for some commands and otherwise raw bytes; reserved fields are MBZ ABI surface.
- Study notes: the `__struct_group` usage makes the fixed header layout explicit and should be preserved by consumers doing size/version checks.

## `sources/bpf-next/include/uapi/fwctl/fwctl.h`
- Purpose: generic firmware-control ioctl ABI shared across device families.
- Important symbols/configuration: ioctl type `FWCTL_TYPE`; commands `FWCTL_INFO` and `FWCTL_RPC`; `enum fwctl_device_type` dispatches device-specific schemas; `enum fwctl_rpc_scope` encodes security/privilege scope from configuration access to full debug write; `struct fwctl_info` and `struct fwctl_rpc` are size-prefixed, extensible ioctl payloads.
- Dependencies/integration: base header for the `fwctl/*` device-family headers. Device-specific `out_device_data` and RPC buffer formats are selected by `out_device_type`.
- Risks: the contract relies on zeroing unknown tail bytes and reserved fields, with `E2BIG`/`EOPNOTSUPP` distinguishing compatibility vs unsupported semantics; `scope` is security-sensitive and may taint the kernel for debug-write modes.
- Study notes: this file establishes the compatibility model for the whole FWCTL subsystem; the size-first ioctl pattern is the key convention.

## `sources/bpf-next/include/uapi/fwctl/mlx5.h`
- Purpose: Mellanox/NVIDIA mlx5-specific FWCTL device-info schema.
- Important symbols/configuration: `struct fwctl_info_mlx5` returns bound firmware UID and enabled user-context capabilities.
- Dependencies/integration: pairs with `FWCTL_DEVICE_TYPE_MLX5` from `fwctl.h`; comments explain that the FWCTL FD is bound to an mlx5 firmware user context and command headers will be rewritten with that UID.
- Risks: userspace must understand that FWCTL mediates firmware security scope through UID/capability binding, not by passing arbitrary command headers.
- Study notes: unlike `cxl.h`, this header does not define RPC payload structs, only discovery metadata.

## `sources/bpf-next/include/uapi/fwctl/pds.h`
- Purpose: AMD Pensando/PDS FWCTL device-info and RPC schema.
- Important symbols/configuration: `struct fwctl_info_pds` with `uctx_caps`; capability enum `PDS_FWCTL_QUERY_CAP` / `PDS_FWCTL_SEND_CAP`; `struct fwctl_rpc_pds` defines nested `in`/`out` payloads with opcode, endpoint, lengths, payload pointers, and firmware return value.
- Dependencies/integration: extends generic FWCTL info/RPC model for `FWCTL_DEVICE_TYPE_PDS`.
- Risks: dual length/pointer pairs on both directions require careful buffer ownership; reserved fields should stay zero for ABI growth.
- Study notes: unlike CXL’s typed union model, PDS RPC is mostly opaque endpoint/opcode plus linear payload buffers.

## `sources/bpf-next/include/uapi/linux/a.out.h`
- Purpose: legacy a.out executable/object format UAPI: magic numbers, header decoding macros, symbol/relocation structs, and file layout helpers.
- Important symbols/configuration: machine types (`enum machine_type`), exec header accessors (`N_MAGIC`, `N_MACHTYPE`, `N_TXTOFF`, etc.), format magics (`OMAGIC`, `NMAGIC`, `ZMAGIC`, `QMAGIC`, `CMAGIC`), symbol types (`N_TEXT`, `N_DATA`, `N_INDR`, set-element symbols), `struct nlist`, `struct relocation_info`.
- Dependencies/integration: relies on `asm/a.out.h` for `struct exec`; pulls page/segment size details from architecture headers or userspace `getpagesize()`.
- Risks: macro-heavy API with arch-dependent behavior and conditional definitions; bitfields in `relocation_info` are ABI-sensitive; largely obsolete but still relevant to old binary tooling and loaders.
- Study notes: understand it as binary-format metadata, not runtime kernel API. The offset macros encode the file layout contract.

## `sources/bpf-next/include/uapi/linux/acct.h`
- Purpose: BSD-style process accounting record formats shared with kernel accounting logs.
- Important symbols/configuration: compressed time/resource types `comp_t` and `comp2_t`; record layouts `struct acct` and `struct acct_v3`; flags `AFORK`, `ASU`, `ACORE`, `AXSIG`, etc.; `ACCT_BYTEORDER`, `ACCT_VERSION`, `AHZ`.
- Dependencies/integration: includes arch byte order and timing constants; consumed by both kernel accounting code and userland parsers of accounting files.
- Risks: historical compatibility quirks (`ac_uid16`, `ac_gid16`, m68k padding exception); mixed representation for elapsed time in `acct_v3` (`float` in userspace, `__u32` in kernel build); endianness marker must be honored by tooling.
- Study notes: focus on file-format stability and old/new record-version differences when writing parsers.

## `sources/bpf-next/include/uapi/linux/acrn.h`
- Purpose: extensive ioctl ABI for the ACRN Hypervisor Service Module (`/dev/acrn_hsm`).
- Important symbols/configuration: I/O request model (`acrn_mmio_request`, `acrn_pio_request`, `acrn_pci_request`, `acrn_io_request`, request states/types), VM lifecycle structs (`acrn_vm_creation`, `acrn_vcpu_regs`, memory maps, passthrough devices, virtual devices), MSI/irqfd/ioeventfd helpers, and the large set of `ACRN_IOCTL_*` commands.
- Dependencies/integration: integrates userspace VM management with hypervisor-facing structures; uses little-endian fields in guest register snapshots and packed/aligned structs for direct hypervisor consumption.
- Risks: many structs are passed “directly to hypervisor,” so layout/endianness/alignment are strict ABI; `acrn_io_request` state transitions require atomicity/barriers; unions and fixed-size buffers make partial initialization bugs likely.
- Study notes: break the file into three planes: I/O emulation ring, VM/register/memory control, and passthrough/notification/eventfd plumbing. The comments around `acrn_io_request` are the key behavioral contract.

## `sources/bpf-next/include/uapi/linux/adb.h`
- Purpose: Apple Desktop Bus command and packet-kind constants.
- Important symbols/configuration: command encoders `ADB_FLUSH`, `ADB_WRITEREG`, `ADB_READREG`; default device IDs (`ADB_KEYBOARD`, `ADB_MOUSE`, etc.); packet kinds (`ADB_PACKET`, `CUDA_PACKET`, `PMU_PACKET`, etc.); `ADB_QUERY_GETDEVINFO`.
- Dependencies/integration: standalone constant header for old ADB driver/userspace coordination.
- Risks: no structs or size/versioning, so semantics live entirely in numeric encodings and comments.
- Study notes: most of the value is historical protocol encoding, especially the bit-packed command byte layout.

## `sources/bpf-next/include/uapi/linux/adfs_fs.h`
- Purpose: on-disk ADFS disc record layout exposed to userspace.
- Important symbols/configuration: packed `struct adfs_discrecord` describing media geometry, root location, disc size, format version, root size, and bitfields like `log2sharesize` and `big_flag`; offsets/constants `ADFS_DISCRECORD`, `ADFS_DR_OFFSET`, `ADFS_DR_SIZE`.
- Dependencies/integration: depends on `<linux/magic.h>` and little-endian integer types; used by filesystem tooling that reads raw media metadata.
- Risks: packed + aligned struct with bitfields is ABI-sensitive; consumers must respect little-endian fields and fixed on-disk offset `0xc00`.
- Study notes: this is an on-disk schema rather than an ioctl ABI.

## `sources/bpf-next/include/uapi/linux/affs_hardblocks.h`
- Purpose: Amiga AFFS/RDB on-disk hardblock definitions.
- Important symbols/configuration: big-endian `struct RigidDiskBlock` and `struct PartitionBlock`; magic IDs `IDNAME_RIGIDDISK` (`"RDSK"`) and `IDNAME_PARTITION` (`"PART"`); `RDB_ALLOCATION_LIMIT`.
- Dependencies/integration: filesystem/partitioning tools use these to parse Amiga rigid disk blocks.
- Risks: strict big-endian interpretation; no packing annotations, so consumers must rely on the defined field ordering matching the expected disk format.
- Study notes: primarily binary-layout metadata for legacy media tooling.

## `sources/bpf-next/include/uapi/linux/agpgart.h`
- Purpose: userspace ioctl ABI for the legacy AGP GART subsystem.
- Important symbols/configuration: ioctl set `AGPIOC_*`; userspace-visible structs `agp_info`, `agp_setup`, `agp_segment`, `agp_region`, `agp_allocate`, `agp_bind`, `agp_unbind`; `AGP_DEVICE` path.
- Dependencies/integration: conditionally hides most definitions from kernel builds; relies on kernel scalar typedefs like `__kernel_size_t`/`__kernel_off_t`.
- Risks: only defined outside `__KERNEL__`, so dual-use code must account for that; pointer-bearing structs (`seg_list`) cross the ioctl boundary; legacy interface with platform-specific semantics.
- Study notes: this is an old character-device control plane, not part of modern DRM memory management.

## `sources/bpf-next/include/uapi/linux/aio_abi.h`
- Purpose: Linux native AIO ABI definitions (`iocb`, `io_event`, command codes, flags).
- Important symbols/configuration: `aio_context_t`; IOCB commands (`IOCB_CMD_PREAD`, `PWRITEV`, `POLL`, etc.); flags `IOCB_FLAG_RESFD` and `IOCB_FLAG_IOPRIO`; `struct io_event`; fixed 64-byte `struct iocb` with endian-dependent ordering of `aio_key` and `aio_rw_flags`.
- Dependencies/integration: depends on `<linux/fs.h>` for `__kernel_rwf_t`; used by raw AIO syscalls and compatibility layers.
- Risks: endian-conditioned field order is easy to mishandle in userspace bindings; this is older Linux AIO, distinct from `io_uring`; reserved fields still occupy ABI space.
- Study notes: remember that the kernel writes `aio_key`; most modern code prefers `io_uring`, but this remains stable syscall ABI.

## `sources/bpf-next/include/uapi/linux/am437x-vpfe.h`
- Purpose: TI AM437x VPFE/CCDC private V4L2 configuration ABI for raw capture.
- Important symbols/configuration: enums for raw data width, black clamp sample size/line count, A-law gamma width; config structs `vpfe_ccdc_a_law`, `vpfe_ccdc_black_clamp`, `vpfe_ccdc_black_compensation`, `vpfe_ccdc_config_params_raw`; private ioctl `VIDIOC_AM437X_CCDC_CFG`.
- Dependencies/integration: extends V4L2 via a driver-private ioctl over `videodev2.h`.
- Risks: explicitly marked experimental and subject to change; ioctl payload type is declared as `void *`, so userspace must know the real struct shape out of band.
- Study notes: useful mainly for board-/sensor-specific capture setup, not generic V4L2 applications.

## `sources/bpf-next/include/uapi/linux/amt.h`
- Purpose: rtnetlink UAPI for AMT (Automatic Multicast Tunneling) virtual interfaces.
- Important symbols/configuration: mode enum `AMT_MODE_GATEWAY` / `AMT_MODE_RELAY`; link attributes `IFLA_AMT_*` for mode, ports, local/remote/discovery IPs, physical link, max tunnels.
- Dependencies/integration: intended for netlink link creation/configuration, not ioctls.
- Risks: comments show attribute semantics vary by mode; misspelled comment text (“etier”) indicates this is thin declarative UAPI and not self-validating.
- Study notes: treat it like an attribute schema layered on top of generic rtnetlink link operations.

## `sources/bpf-next/include/uapi/linux/android/binder.h`
- Purpose: core Android Binder IPC ABI: metadata objects, transaction wire format, driver ioctls, and command/return protocol numbers.
- Important symbols/configuration: object type tags (`BINDER_TYPE_*`), binder-sized integer typedefs gated by `BINDER_IPC_32BIT`, metadata structs (`flat_binder_object`, `binder_fd_object`, `binder_buffer_object`, `binder_fd_array_object`), transaction structs (`binder_transaction_data*`), `binder_write_read`, versioning, freeze/error/debug structs, main driver ioctls (`BINDER_WRITE_READ`, `BINDER_VERSION`, etc.), and the `BR_*`/`BC_*` protocol enums.
- Dependencies/integration: foundational ABI between Android userspace runtimes and the binder driver; `binderfs.h` and other Binder-related headers build on this.
- Risks: mixed 32/64-bit compatibility is central; pointer translation, offsets arrays, and nested buffer/fd fixups are easy to get wrong; protocol enums reuse the same numeric opcode for structurally related variants (`BR_TRANSACTION_SEC_CTX` vs `BR_TRANSACTION`).
- Study notes: separate the file into three layers: object marshaling, ioctl control plane, and stream protocol (`BC_*` commands written, `BR_*` commands read). This is a binary protocol header, not just an ioctl list.

## `sources/bpf-next/include/uapi/linux/android/binder_netlink.h`
- Purpose: autogenerated generic-netlink family description for Binder event reporting.
- Important symbols/configuration: family name/version, `BINDER_CMD_REPORT`, report attribute IDs (`BINDER_A_REPORT_*`), multicast group `BINDER_MCGRP_REPORT`.
- Dependencies/integration: generated from `Documentation/netlink/specs/binder.yaml`; used by netlink listeners for Binder monitoring/reporting.
- Risks: generated headers must stay in sync with YAML schema; attribute numbering is part of ABI.
- Study notes: this is a lightweight netlink schema, complementary to the main Binder char-device ABI.

## `sources/bpf-next/include/uapi/linux/android/binderfs.h`
- Purpose: Binder filesystem control ABI for creating binder devices dynamically.
- Important symbols/configuration: `struct binderfs_device` with device name and allocated major/minor; ioctl `BINDER_CTL_ADD`.
- Dependencies/integration: includes Binder core UAPI and exposes binderfs control-node functionality.
- Risks: name buffer is fixed-size `BINDERFS_MAX_NAME + 1`; userspace must interact through the binderfs control device, not regular Binder nodes.
- Study notes: very small header; main value is enabling dynamic device provisioning in namespaces/containers.

## `sources/bpf-next/include/uapi/linux/apm_bios.h`
- Purpose: APM BIOS legacy userspace interface definitions.
- Important symbols/configuration: `struct apm_bios_info`; power state/event/error/device ID constants; APM capability flags; ioctls `APM_IOC_STANDBY` and `APM_IOC_SUSPEND`.
- Dependencies/integration: old power-management interface via ioctls and event semantics.
- Risks: obsolete subsystem on most systems; numeric constants are BIOS-protocol-facing and not self-describing.
- Study notes: mostly historical compatibility. Relevant only for very old APM-aware tooling.

## `sources/bpf-next/include/uapi/linux/arcfb.h`
- Purpose: tiny framebuffer driver UAPI for ARCFB-specific controls.
- Important symbols/configuration: `FBIO_WAITEVENT` and `FBIO_GETCONTROL2`.
- Dependencies/integration: extends generic framebuffer ioctl space.
- Risks: no payload struct defined here for `FBIO_GETCONTROL2` beyond `size_t`; semantics must come from driver documentation/code.
- Study notes: this is a thin ioctl declaration header.

## `sources/bpf-next/include/uapi/linux/arm_sdei.h`
- Purpose: ARM Software Delegated Exception Interface numeric ABI constants.
- Important symbols/configuration: SMCCC function ID base/macros `SDEI_1_0_FN_*`; version field extraction macros; return codes; event registration/status/info constants.
- Dependencies/integration: used by low-level firmware/arm64 code that invokes SDEI calls.
- Risks: pure numeric protocol header; misuse of function IDs or bitfield extraction causes silent firmware-call failures.
- Study notes: think of it as a firmware call-number catalog rather than a Linux ioctl ABI.

## `sources/bpf-next/include/uapi/linux/aspeed-lpc-ctrl.h`
- Purpose: ioctl ABI to map host LPC windows onto BMC flash or memory resources.
- Important symbols/configuration: window type constants, `struct aspeed_lpc_ctrl_mapping` with window type/id, host LPC address, BMC offset, size, and flags; ioctls `ASPEED_LPC_CTRL_IOCTL_GET_SIZE` and `MAP`.
- Dependencies/integration: host/BMC management tooling uses this to expose BMC resources over LPC.
- Risks: strict alignment/power-of-two constraints are documented but not encoded in types; wrong mapping parameters can expose unintended host-visible memory ranges.
- Study notes: the header is small, but the semantics are hardware-mapping sensitive.

## `sources/bpf-next/include/uapi/linux/aspeed-p2a-ctrl.h`
- Purpose: ioctl ABI to configure host access windows into ASPEED BMC memory via P2A.
- Important symbols/configuration: access mode flags `ASPEED_P2A_CTRL_READ_ONLY`/`READWRITE`; `struct aspeed_p2a_ctrl_mapping`; ioctls `SET_WINDOW` and `GET_MEMORY_CONFIG`.
- Dependencies/integration: management/security tooling uses it to grant host read or read/write access to selected BMC physical regions.
- Risks: comments note that once any region is mapped, all regions become readable, so the security model is subtle; read/write unlocks are security-sensitive.
- Study notes: unlike LPC window mapping, this interface is specifically about access permissions for host-to-BMC memory windows.

## `sources/bpf-next/include/uapi/linux/aspeed-video.h`
- Purpose: ASPEED V4L2 control extensions for video capture/encoding.
- Important symbols/configuration: input enum `VIDEO_INPUT_VGA`/`GFX`; custom controls `V4L2_CID_ASPEED_HQ_MODE` and `V4L2_CID_ASPEED_HQ_JPEG_QUALITY`.
- Dependencies/integration: builds on generic V4L2 control ID ranges.
- Risks: only control IDs are provided here; value ranges/behavior live elsewhere.
- Study notes: this is a minimal extension header for userspace control enumeration.

## `sources/bpf-next/include/uapi/linux/atalk.h`
- Purpose: AppleTalk socket addressing and basic protocol constants.
- Important symbols/configuration: address/port constants, max sizes, `SIOCATALKDIFADDR`, `struct atalk_addr`, `struct sockaddr_at`, `struct atalk_netrange`.
- Dependencies/integration: plugs into socket APIs via `AF_APPLETALK`-style addressing with `<linux/socket.h>`.
- Risks: legacy networking stack; endian correctness matters for `s_net` and network ranges.
- Study notes: useful as a classic socket-address ABI example.

## `sources/bpf-next/include/uapi/linux/atm.h`
- Purpose: top-level ATM userspace ABI: protocol constants, QoS/traffic descriptors, PVC/SVC sockaddr layouts, socket options, and header/PTI bit definitions.
- Important symbols/configuration: AAL constants, cell sizes, `SO_ATM*` option encoding macros, ATM cell header masks, traffic classes, `struct atm_trafprm`, `struct atm_qos`, `struct sockaddr_atmpvc`, `struct sockaddr_atmsvc`, and small inline “address in use” helpers.
- Dependencies/integration: central header that pulls in `atmapi.h`, `atmsap.h`, `atmioc.h`; many other ATM headers layer on it.
- Risks: many magic numeric protocol values; `__SO_ENCODE` packs level/number/size into a single integer and assumes a narrow level field; static inline helpers take structs by value.
- Study notes: this is the semantic root of the ATM stack. Learn PVC vs SVC address forms and QoS structs first.

## `sources/bpf-next/include/uapi/linux/atm_eni.h`
- Purpose: ENI ATM driver-specific ioctl declarations.
- Important symbols/configuration: `struct eni_multipliers`; ioctls `ENI_MEMDUMP` and `ENI_SETMULT`.
- Dependencies/integration: uses generic ATM interface ioctl wrapper `struct atmif_sioc`.
- Risks: private driver ioctls; semantics are not discoverable from types alone.
- Study notes: representative of many ATM per-driver adjunct headers.

## `sources/bpf-next/include/uapi/linux/atm_he.h`
- Purpose: HE ATM driver private register-access ioctl definitions.
- Important symbols/configuration: `HE_GET_REG`, register type constants (`PCI`, `RCM`, `TCM`, `MBOX`), `struct he_ioctl_reg`.
- Dependencies/integration: uses ATM private ioctl space.
- Risks: exposes direct register access categories, so misuse is hardware-specific and potentially unsafe.
- Study notes: very small header; main point is the register selector taxonomy.

## `sources/bpf-next/include/uapi/linux/atm_idt77105.h`
- Purpose: IDT77105 PHY driver-specific stats ioctls.
- Important symbols/configuration: `struct idt77105_stats`; `IDT77105_GETSTAT` and `GETSTATZ`.
- Dependencies/integration: layered on ATM PHY private ioctl space and `atmif_sioc`.
- Risks: stats retrieval shape is stable, but the meaning/cadence of counters is PHY-specific.
- Study notes: `GETSTATZ` follows the common “read and zero” pattern.

## `sources/bpf-next/include/uapi/linux/atm_nicstar.h`
- Purpose: NICSTAR ATM driver-specific buffer pool controls/stats.
- Important symbols/configuration: ioctls `NS_GETPSTAT`, `NS_SETBUFLEV`, `NS_ADJBUFLEV`; `buf_nr`, `pool_levels`, buffer type constants.
- Dependencies/integration: uses ATM SAR private ioctl ranges.
- Risks: tuning parameters are hardware/driver-specific; count/level semantics are not standardized.
- Study notes: the focus is buffer pool management, not connection control.

## `sources/bpf-next/include/uapi/linux/atm_tcp.h`
- Purpose: ATMTCP encapsulation/control protocol definitions for tunneling ATM over TCP.
- Important symbols/configuration: `struct atmtcp_hdr`, control magic `ATMTCP_HDR_MAGIC`, control types `OPEN`/`CLOSE`, `struct atmtcp_control`, interface ioctls `SIOCSIFATMTCP`, `ATMTCP_CREATE`, `ATMTCP_REMOVE`.
- Dependencies/integration: depends on ATM socket/QoS/address structs and opaque kernel pointer type `atm_kptr_t`.
- Risks: mixed host/network byte order conventions are explicitly split between header and command payload; consumers must respect that boundary.
- Study notes: comments include a compact field-usage matrix; that is the fastest way to understand message directionality.

## `sources/bpf-next/include/uapi/linux/atm_zatm.h`
- Purpose: ZATM driver-specific free-buffer-pool stats/config UAPI.
- Important symbols/configuration: ioctls `ZATM_GETPOOL`, `GETPOOLZ`, `SETPOOL`; `struct zatm_pool_info`, `struct zatm_pool_req`; pool ID constants and timer history size.
- Dependencies/integration: another ATM private-driver extension using `atmif_sioc`.
- Risks: pool numbering has semantic conventions (`OAM`, `AAL0`, `AAL5` base) that callers must preserve.
- Study notes: similar pattern to NICSTAR, but with richer per-pool tuning fields.

## `sources/bpf-next/include/uapi/linux/atmapi.h`
- Purpose: small ATM API compatibility shim.
- Important symbols/configuration: `__ATM_API_ALIGN` for sparc/ia64 alignment requirements; opaque kernel-pointer transport type `atm_kptr_t`.
- Dependencies/integration: included by nearly every ATM UAPI header to normalize layout.
- Risks: the opaque 8-byte pointer wrapper is deliberate; code must not assume native pointer types.
- Study notes: this header is foundational for ATM ABI layout correctness.

## `sources/bpf-next/include/uapi/linux/atmarp.h`
- Purpose: ATM ARP kernel-daemon control interface definitions.
- Important symbols/configuration: retry/unresolved-packet limits; ioctls `ATMARPD_CTRL`, `ATMARP_MKIP`, `SETENTRY`, `ENCAP`; control message enum `atmarp_ctrl_type`; `struct atmarp_ctrl`.
- Dependencies/integration: used between kernel ATM CLIP layer and an ATM ARP daemon.
- Risks: daemon-facing protocol with small message set; wrong control-flow handling would break address resolution rather than fail locally.
- Study notes: understand it as a control socket protocol, not a general socket API.

## `sources/bpf-next/include/uapi/linux/atmbr2684.h`
- Purpose: RFC 1483/2684 bridged/routed ATM backend configuration ABI.
- Important symbols/configuration: media/FCS/encapsulation/payload constants; device creation `struct atm_newif_br2684`; interface selector `struct br2684_if_spec`; backend attach config `struct atm_backend_br2684`; experimental filter structs and `BR2684_SETFILT`.
- Dependencies/integration: layered on the generic ATM backend model (`ATM_SETBACKEND`, `ATM_NEWBACKENDIF`) and socket/address types.
- Risks: multiple mode axes interact: media, encapsulation, FCS handling, routed vs bridged. Some fields are documented as unsupported but still ABI-visible.
- Study notes: start with `atm_backend_br2684`; that is the main userspace attach contract.

## `sources/bpf-next/include/uapi/linux/atmclip.h`
- Purpose: minimal Classical IP over ATM constants and interface-creation ioctl.
- Important symbols/configuration: LLC header length, default MTU, idle timer/check interval, `SIOCMKCLIP`.
- Dependencies/integration: depends on ATM ioctl numbering via `ATMIOC_CLIP`.
- Risks: tiny header, but values are protocol defaults that affect interoperability.
- Study notes: mostly historical companion to `atmarp.h`.

## `sources/bpf-next/include/uapi/linux/atmdev.h`
- Purpose: ATM device/driver management ABI: interface ioctls, statistics, loopback modes, backend IDs, and helper structs.
- Important symbols/configuration: line-rate macros (`ATM_OC3_PCR`, etc.), `struct atm_aal_stats`, `struct atm_dev_stats`, `struct atm_iobuf`, `struct atm_cirange`; large ioctl set `ATM_GET*`, `ATM_SET*`, `ATM_NEWBACKENDIF`, `ATM_ADDPARTY`; backend IDs (`RAW`, `PPP`, `BR2684`); loopback mode encoding macros and VC state text maps.
- Dependencies/integration: central management header over the ATM stack, dependent on `atm.h`, `atmioc.h`, `atmapi.h`.
- Risks: ioctl numbers span many subdomains; loopback encoding packs locality and layer into bit fields; various string/array buffers are caller-owned through `atm_iobuf`.
- Study notes: this is the control-plane counterpart to `atm.h`’s data-plane/QoS/addressing definitions.

## `sources/bpf-next/include/uapi/linux/atmioc.h`
- Purpose: namespace partitioning for ATM ioctl number allocation.
- Important symbols/configuration: ranges like `ATMIOC_PHYCOM`, `PHYTYP`, `PHYPRV`, `SARCOM`, `SARPRV`, `ITF`, `BACKEND`, `CLIP`, `SPECIAL`.
- Dependencies/integration: included by all ATM ioctl-bearing headers.
- Risks: purely numeric, but collisions or misuse across ranges would break driver/userspace interoperability.
- Study notes: useful as a map when reading the many ATM adjunct headers.

## `sources/bpf-next/include/uapi/linux/atmlec.h`
- Purpose: ATM LANE daemon/kernel interface and data/control socket declarations.
- Important symbols/configuration: `ATMLEC_CTRL`, `DATA`, `MCAST`; `atmlec_msg_type`; `struct atmlec_config_msg`, `struct atmlec_msg`, `struct atmlec_ioc`; `MAX_LEC_ITF`.
- Dependencies/integration: uses ATM addresses/QoS plus Ethernet MAC sizing, representing the userspace daemon protocol for LAN Emulation.
- Risks: union-heavy message struct with mode-dependent fields and optional LANE2 TLVs; semantic correctness depends on matching `type`.
- Study notes: `atmlec_msg` is the core schema; read comments on proxying and LANE2-specific fields carefully.

## `sources/bpf-next/include/uapi/linux/atmmpc.h`
- Purpose: MPOA daemon/kernel interface for ATM shortcut routing/control.
- Important symbols/configuration: control/data ioctls, ingress/egress socket types, control-info structs (`in_ctrl_info`, `eg_ctrl_info`), MPC parameters, `struct k_message`, LLC/SNAP header, TLV/device-type constants, many daemon message type IDs.
- Dependencies/integration: builds atop ATM addresses/QoS and `atmapi.h`.
- Risks: protocol is stateful and daemon-coordinated; message IDs are opaque integers, and mixed endian/network fields require care.
- Study notes: treat `k_message` as the main wire payload and the message-type macros as the state machine vocabulary.

## `sources/bpf-next/include/uapi/linux/atmppp.h`
- Purpose: PPP-over-ATM backend attach config.
- Important symbols/configuration: encapsulation constants and `struct atm_backend_ppp`.
- Dependencies/integration: used with `ATM_SETBACKEND`/`ATM_BACKEND_PPP`.
- Risks: simple but mode-sensitive; encapsulation mismatch breaks PPP framing.
- Study notes: this is one of the smallest ATM backend headers.

## `sources/bpf-next/include/uapi/linux/atmsap.h`
- Purpose: ATM Service Access Point addressing definitions for low-/high-layer protocol identification.
- Important symbols/configuration: protocol IDs for L2/L3/high-layer/mode fields; terminal/multiplexing codes; `struct atm_blli`, `struct atm_bhli`, `struct atm_sap`; helper `blli_in_use`.
- Dependencies/integration: used inside `atm.h` and `atmsvc.h` for signaling/service description.
- Risks: many protocol-specific subformats are multiplexed in unions; only some fields are valid for specific protocol IDs.
- Study notes: BLLI/BHLI are signaling metadata, not transport data. Understanding the unions is enough for most review tasks.

## `sources/bpf-next/include/uapi/linux/atmsvc.h`
- Purpose: ATM signaling daemon interface definitions.
- Important symbols/configuration: control ioctl `ATMSIGD_CTRL`; `enum atmsvc_msg_type`; `struct atmsvc_msg`; policy macro `SELECT_TOP_PCR`.
- Dependencies/integration: combines ATM kernel pointer tokens, PVC/SVC addresses, QoS, and SAP into a daemon-facing control message.
- Risks: signaling state machine is encoded in message types/comments rather than types alone; `reply` carries overloaded success/error semantics.
- Study notes: focus on the message envelope and the comments about PCR selection and reply meanings.

## `sources/bpf-next/include/uapi/linux/audit.h`
- Purpose: full Linux Audit UAPI: netlink message types, rule fields/operators, architecture encodings, status/features structs, and rule payload layout.
- Important symbols/configuration: large message-type ranges (`AUDIT_GET`, `AUDIT_SYSCALL`, `AUDIT_BPF`, integrity/anomaly types, etc.); filter classes/actions; field IDs and compare operators; architecture tags `AUDIT_ARCH_*`; status/feature structs (`audit_status`, `audit_features`, `audit_tty_status`); variable-length `struct audit_rule_data`.
- Dependencies/integration: netlink-driven interface between kernel audit subsystem and auditd/userspace tools; uses ELF machine IDs for syscall-arch tagging.
- Risks: extremely dense numeric namespace; rule semantics combine field IDs, operator bits, negation, syscall masks, and optional string blobs, making parser/serializer bugs likely; ABI spans kernel/userspace policy and event transport.
- Study notes: split the file into four concepts: message taxonomy, rule filtering model, arch tagging, and daemon status/features. `audit_rule_data` is the key structure.

## `sources/bpf-next/include/uapi/linux/auto_dev-ioctl.h`
- Purpose: richer autofs device ioctl ABI for mount-point control through the `autofs` misc device.
- Important symbols/configuration: version constants, argument structs (`args_protover`, `openmount`, `timeout`, etc.), master envelope `struct autofs_dev_ioctl` with trailing `path[]`, helper `init_autofs_dev_ioctl()`, command enum, and `AUTOFS_DEV_IOCTL_*` encodings.
- Dependencies/integration: builds directly on `auto_fs.h` packet/ioctl concepts and reuses `AUTOFS_IOCTL`.
- Risks: variable-size struct with trailing path means callers must size buffers exactly; command-specific union members require correct dispatch; version fields must be initialized.
- Study notes: this is the modern, multiplexed autofs control ABI, whereas `auto_fs.h` carries older direct ioctls and daemon packets.

## `sources/bpf-next/include/uapi/linux/auto_fs.h`
- Purpose: core autofs protocol definitions: daemon packet formats, ioctl numbers, mount types, and protocol version constants.
- Important symbols/configuration: protocol versions/subversion, stable-width `autofs_wqt_t`, packet structs (`autofs_packet_missing`, `expire`, `autofs_v5_packet`, unions), ioctl set (`AUTOFS_IOC_*`), expire flags, mount-type helpers (`AUTOFS_TYPE_*`, inline setters/testers), notification enum.
- Dependencies/integration: shared between kernel autofs and userspace automount daemon; `auto_fs4.h` is just a compatibility include.
- Risks: protocol versioning matters because packet formats changed between v3/v4/v5; width of `autofs_wqt_t` is explicitly frozen across compat modes; path buffers are fixed `NAME_MAX+1`.
- Study notes: the file documents both ioctl ABI and daemon pipe packet ABI. The versioned packet families are the main study target.

## `sources/bpf-next/include/uapi/linux/auto_fs4.h`
- Purpose: compatibility wrapper preserving the old `auto_fs4.h` include path.
- Important symbols/configuration: only includes `linux/auto_fs.h`.
- Dependencies/integration: no independent ABI; purely header aliasing.
- Risks: none beyond include-path compatibility assumptions.
- Study notes: useful signal that `auto_fs.h` subsumed the old v4 header.

## `sources/bpf-next/include/uapi/linux/auxvec.h`
- Purpose: symbolic constants for ELF auxiliary vector entries passed on process startup.
- Important symbols/configuration: `AT_*` keys such as `AT_PHDR`, `AT_RANDOM`, `AT_HWCAP*`, `AT_EXECFN`, `AT_MINSIGSTKSZ`; includes arch-specific extras from `asm/auxvec.h`.
- Dependencies/integration: used by runtime loaders, libc, and low-level process startup tooling.
- Risks: values are part of process ABI, so redefinitions are not possible; arch-specific additions may come from `asm/auxvec.h`.
- Study notes: this is process-startup metadata, not an ioctl surface. The newer entries here are the rseq and extended HWCAP slots.
