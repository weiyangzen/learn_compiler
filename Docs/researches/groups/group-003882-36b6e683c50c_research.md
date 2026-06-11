## `sources/bpf-next/include/uapi/linux/tipc_netlink.h`
Defines the TIPC generic-netlink UAPI for management/inspection. `TIPC_GENL_V2_NAME`, `TIPC_GENL_V2_VERSION`, the `TIPC_NL_*` command enum, and the many nested `TIPC_NLA_*` attribute enums are the ABI surface; comments encode expected payload types (`u32`, `u64`, string, flag, nest, sockaddr_storage, tlv). It depends only on generic netlink conventions, so integration is with kernel/userspace message builders/parsers rather than direct structs. Main risk is enum-order ABI drift or mis-nesting/size mismatches across attributes; study it as a schema definition for TIPC admin tooling.

## `sources/bpf-next/include/uapi/linux/tipc_sockets_diag.h`
Minimal AF_TIPC socket-diag request ABI. `struct tipc_sock_diag_req` carries family/protocol validation fields and a `tidiag_states` filter, and depends on `<linux/types.h>` plus `<linux/sock_diag.h>`. Integration role is initiating netlink/sock_diag queries for open TIPC sockets. Risk is low-level ABI strictness: padding must be zero and family/protocol must match kernel expectations.

## `sources/bpf-next/include/uapi/linux/tls.h`
UAPI for kernel TLS socket options and crypto parameter blobs. Important symbols are socket option IDs (`TLS_TX`, `TLS_RX`, etc.), version helpers/macros, cipher IDs plus per-cipher size constants, `struct tls_crypto_info`, cipher-specific TLS 1.2 crypto-info structs, and `TLS_INFO_*`/`TLS_CONF_*` enums for querying configuration. It depends on `<linux/types.h>` and is consumed by userspace configuring kTLS offload/software modes via `setsockopt`/`getsockopt`. Risks: ABI consumers must match version/cipher struct layout exactly, especially IV/key/salt/record-sequence sizes and zero-length fields like ChaCha20-Poly1305 salt.

## `sources/bpf-next/include/uapi/linux/toshiba.h`
Legacy Toshiba laptop SMM/ACPI userspace ABI. It exposes device/proc paths, a packed/alignment-sensitive `SMMRegisters` register image, and two ioctls: `TOSH_SMM` and `TOSHIBA_ACPI_SCI`. Dependencies are ioctl macros and the device node contract; integration is direct ioctl traffic to Toshiba-specific drivers. Risks are architecture/alignment sensitivity and implicit register semantics, especially the `eax` restriction for `TOSHIBA_ACPI_SCI`.

## `sources/bpf-next/include/uapi/linux/tps6594_pfsm.h`
Userspace ioctl ABI for the TPS6594 PMIC pre-configurable finite-state machine. `struct pmic_state_opt` carries retention/startup flags; ioctl commands such as `PMIC_GOTO_STANDBY`, `PMIC_SET_MCU_ONLY_STATE`, and `PMIC_SET_RETENTION_STATE` define the control surface. It depends on `<linux/const.h>`, `<linux/ioctl.h>`, and `<linux/types.h>`. Risk centers on semantic coupling to PMIC power-state behavior rather than complex layout; this is a small but hardware-critical control ABI.

## `sources/bpf-next/include/uapi/linux/trace_mmap.h`
Describes the mmap-visible metadata page for kernel tracing ring buffers. `struct trace_buffer_meta` exposes buffer geometry, reader state, counters, and loss/overrun stats; `TRACE_MMAP_IOCTL_GET_READER` advances/swaps the reader. It depends on `<linux/types.h>` and integrates with tracing consumers that mmap ring buffers instead of reading via text interfaces. Risks are snapshot consistency and cross-version expectations around `meta_struct_len`/`flags`; study it as a binary metadata contract.

## `sources/bpf-next/include/uapi/linux/tty.h`
Defines numeric line-discipline IDs for TTY subsystems. `N_TTY` through `N_CAN327` and `NR_LDISCS` are the visible ABI used in `TIOCSETD`/`TIOCGETD` style configuration elsewhere. There are no struct dependencies; integration is with serial/network-over-tty stacks. Risk is primarily semantic: the numbers are stable ABI, and `NR_LDISCS` must track the newest discipline plus one.

