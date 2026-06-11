## `sources/bpf-next/include/uapi/linux/dm-ioctl.h`
- UAPI for device-mapper control ioctls: `struct dm_ioctl` is the fixed header for all requests, followed by variable payloads like `dm_target_spec`, `dm_target_deps`, `dm_name_list`, `dm_target_versions`, and `dm_target_msg`; command numbers and `_IOWR` encodings cover lifecycle, suspend/resume, table load/status, target messaging, geometry, polling, and multipath probing.
- Key ABI points are offset-based traversal (`data_start`, `next`), fixed name/UUID sizes, and flag-heavy behavior (`DM_QUERY_INACTIVE_TABLE_FLAG`, `DM_DEFERRED_REMOVE`, `DM_SECURE_DATA_FLAG`, etc.); study how active/inactive tables and event cookies share `event_nr`, and note the explicit warning that enum command ordering must match kernel-side `lookup_ioctl()`.

## `sources/bpf-next/include/uapi/linux/dm-log-userspace.h`
- Defines the userspace dirty-log protocol for device-mapper: numeric request types `DM_ULOG_*`, protocol version `DM_ULOG_REQUEST_VERSION`, and `struct dm_ulog_request` with `luid`, `uuid[DM_UUID_LEN]`, sequencing, request type, error, and variable payload.
- Integration depends on `linux/dm-ioctl.h` for `DM_UUID_LEN` and on the documented netlink-connector transport; the main risk is strict request/payload coupling per opcode, plus forward-compatibility rules around `DM_ULOG_REQUEST_MASK` and request versioning.

## `sources/bpf-next/include/uapi/linux/dma-buf.h`
- Exposes DMA-BUF sharing ioctls: `dma_buf_sync` for CPU cache-coherency bracketing, `dma_buf_export_sync_file` and `dma_buf_import_sync_file` for explicit fence interop, plus `DMA_BUF_SET_NAME*` naming ioctls and flag constants like `DMA_BUF_SYNC_READ/WRITE/START/END`.
- This header integrates shared-memory pipelines across drivers/subsystems; the main study point is that `SYNC` only handles CPU coherency, not mutual exclusion with devices, and the ABI carries an Android compatibility quirk where 32/64-bit `SET_NAME` variants differ only by ioctl number.

## `sources/bpf-next/include/uapi/linux/dma-heap.h`
- Minimal dmabuf-heap allocation UAPI: `struct dma_heap_allocation_data` carries allocation length, returned fd, fd flags, and heap flags for `DMA_HEAP_IOCTL_ALLOC`; validation masks are `DMA_HEAP_VALID_FD_FLAGS` and `DMA_HEAP_VALID_HEAP_FLAGS`.
- Integration role is allocator-side creation of DMA-BUF fds, complementary to `dma-buf.h`; the main risk is flag validation and the fact that the UAPI is intentionally narrow, so heap-specific behavior must be discovered elsewhere.

## `sources/bpf-next/include/uapi/linux/dns_resolver.h`
- Describes a packed binary payload format for DNS resolver results, centered on `dns_payload_header`, `dns_server_list_v1_header`, `dns_server_list_v1_server`, and `dns_server_list_v1_address`, with enums for content type, address family, protocol, record source, and lookup status.
- This is an ABI/schema header, not an active API surface; risks are layout sensitivity from `__packed`, implicit little-endian comments on `__u16` fields, and variable-length trailing name/address records that must be parsed exactly.

## `sources/bpf-next/include/uapi/linux/dpll.h`
- Auto-generated YNL/netlink UAPI for the `dpll` family (`DPLL_FAMILY_NAME`, version 1): it defines device/pin modes, lock states, quality levels, pin capabilities/types/directions/states, attribute enums (`dpll_a`, `dpll_a_pin`), commands (`dpll_cmd`), and multicast group name.
- There are no structs here, so consumers build netlink messages from these enums and scaling constants like `DPLL_TEMP_DIVIDER`, `DPLL_PHASE_OFFSET_DIVIDER`, and `DPLL_PIN_MEASURED_FREQUENCY_DIVIDER`; study it as a generated attribute vocabulary whose ABI is tied to the YAML spec named in the header.

## `sources/bpf-next/include/uapi/linux/dqblk_xfs.h`
- XFS quota UAPI for `quotactl(2)`: command encodings `Q_X*`, quota-type constants, `fs_disk_quota_t` for per-ID limits/usage, `fs_qfilestat_t`, `fs_quota_stat_t`, and versioned `fs_quota_statv`/`fs_qfilestatv` for subsystem state.
- Important ABI details are the field-mask bits used with `Q_XSETQLIM`, version tags, and 40-bit quota timers split across low fields plus `_hi` bytes (`FS_DQ_BIGTIME`); study the distinction between accounting/enforcement flags and note that padding/versioning are intentional compatibility scaffolding.

