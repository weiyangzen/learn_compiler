## `sources/bpf-next/include/uapi/linux/nfsd_netlink.h`
Purpose: auto-generated UAPI header for the `nfsd` generic netlink family. It exposes family identity, command IDs, and attribute IDs for userspace/kernel communication with the NFS server control/status interface.

Important symbols/configuration:
- `NFSD_FAMILY_NAME` = `"nfsd"`, `NFSD_FAMILY_VERSION` = `1`.
- Attribute enums define wire-level attribute IDs for several message schemas:
  - `NFSD_A_RPC_STATUS_*` for per-RPC status fields such as XID, program/version/procedure, service time, IPv4/IPv6 source/destination addresses, ports, and compound op count.
  - `NFSD_A_SERVER_*` for server settings like threads, grace/lease time, scope, min threads, filehandle key.
  - `NFSD_A_VERSION_*`, `NFSD_A_SERVER_PROTO_*`, `NFSD_A_SOCK_*`, `NFSD_A_SERVER_SOCK_*`, `NFSD_A_POOL_MODE_*`.
- Command enum `NFSD_CMD_*` covers get/set operations for RPC status, thread count, protocol versions, listeners, and pool mode.

Dependencies:
- No includes; this file is purely numeric ABI definitions.
- Generated from `Documentation/netlink/specs/nfsd.yaml`, so the YAML spec is the authoritative source for layout/semantics, not this header.

Integration role:
- Userspace netlink clients use these constants to compose and parse generic netlink messages for `nfsd`.
- Kernel and userspace must stay aligned on numeric IDs; regeneration from YNL tooling suggests machine-consumed schema compatibility.

Risks:
- Because it is generated, manual edits would diverge from the YAML spec.
- This header provides IDs only, not attribute types or nesting rules; consumers need the original netlink spec to avoid malformed messages.
- Enum stability is ABI-sensitive; inserted/reordered values would break userspace.

Study notes:
- Treat each enum as a distinct namespace for one message/object schema.
- The `_MAX` pattern is standard netlink UAPI: highest valid attribute/command is `*_MAX`, internal sentinel is `__*MAX`.

## `sources/bpf-next/include/uapi/linux/nilfs2_api.h`
Purpose: userspace NILFS2 API header for ioctls and user-visible metadata structures used to inspect and manage checkpoints, segment usage, block mappings, and filesystem maintenance operations.

Important symbols/configuration:
- Core structs:
  - `nilfs_cpinfo`, `nilfs_cpstat` for checkpoint metadata/statistics.
  - `nilfs_suinfo`, `nilfs_suinfo_update`, `nilfs_sustat` for segment usage and updates.
  - `nilfs_cpmode` for checkpoint/snapshot mode changes.
  - `nilfs_argv` is a generic userspace vector descriptor carrying base pointer, member count/size, flags, and start index.
  - `nilfs_period`, `nilfs_vinfo`, `nilfs_vdesc`, `nilfs_bdesc` model checkpoint ranges and virtual/disk block mappings.
- Inline flag helpers:
  - `NILFS_CPINFO_FNS`, `NILFS_SUINFO_FNS`, `NILFS_SUINFO_UPDATE_FNS` generate flag test/set/clear helpers.
  - `nilfs_suinfo_clean()` checks `sui_flags == 0`.
- Mode constants: `NILFS_CHECKPOINT`, `NILFS_SNAPSHOT`.
- Ioctl namespace: `NILFS_IOCTL_IDENT` = `'n'`.
- Ioctls include checkpoint mode change/deletion, get cp/su/vinfo/bdesc data, cleaner operations, sync, resize, allocation range update, and segment usage update.

Dependencies:
- Includes `<linux/types.h>` and `<linux/ioctl.h>`.
- Depends on fixed-width UAPI integer types and ioctl encoding macros `_IOW`, `_IOR`, `_IOWR`.

Integration role:
- Primary control plane between userspace utilities and the NILFS2 kernel filesystem.
- `nilfs_argv` suggests bulk or indexed retrieval/update patterns where the kernel interprets user memory buffers described by the struct.
- ABI matters for filesystem tools, cleaners, snapshot managers, and resize/maintenance utilities.

Risks:
- `nilfs_argv.v_base` is a raw userspace pointer encoded as `__u64`; 32/64-bit compatibility and alignment handling are critical in consumers.
- Bitflag helpers use `1UL << enum`, so callers must preserve enum/value consistency and avoid width assumptions if extended.
- The header does not document `v_flags` semantics, so callers need implementation/docs elsewhere.
- `NILFS_IOCTL_CLEAN_SEGMENTS` uses `struct nilfs_argv[5]`, which is nontrivial ABI and easy to misuse without matching kernel expectations.