## `sources/bpf-next/include/uapi/linux/tty_flags.h`
Exports bit positions and masks for legacy serial/tty async flags. `ASYNCB_*` indices, `ASYNC_*` masks, and convenience masks like `ASYNC_FLAGS`, `ASYNC_USR_MASK`, and `ASYNC_SPD_MASK` define the ABI shared with serial configuration structures. It is split between user-visible and `#ifndef __KERNEL__` legacy internal flags, reflecting long-lived compatibility baggage. Risk is misunderstanding deprecated/defunct bits: comments explicitly mark obsolete flags and note kernel-only migration to `TTY_PORT_` flags.

## `sources/bpf-next/include/uapi/linux/typelimits.h`
Tiny helper header defining kernel-style integer bounds. It exports `__KERNEL_INT_MAX` and `__KERNEL_INT_MIN` only. Integration is as a utility include for other UAPI headers needing integer limits without libc. Risk is negligible; study note is that it intentionally avoids broader standard limits coverage.

## `sources/bpf-next/include/uapi/linux/types.h`
Core Linux UAPI type definitions layered atop `<asm/types.h>` and `<linux/posix_types.h>`. Important pieces are optional `__s128`/`__u128`, sparse-oriented `__bitwise` tagging, endian-qualified types (`__le16`, `__be32`, etc.), checksums (`__sum16`, `__wsum`), and 8-byte-aligned ABI-safe types (`__aligned_u64`, etc.). Integration role is foundational across almost all UAPI headers. Risks are ABI/alignment issues if consumers substitute plain 64-bit fields for aligned variants, and semantic loss if endian/bitwise annotations are ignored in tooling.

## `sources/bpf-next/include/uapi/linux/ublk_cmd.h`
Large UAPI for the userspace block driver (`ublk`) control plane and I/O plane. Key pieces: control/io ioctls (`UBLK_U_CMD_*`, `UBLK_U_IO_*`), feature flags (`UBLK_F_*`), device states, packed control/data structs (`ublksrv_ctrl_cmd`, `ublksrv_ctrl_dev_info`, `ublksrv_io_desc`, `ublksrv_io_cmd`, `ublk_batch_io`, `ublk_params` plus nested param structs), and inline helpers for op/flag extraction and shared-memory address encoding. Dependencies are `<linux/types.h>` plus errno/ioctl context from including code; integration is tight with `io_uring` uring_cmd flows, zero-copy buffer registration, zoned block semantics, and recovery/quiesce features. Main risks are ABI complexity, flag interdependence, partial-commit semantics in batch mode, reserved-field forward compatibility, and correctness of packed bitfield/encoded-address interpretations.

## `sources/bpf-next/include/uapi/linux/udf_fs_i.h`
Small UDF filesystem ioctl header. It defines `UDF_GETEASIZE`, `UDF_GETEABLOCK`, `UDF_GETVOLIDENT`, and `UDF_RELOCATE_BLOCKS` as exported ioctls. Integration is with userspace filesystem tools talking to UDF inodes/devices. Risk is old-style weakly typed ioctl payloads (`void *`, `long`) that require callers to know external semantics.

## `sources/bpf-next/include/uapi/linux/udmabuf.h`
Userspace ABI for creating dma-bufs from memfd-backed ranges. `struct udmabuf_create`, `udmabuf_create_item`, `udmabuf_create_list`, `UDMABUF_FLAGS_CLOEXEC`, and the `UDMABUF_CREATE*` ioctls are the central pieces. Dependencies are `<linux/types.h>` and `<linux/ioctl.h>`; integration is with graphics/accelerator stacks wanting sharable DMA memory from userspace-managed file-backed regions. Risk lies in flexible-array handling, count/size validation, and alignment/range correctness for backing memfd segments.

