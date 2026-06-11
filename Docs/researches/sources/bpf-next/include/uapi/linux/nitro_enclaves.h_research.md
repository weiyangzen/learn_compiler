# Research: sources/bpf-next/include/uapi/linux/nitro_enclaves.h

Source group: `group-003877-5d620d859ffb`
Grouped report: `Docs/researches/groups/group-003877-5d620d859ffb_research.md`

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