Study notes:
- Separate “query metadata” structs from “descriptor” structs: `cpinfo/suinfo` describe state, `vdesc/bdesc` describe block provenance.
- Ioctls using `_IOWR` likely mutate the passed `nilfs_argv` bookkeeping as part of iterative enumeration.

## `sources/bpf-next/include/uapi/linux/nilfs2_ondisk.h`
Purpose: NILFS2 on-disk format header defining persistent structures, constants, layout offsets, feature bits, and endian-aware helpers. This is binary-format critical rather than merely control-plane UAPI.

Important symbols/configuration:
- Includes `<linux/types.h>`, `<linux/magic.h>`, `<asm/byteorder.h>` for typed little-endian fields and conversion helpers.
- Core on-disk structs:
  - `nilfs_inode`, `nilfs_super_root`, `nilfs_super_block`.
  - Directory format: `nilfs_dir_entry`.
  - Log/segment structures: `nilfs_finfo`, `nilfs_binfo_v`, `nilfs_binfo_dat`, `nilfs_segment_summary`.
  - Metadata file structures: `nilfs_dat_entry`, `nilfs_checkpoint`, `nilfs_cpfile_header`, `nilfs_segment_usage`, `nilfs_sufile_header`.
- Layout/offset macros:
  - `NILFS_SR_*_OFFSET`, `NILFS_SR_BYTES`, `NILFS_SB_BYTES`, `NILFS_SB_OFFSET_BYTES`, `NILFS_SB2_OFFSET_BYTES(devsize)`.
  - `NILFS_CPFILE_FIRST_CHECKPOINT_OFFSET`, `NILFS_SUFILE_FIRST_SEGMENT_USAGE_OFFSET`.
- Filesystem constants:
  - Revision bounds: `NILFS_CURRENT_REV`, `NILFS_MIN_SUPP_REV`.
  - Feature support masks: `NILFS_FEATURE_COMPAT_*`, `NILFS_FEATURE_*_SUPP`.
  - Reserved inode numbers: `NILFS_ROOT_INO`, `NILFS_DAT_INO`, `NILFS_CPFILE_INO`, etc.
  - Segment/block limits and mount-state flags.
- Inline endian-safe flag helpers:
  - `NILFS_CHECKPOINT_FNS(...)`, `NILFS_SEGMENT_USAGE_FNS(...)`.
  - `nilfs_segment_usage_set_clean()` zeroes all tracked fields.

Dependencies:
- Endianness conversion macros are central: persistent structs use `__le*` fields and helpers wrap read-modify-write safely.
- `__kernel_nonstring` annotation on `s_volume_name` is ABI-significant for fortify/static analysis but not format changes.

Integration role:
- Shared contract between kernel NILFS2 implementation, fsck/newfs-style tools, dump/analyzer utilities, and any userspace parsing raw images.
- Defines exact disk layout, CRC-covered byte regions, magic values, inode numbering, and segment log format.

Risks:
- Offset and size macros use null-pointer member address arithmetic; standard kernel pattern, but any structure reordering/padding changes are format-breaking.
- Disk structs are little-endian; direct host-endian access without `__le32_to_cpu`/`__cpu_to_le32` is incorrect.
- Comments explicitly warn not to move `cp_ifile_inode`; format compatibility depends on byte offsets.
- `NILFS_DIR_REC_LEN` and record length math are easy corruption points for directory tooling.
- Feature-bit support macros show the kernel only advertises one RO-compatible feature here; unknown incompatible bits must block mounts.

Study notes:
- This file mixes three classes of data: superblock/global format, log/segment records, and metadata file entries.
- The inline helpers are good indicators of which flags are mutable on disk and how to handle them safely.
- `NILFS_ROOT_METADATA_FILE(ino)` is a key semantic distinction: DAT/cpfile/sufile bypass normal version retention rules.

## `sources/bpf-next/include/uapi/linux/nitro_enclaves.h`
Purpose: UAPI header for the AWS Nitro Enclaves kernel driver. It defines ioctl commands, driver-specific error codes, flag ranges, and the small structs passed over the ioctl ABI.

Important symbols/configuration:
- Ioctls:
  - `NE_CREATE_VM`
  - `NE_ADD_VCPU`
  - `NE_GET_IMAGE_LOAD_INFO`
  - `NE_SET_USER_MEMORY_REGION`
  - `NE_START_ENCLAVE`