## `sources/bpf-next/include/uapi/linux/udp.h`
Defines the on-wire UDP header and Linux UDP socket options/encapsulation constants. `struct udphdr` uses endian-tagged fields from `<linux/types.h>`; option IDs like `UDP_SEGMENT` and `UDP_GRO` plus encapsulation types (`UDP_ENCAP_*`) are the other notable ABI surface. Integration is with packet parsers and socket configuration code. Risks are limited to consumers mixing network-byte-order fields with host order and using Linux-specific options/encapsulation modes.

## `sources/bpf-next/include/uapi/linux/uhid.h`
Comprehensive userspace HID transport ABI for `/dev/uhid`. Important symbols are `enum uhid_event_type`, report/create/start request structs, `UHID_DATA_MAX`, compatibility legacy event/struct aliases, and the packed `struct uhid_event` tagged union that carries all traffic. It depends on `<linux/input.h>`, `<linux/types.h>`, and `<linux/hid.h>` and integrates with userspace emulated HID devices that exchange reports/events with the kernel HID subsystem. Risks: strict packed ABI, mixed legacy/current events, fixed-size large payload arrays, and the need to zero-extend short reads/writes as documented.

## `sources/bpf-next/include/uapi/linux/uinput.h`
UAPI for creating virtual input devices from userspace. Core elements are setup structs (`uinput_setup`, `uinput_abs_setup`, force-feedback upload/erase structs), device lifecycle ioctls (`UI_DEV_CREATE`, `UI_DEV_DESTROY`, `UI_DEV_SETUP`, `UI_ABS_SETUP`), capability bit setters (`UI_SET_*BIT`), FF request handshake ioctls, version/sysname queries, and legacy `uinput_user_dev`. It depends on `<linux/types.h>` and `<linux/input.h>` and integrates with evdev/input device emulation. Risks come from old-vs-new setup paths, FF callback protocol correctness, and kernel-version fallback behavior around `UI_DEV_SETUP`/`UI_ABS_SETUP`.

## `sources/bpf-next/include/uapi/linux/uio.h`
Defines `struct iovec` for scatter/gather I/O and extra dma-buf ancillary types. `dmabuf_cmsg` and `dmabuf_token` extend the header beyond classic POSIX UIO, while `UIO_FASTIOV` and `UIO_MAXIOV` bound vector sizes. Dependencies include `<linux/compiler.h>` for `__user` and `<linux/types.h>`. Risk is mostly ABI portability: `iovec` uses `__kernel_size_t`, and the dma-buf token/cmsg pieces assume matching ancillary-message conventions elsewhere.

## `sources/bpf-next/include/uapi/linux/uleds.h`
Very small userspace LED device descriptor header. `LED_MAX_NAME_SIZE` and `struct uleds_user_dev` define the creation metadata for userspace-driven LED devices. No explicit includes means consumers must already know the integer layout expectations. Risk is minimal; integration is with the LED subsystem’s userspace driver path.

## `sources/bpf-next/include/uapi/linux/ultrasound.h`
Legacy OSS/Gravis Ultrasound programming macros. It defines private sequencer command IDs (`_GUS_*`) and high-level macros (`GUS_VOICEON`, `GUS_RAMPRANGE`, etc.) that emit packed 8-byte private sequencer events via external sequencer buffer macros. Integration is entirely macro-based and assumes surrounding OSS sequencer context (`_SEQ_NEEDBUF`, `_seqbuf`, `SEQ_PRIVATE`). Risks are high hidden dependencies, no type safety, endianness/alignment assumptions when writing `unsigned short` into byte buffers, and obsolete command paths.

## `sources/bpf-next/include/uapi/linux/um_timetravel.h`
ABI for User-Mode Linux “time travel” scheduling, both message-based and shared-memory-based. Key parts are `struct um_timetravel_msg`, op enums (`UM_TIMETRAVEL_*`), shared-memory capability/flag enums, `union um_timetravel_schedshm_client`, and `struct um_timetravel_schedshm` with a 4K header plus flexible client array. It depends on `<linux/types.h>` and integrates a controller/calendar with UML guests using socket messages and optional shared-memory synchronization. Risks are concurrency/protocol-ordering heavy: fields have writer ownership rules in comments, versioning via `UM_TIMETRAVEL_SCHEDSHM_VERSION` matters, and shared-memory clients must honor natural alignment and controller time domain rules.