## `sources/bpf-next/include/uapi/linux/dvb/audio.h`
- Deprecated DVB audio-decoder ioctl API: enums for source, play state, and channel selection; `audio_mixer_t` and `audio_status_t`; capability bits like `AUDIO_CAP_AC3`; and classic ioctls such as `AUDIO_PLAY`, `AUDIO_GET_STATUS`, `AUDIO_SET_MIXER`.
- Integration is legacy MPEG-TS decoder control, not modern media APIs; the main risk is relying on deprecated semantics and sparse typing on many `_IO('o', n)` commands that imply out-of-band argument conventions.

## `sources/bpf-next/include/uapi/linux/dvb/ca.h`
- Conditional-access UAPI for DVB: `ca_slot_info`, `ca_descr_info`, `ca_caps`, `ca_msg`, and `ca_descr`, plus ioctls for slot capabilities, CAM messaging, and descrambler key programming.
- This integrates CI/CAM and built-in descrambler hardware; study the slot/descrambler type bitmaps and note the fixed 256-byte CAM message buffer and legacy typedef aliases for non-kernel userspace.

## `sources/bpf-next/include/uapi/linux/dvb/dmx.h`
- DVB demux UAPI spanning section/PES filters and newer streaming buffers: core structs are `dmx_filter`, `dmx_sct_filter_params`, `dmx_pes_filter_params`, `dmx_stc`, `dmx_buffer`, `dmx_requestbuffers`, and `dmx_exportbuffer`, with ioctls from `DMX_SET_FILTER` to `DMX_REQBUFS/QUERYBUF/QBUF/DQBUF/EXPBUF`.
- Integration is between frontend streams, decoders, DVR, and memory-mapped demux buffers, with explicit DMABUF export support; study the input/output routing enums, buffer flag diagnostics, and the mix of legacy filter ioctls with queue-based streaming ABI.

## `sources/bpf-next/include/uapi/linux/dvb/frontend.h`
- Large DVB frontend tuning/control UAPI: capability enums, delivery-system/modulation/FEC/tone/voltage/property IDs, `dvb_frontend_info`, DiSEqC structs, quality/stat structs (`dtv_stats`, `dtv_fe_stats`), DVBv5 property transport (`dtv_property`, `dtv_properties`), and a deprecated DVBv3 compatibility block.
- Integration role is the main userspace tuning ABI; study the DVBv5 property model first, then the legacy `FE_SET_FRONTEND` path, and note ABI risks from packed structs carrying userspace pointers (`props`, `buffer.reserved2`) and the coexistence of deprecated and current ioctl families.

## `sources/bpf-next/include/uapi/linux/dvb/net.h`
- Defines DVB network-interface control via `struct dvb_net_if` and ioctls `NET_ADD_IF`, `NET_REMOVE_IF`, `NET_GET_IF`; feed types are MPE and ULE.
- This is a thin bridge from MPEG-TS PIDs to kernel netdev instances; the only notable compatibility wrinkle is the preserved old struct/ioctl form without `feedtype`.

## `sources/bpf-next/include/uapi/linux/dvb/osd.h`
- Deprecated on-screen-display command protocol: `OSD_Command` enumerates a command language, `osd_cmd_t` packages coordinates/color/user pointer payload, `osd_raw_window_t` selects window/storage formats, and `OSD_SEND_CMD`/`OSD_GET_CAPABILITY` are the entrypoints.
- Integration is legacy decoder-attached OSD hardware; the ABI is fragile because one struct multiplexes many command-specific meanings and includes `void __user *data`, so compat handling and command-specific interpretation are the main study areas.

## `sources/bpf-next/include/uapi/linux/dvb/version.h`
- Pure version stamp for the DVB userspace API: `DVB_API_VERSION 5` and `DVB_API_VERSION_MINOR 12`.
- Use it only as a compile-time capability marker; it carries no behavioral ABI beyond version identification.

## `sources/bpf-next/include/uapi/linux/dvb/video.h`
- Deprecated DVB video-decoder UAPI: enums for format/source/state, `video_command` for structured play/stop/freeze control, `video_event`, `video_status`, `video_still_picture`, capability bits, and classic ioctls like `VIDEO_GET_EVENT`, `VIDEO_COMMAND`, `VIDEO_GET_PTS`.
- Integration is legacy MPEG decoder control with both simple and richer command paths; risks are deprecated semantics, embedded userspace pointers (`iFrame`), and the explicitly non-y2038-safe `long timestamp` in `video_event`.

## `sources/bpf-next/include/uapi/linux/dw100.h`
- Tiny V4L2 control-ID header for the DW100 driver, defining `V4L2_CID_DW100_DEWARPING_16x16_VERTEX_MAP` relative to `V4L2_CID_USER_DW100_BASE`.
- Its role is purely namespacing a control constant; behavior details are intentionally externalized to the referenced driver documentation.