- Driver-specific error codes are numeric values starting at `256`, covering CPU pool issues, bad vCPU selection, invalid/unaligned memory regions, NUMA mismatches, insufficient resources, invalid flags, and invalid enclave CID.
- Structs:
  - `ne_image_load_info { flags, memory_offset }`
  - `ne_user_memory_region { flags, memory_size, userspace_addr }`
  - `ne_enclave_start_info { flags, enclave_cid }`
- Flag domains and max validators:
  - Image: `NE_EIF_IMAGE`, `NE_IMAGE_LOAD_MAX_FLAG_VAL`.
  - Memory: `NE_DEFAULT_MEMORY_REGION`, `NE_MEMORY_REGION_MAX_FLAG_VAL`.
  - Start: `NE_ENCLAVE_PRODUCTION_MODE`, `NE_ENCLAVE_DEBUG_MODE`, `NE_ENCLAVE_START_MAX_FLAG_VAL`.

Dependencies:
- Includes `<linux/types.h>`.
- Relies on ioctl macros like `_IOR`, `_IOWR`, `_IOW`; those are presumably brought in transitively elsewhere or by includers, but not visible here.

Integration role:
- Userspace enclave managers interact with `/dev/nitro_enclaves` and enclave fds using this ABI.
- The extensive per-ioctl documentation in comments is part of the practical contract: sequencing matters (`create` -> add CPU/memory -> optional load-info -> start).
- NUMA, huge-page backing, and CPU-pool constraints are visible ABI requirements, not just implementation details.

Risks:
- The API is highly stateful; many operations fail with `NE_ERR_NOT_IN_INIT_STATE` if sequencing is wrong.
- Several constraints are only documented in comments, not structurally encoded: 2 MiB granularity, same-NUMA requirement, minimum 64 MiB enclave memory, full core allocation.
- `MAX_FLAG_VAL` constants imply callers should validate enumerated flag ranges precisely; non-bitmask semantics are possible.
- `NE_CREATE_VM` returning an fd through an ioctl is unusual and ABI-sensitive for wrappers/bindings.

Study notes:
- Read the comments as normative behavior documentation; the structs are minimal but the semantics are in prose.
- Distinguish standard `errno` failures from driver-specific positive error codes listed here.

## `sources/bpf-next/include/uapi/linux/nl80211-vnd-intel.h`
Purpose: Intel-specific nl80211 vendor command header defining the Intel OUI, vendor command IDs, auth-mode constants, and vendor attribute IDs for userspace/kernel Wi-Fi coordination.

Important symbols/configuration:
- `INTEL_OUI` = `0x001735`.
- Vendor commands:
  - `IWL_MVM_VENDOR_CMD_GET_CSME_CONN_INFO`
  - `IWL_MVM_VENDOR_CMD_HOST_GET_OWNERSHIP`
  - `IWL_MVM_VENDOR_CMD_ROAMING_FORBIDDEN_EVENT`
- `enum iwl_vendor_auth_akm_mode` maps auth modes such as open, RSNA, RSNA-PSK, SAE.
- `enum iwl_mvm_vendor_attr` defines sparse attribute IDs for VIF MAC, peer MAC, SSID, station cipher, roaming forbidden flag, auth mode, channel, band, and 6 GHz colocated AP info.

Dependencies:
- No includes; this is constant-only UAPI for vendor nl80211 messages.
- Semantically depends on nl80211 vendor-command plumbing and Intel iwlwifi/iwlmei integration.

Integration role:
- Supports a handoff/ownership flow between host and CSME firmware, especially preserving connectivity when firmware initially owns the device.
- Attribute IDs define the payload schema exchanged between userspace components such as NetworkManager/wpa_supplicant and the kernel driver stack.

Risks:
- Attribute values are sparse and non-sequential; code must not assume dense enums.
- Much of the command behavior is only documented in comments, especially the multi-step ownership-transfer flow.
- Auth mode numeric values are externally meaningful; changing them would break userspace interpretation.
- The event/command split matters: `ROAMING_FORBIDDEN_EVENT` is notification-oriented, not a request.

Study notes:
- The long comment on `HOST_GET_OWNERSHIP` is the key integration narrative; it explains why userspace needs CSME connection info and scan suppression.
- `NUM_*` / `MAX_*` follow the standard netlink attribute pattern even though the actual IDs are sparse.