## `sources/bpf-next/include/uapi/linux/un.h`
Defines the Unix-domain socket address ABI. `UNIX_PATH_MAX`, `struct sockaddr_un`, and Linux-specific `SIOCUNIXFILE` are the exposed pieces, depending on `<linux/socket.h>`. Integration is with AF_UNIX address construction and the socket-file query ioctl. Risk is path truncation/length handling, especially with abstract sockets not described here explicitly.

## `sources/bpf-next/include/uapi/linux/unistd.h`
Thin wrapper exposing architecture-specific syscall numbers through `<asm/unistd.h>`. Its role is purely to surface the syscall-number ABI under a common include name. There are no symbols beyond the include guard and include directive. Risk/study note: all substantive content is architecture-dependent and not visible here.

## `sources/bpf-next/include/uapi/linux/unix_diag.h`
UNIX socket diagnostic netlink ABI. `struct unix_diag_req`, `unix_diag_msg`, `unix_diag_vfs`, `unix_diag_rqlen`, the `UDIAG_SHOW_*` request flags, and the `UNIX_DIAG_*` attribute enum define the message contract. It depends on `<linux/types.h>` and integrates with socket-diag tooling querying AF_UNIX socket metadata. Risks are attribute negotiation/optional field handling and correct interpretation of cookies and show flags.

## `sources/bpf-next/include/uapi/linux/usb/audio.h`
USB Audio class descriptor/constants header covering mostly UAC1 plus common bits. It defines subclass/subtype/control-selector constants, many packed descriptor structs, size macros, declaration macros for variable-length descriptors, and inline helpers for parsing variable-layout mixer/processing/extension units across protocol versions. It depends on `<linux/types.h>` and integrates with USB audio gadget/host parsers that must interpret raw class-specific descriptors. Risks are descriptor-version branching, variable-length array offsets, and correct little-endian parsing in inline helpers.

## `sources/bpf-next/include/uapi/linux/usb/cdc-wdm.h`
Single-purpose USB CDC WDM userspace ioctl definition. `IOCTL_WDM_MAX_COMMAND` reads the device’s `wMaxCommand` capability as `__u16`. It depends on `<linux/types.h>` and integrates with management/control-plane USB modem/WDM userspace. Risk is small; callers must still match the device-management functional descriptor semantics.

## `sources/bpf-next/include/uapi/linux/usb/cdc.h`
Broad USB CDC class header spanning ACM, Ethernet, NCM, MBIM, and related descriptor/request definitions. It includes class/protocol IDs, many packed descriptor structs, request/notification constants, line coding, packet filter bits, and NCM transfer structures (`nth`, `ndp`, `dpe`, NTB parameters/input-size). Integration is with USB communication device parsers/drivers in host and gadget roles. Risks are significant around packed variable-length descriptors, flexible arrays via `__DECLARE_FLEX_ARRAY`, endianness handling, and multiple spec families sharing one namespace.

## `sources/bpf-next/include/uapi/linux/usb/ch11.h`
USB hub protocol definitions from spec chapter 11. It defines request/feature codes, status bitfields, `usb_port_status`, `usb_hub_status`, `usb_hub_descriptor`, hub LED modes, and many constants for USB 2.0/3.x hub semantics. It depends on `<linux/types.h>` and integrates with hub-class drivers, hub control requests, and userspace/host code parsing hub descriptors/status. Risks are spec-version-specific overloading of fields (`wPortStatus`, `dwExtPortStatus`, hub descriptor union) and bitmask interpretation across USB2 vs USB3.

## `sources/bpf-next/include/uapi/linux/usb/ch9.h`
Core USB device model header and the main USB binary ABI foundation. It defines control request fields, standard request/feature/descriptor constants, packed standard descriptor structs, BOS/device capability structs, endpoint helper inlines, OTG/LPM/PD capability structures, and enums for device speed/state/link state. Dependencies are `<linux/types.h>` and `<asm/byteorder.h>`; integration spans kernel USB subsystems, gadget APIs, usbfs, and userspace protocol code. Risks are broad: strict packed + little-endian semantics, many flexible arrays, spec-version overlays, and helper use that assumes descriptor validity.