## `sources/bpf-next/include/uapi/linux/edd.h`
- UAPI for BIOS Enhanced Disk Drive Services boot data: fixed boot-parameter addresses/constants, feature flags, and tightly packed structs `edd_device_params`, `edd_info`, and `edd` describing bus/interface/device paths and MBR signatures.
- The comments make size/layout sensitivity explicit because early x86 boot code populates these fields directly; study the packed unions and boot-param offsets carefully, since any structure drift is ABI-breaking for firmware/bootloader handoff.

## `sources/bpf-next/include/uapi/linux/efs_fs_sb.h`
- Defines EFS on-disk superblock layout and in-memory helper state: magic constants, `struct efs_super` with big-endian disk fields, and `struct efs_sb_info` with host-endian cached values.
- Integration is filesystem parsing/mount code for SGI EFS; the main risks are endianness conversion, checksum/magic validation, and respecting fields like `fs_spare` and replicated-superblock metadata as on-disk ABI.

## `sources/bpf-next/include/uapi/linux/elf-em.h`
- Machine-architecture number registry for ELF `e_machine`, including mainstream architectures plus Linux-specific/interim values like `EM_BPF`, `EM_ALPHA`, and old Cygnus/S390 aliases.
- This is foundational binary-tooling metadata used by loaders, linkers, and parsers; study it as a constant table, with the main caveat being legacy/interim values that may need compatibility treatment.

## `sources/bpf-next/include/uapi/linux/elf-fdpic.h`
- FDPIC ELF support header built on `linux/elf.h`: defines 32/64-bit load-segment and load-map structs (`elf*_fdpic_loadseg`, `elf*_fdpic_loadmap`) and FDPIC loadmap version constants.
- Integration is specialized ELF loader/runtime support for FDPIC binaries; the key ABI feature is flexible-array segment lists, and the redundant `PT_GNU_STACK` define signals deliberate reuse of ELF program-header numbering.

## `sources/bpf-next/include/uapi/linux/elf.h`
- Core Linux ELF UAPI: base scalar types, program/section/dynamic/symbol/relocation/header structs for 32/64-bit ELF, machine-independent constants for program headers, dynamic tags, section flags, OSABI/class/data encodings, GNU properties, and a very large catalog of core-note types for multiple architectures.
- This header is central to binary tooling, loaders, crash dumps, and arch register-set export; study it as ABI ground truth, especially extended numbering (`PN_XNUM`), note namespaces, and machine-specific feature notes whose numeric stability matters across kernel/userspace.

## `sources/bpf-next/include/uapi/linux/errno.h`
- Thin UAPI shim that exposes architecture-specific errno values by including `asm/errno.h`.
- Its integration role is portability glue; the only real study note is that actual numeric errno assignments are arch-defined elsewhere, not in this file.

## `sources/bpf-next/include/uapi/linux/errqueue.h`
- Socket error-queue/timestamping UAPI: `sock_extended_err`, RFC4884 extension payload, origin/code constants, offender accessor macro, and timestamp cmsg structs `scm_timestamping` plus y2038-safe `scm_timestamping64`.
- Integration is ancillary data returned by `recvmsg()` for network errors and timestamping; the main risk is dual userspace/kernel time layout and interpreting `ee_info` together with the timestamping type enum.

## `sources/bpf-next/include/uapi/linux/erspan.h`
- Defines ERSPAN metadata-mode tunnel payloads: `erspan_md2` for version-2/type-III metadata and `erspan_metadata` as a versioned union that also supports the v1 index form.
- This is packet-format ABI, not a syscall API; study the endian-dependent bitfields (`__LITTLE_ENDIAN_BITFIELD`/`__BIG_ENDIAN_BITFIELD`) carefully because layout correctness depends on byteorder configuration.

## `sources/bpf-next/include/uapi/linux/ethtool.h`
- Massive legacy ioctl-based networking UAPI covering link settings, driver info, WOL, registers/EEPROM, EEE, coalescing, rings/channels, pause, stats/strings, timestamping, RX flow steering/RSS, module power/FW flash, FEC, per-queue ops, and many enums/constants; major structs include deprecated `ethtool_cmd`, current `ethtool_link_settings`, `ethtool_drvinfo`, `ethtool_coalesce`, `ethtool_rxfh`, `ethtool_rxnfc`, `ethtool_gfeatures`, and `ethtool_ts_info`.
- The header is explicitly ABI-conscious about 32/64-bit layout and reserved fields; key study points are the migration from `GSET/SSET` to `GLINKSETTINGS/SLINKSETTINGS`, the exploding link-mode bit index space, numerous flex-array payloads and pointer-carrying structs, and the mix of deprecated macros with current interfaces that userspace must select carefully.
