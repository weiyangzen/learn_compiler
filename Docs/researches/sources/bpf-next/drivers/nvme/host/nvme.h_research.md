# Research: sources/bpf-next/drivers/nvme/host/nvme.h

Source group: `group-002933-7944fe48cebd`
Grouped report: `Docs/researches/groups/group-002933-7944fe48cebd_research.md`

## `sources/bpf-next/drivers/nvme/host/nvme.h`

Purpose: central internal host-NVMe header defining core objects, quirks, controller state, request-private data, subsystem/namespace structures, transport ops, and many cross-file inline helpers/prototypes.

Important symbols/configuration:
- Timing/config constants: `NVME_IO_TIMEOUT`, `NVME_ADMIN_TIMEOUT`, `NVME_DEFAULT_KATO`, `NVME_CTRL_PAGE_SIZE`, inline SG counts.
- Quirk registry: `enum nvme_quirks` plus `nvme_quirk_name`.
- Core state objects: `struct nvme_request`, `struct nvme_ctrl`, `struct nvme_subsystem`, `struct nvme_ns_head`, `struct nvme_ns`.
- Controller states: `enum nvme_ctrl_state`; flags in `enum nvme_ctrl_flags`.
- Transport interface: `struct nvme_ctrl_ops` with fabrics/metadata/blocking flags and transport callbacks.
- Multipath-facing enums/flags: `enum nvme_iopolicy`, `REQ_NVME_MPATH`, namespace-head flags, ANA-related fields under `CONFIG_NVME_MULTIPATH`.

Dependencies:
- Pulls in the kernel NVMe UAPI/core header set and block-layer infrastructure.
- Uses config conditionals to expose real helpers or stubs for multipath, hwmon, fault injection, zoned block, and host auth.

Integration role:
- Acts as the shared internal contract for all host transport implementations and host-core support files in this directory.
- Encodes common request lifecycle semantics: command-id generation (`nvme_cid`), completion (`nvme_try_complete_req`), ready-state checks (`nvme_check_ready`), namespace/path helpers, and feature capability checks.
- Declares all major subsystem entry points consumed across files: ctrl init/reset/delete, queue management, ioctl, ANA, hwmon, auth, zoning, and passthrough helpers.

Risks:
- This header carries substantial behavior in inline helpers; subtle changes propagate widely.
- Many fields are config-gated, so structure layout and helper availability differ materially across kernel configs.
- `nvme_try_complete_req` combines generation-counter updates, status/result writes, fault injection, and remote completion routing; it is a sensitive ABI point for all transports.
- `nvme_check_ready` special-cases fabrics controllers in `NVME_CTRL_DELETING`, which is easy to miss when reasoning about teardown behavior.

Study notes:
- Read this file as the vocabulary for the rest of `drivers/nvme/host`.
- The multipath and hwmon `#ifdef` sections show exactly which features degrade to no-op stubs when those configs are disabled.