## `sources/bpf-next/include/uapi/linux/usb/charger.h`
Small enum-only header defining USB charger types and presence states. `enum usb_charger_type` and `enum usb_charger_state` provide a simple shared vocabulary for USB charging APIs. No extra dependencies or structs are present. Risk is mostly semantic interpretation; numeric values are ABI-stable once exposed.

## `sources/bpf-next/include/uapi/linux/usb/functionfs.h`
Large userspace ABI for FunctionFS gadget functions. Key pieces are descriptor/strings magic values and flags, USB descriptor helper structs, Microsoft OS descriptor structs, `usb_ffs_dmabuf_transfer_req`, the documented on-wire format for descriptor/string blobs, event type enum plus `usb_functionfs_event`, and endpoint ioctls including DMABUF attach/detach/transfer. It depends on `<linux/const.h>`, `<linux/types.h>`, `<linux/ioctl.h>`, and `<linux/usb/ch9.h>`. Risks are format-version/flag negotiation, userspace needing to build packed multi-section blobs exactly, and lifetime/synchronization concerns for ep0 events and DMABUF-backed transfers.

## `sources/bpf-next/include/uapi/linux/usb/g_hid.h`
USB HID gadget-specific ioctl ABI. `MAX_REPORT_LENGTH`, `struct usb_hidg_report`, and ioctls `GADGET_HID_READ_GET_REPORT_ID` / `GADGET_HID_WRITE_GET_REPORT` define the userspace GET_REPORT response path for `/dev/hidg*`. It depends on `<linux/types.h>` and shares ioctl namespace `'g'` with gadgetfs and printer gadget headers. Risk is modest: fixed max report size and subtle `userspace_req` semantics for persistent vs one-shot report answers.

## `sources/bpf-next/include/uapi/linux/usb/g_printer.h`
USB printer gadget ioctl/status ABI. It defines printer status bits (`PRINTER_NOT_ERROR`, `PRINTER_SELECTED`, `PRINTER_PAPER_EMPTY`) plus status get/set ioctls. Integration is with the USB printer gadget userspace endpoint. Risk is low; the main note is shared `'g'` ioctl namespace coordination with other gadget headers.

## `sources/bpf-next/include/uapi/linux/usb/g_uvc.h`
USB UVC gadget event/response ABI. It defines V4L2-private event IDs for connect/disconnect/stream/setup/data, string index constants, `struct uvc_request_data`, `struct uvc_event`, and `UVCIOC_SEND_RESPONSE`. It depends on `<linux/ioctl.h>`, `<linux/types.h>`, and `<linux/usb/ch9.h>`; the visible use of `V4L2_EVENT_PRIVATE_START` implies external V4L2 context not included here. Risk is hidden dependency on V4L2 constants/types and the union interpretation based on event type.

## `sources/bpf-next/include/uapi/linux/usb/gadgetfs.h`
Filesystem-based USB gadget userspace ABI. `usb_gadgetfs_event_type`, packed `usb_gadgetfs_event`, and endpoint ioctls (`GADGETFS_FIFO_STATUS`, `GADGETFS_FIFO_FLUSH`, `GADGETFS_CLEAR_HALT`) are the main exposed contract. It depends on `<linux/types.h>`, `<linux/ioctl.h>`, and `<linux/usb/ch9.h>`. Risk is event-driven state-machine complexity on ep0 and shared `'g'` ioctl number space with other gadget interfaces.

## `sources/bpf-next/include/uapi/linux/usb/midi.h`
USB MIDI class descriptor header. It provides MIDI subclass/subtype constants, packed header/jack/endpoint descriptors, size macros, and declaration macros for variable-sized jack/endpoint descriptors. It depends on `<linux/types.h>` and integrates with USB MIDI descriptor construction/parsing. Risks are the usual packed-flex-array issues and correct calculation of descriptor sizes from source-pin counts.

## `sources/bpf-next/include/uapi/linux/usb/raw_gadget.h`
Raw Gadget UAPI for emulating a USB device against a chosen UDC from userspace. Important parts are `usb_raw_init`, event enums/`usb_raw_event`, endpoint capability/limit/info structs, `usb_raw_ep_io`, endpoint info array sizing constants, flag helpers, and a broad ioctl set for init/run/event fetch/EP0 I/O/endpoint enablement/configuration/halt control. It depends on `<asm/ioctl.h>`, `<linux/types.h>`, and `<linux/usb/ch9.h>`. Risks are protocol/state correctness, variable-length ioctl payload handling, and close coupling to UDC endpoint capability matching.

## `sources/bpf-next/include/uapi/linux/usb/tmc.h`
USB Test and Measurement Class + USB488 userspace ioctl header. It defines USBTMC status/request constants, packed request/message structs (`usbtmc_request`, `usbtmc_ctrlrequest`, `usbtmc_termchar`, `usbtmc_message`), many ioctl commands, and USB488 capability bits. It depends on `<linux/types.h>` and integrates with the `usbtmc` driver for direct instrument control. Risks: many async/sync mode semantics are encoded only in comments/flags, pointer-bearing structs are userspace-sensitive, and capability bits have overlapping numeric values by spec design.

## `sources/bpf-next/include/uapi/linux/usb/video.h`
USB Video Class descriptor/control header. It defines UVC subclass/subtype/request/control-selector constants, packed descriptors for VC/VS entities, probe/commit control struct, format/frame descriptors for uncompressed/MJPEG/frame-based payloads, and declaration/size macros for variable-length descriptors. It depends on `<linux/types.h>` and integrates with UVC device/gadget descriptor parsing and control negotiation. Risks are heavy descriptor variability, packed flexible arrays, and the need to distinguish related but different control/format namespaces correctly.

## `sources/bpf-next/include/uapi/linux/usbdevice_fs.h`
usbfs userspace API header for direct USB device access via `/dev/bus/usb`. It defines transfer structs, URB structs/flags, connect/hub/driver/claim/stream/query structs, capability flags, and a large ioctl set (`USBDEVFS_*`) including compat-oriented `*32` forms referenced but not defined in this snippet. Integration is with libusb-like low-level userspace stacks. Risks are high ABI sensitivity around pointer-bearing structs, asynchronous URB lifecycle handling, and partial visibility here because compat structs/macros are declared but not shown.

## `sources/bpf-next/include/uapi/linux/usbip.h`
Small header exporting USB/IP device status and transfer-flag constants. `enum usbip_device_status` and `USBIP_URB_*` flags mirror URB metadata packed onto the network protocol between server/client. No struct definitions are present here. Risk is semantic coupling with the USB/IP protocol encoder/decoder elsewhere; the header is a constants bridge, not a full wire-format definition.

## `sources/bpf-next/include/uapi/linux/user_events.h`
Userspace tracing event registration ABI. It defines naming constants, `DYN_LOC`, registration flags, packed `struct user_reg`/`user_unreg`, and ioctls `DIAG_IOCSREG`, `DIAG_IOCSDEL`, `DIAG_IOCSUNREG`. Dependencies are `<linux/types.h>` and `<linux/ioctl.h>`; integration is with user event producers registering dynamic tracepoints and receiving `write_index` plus enable-bit updates. Risks are forward-compatibility via `size` fields, pointer-as-`__u64` usage, and the explicit note that flags at/above `USER_EVENT_REG_MAX` are non-ABI.

## `sources/bpf-next/include/uapi/linux/userfaultfd.h`
Extensive userfaultfd ABI for userspace page-fault handling. It defines API/feature/ioctl bitmasks, ioctl command numbers, read-event struct `uffd_msg`, event/flag constants, and the family of range/action structs (`uffdio_api`, `uffdio_register`, `uffdio_copy`, `uffdio_zeropage`, `uffdio_writeprotect`, `uffdio_continue`, `uffdio_poison`, `uffdio_move`). It depends on `<linux/types.h>` and integrates with advanced VM user-space pagers, live migration, postcopy, WP/minor-fault handling, and `/dev/userfaultfd`. Risks are substantial: feature negotiation is mandatory, many mode bits interact subtly, comments document write-only tail fields for compat, and misuse can break VM correctness or race wake/fault resolution paths.
