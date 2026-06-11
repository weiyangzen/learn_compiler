# Research: sources/bpf-next/drivers/crypto/ccp/psp-dev.h

Source group: `group-001230-c37028e7b025`
Grouped report: `Docs/researches/groups/group-001230-c37028e7b025_research.md`

## `sources/bpf-next/drivers/crypto/ccp/psp-dev.h`
- Purpose: central PSP driver types, capability bitfield definitions, mailbox command enums, and extended-request structures.
- Important symbols: `union psp_cap_register` defines feature/security bits; `struct psp_device` aggregates vdata, I/O base, mailbox mutex, subdevice pointers, and cached capabilities; `enum psp_cmd` includes `PSP_CMD_TEE_EXTENDED_CMD`; `struct psp_ext_req_buffer_hdr` / `struct psp_ext_request` define the extended mailbox ABI.
- Dependencies/integration: shared by most PSP-related files. Also aliases dynamic boost / SFS subcommands onto platform UAPI enums.
- Risks: `struct psp_ext_request` stores `void *buf` inside a packed struct; layout assumptions matter for firmware-facing buffers. Capability bit positions must match hardware/firmware encoding exactly.
- Study notes: this header is the best reference for the PSP-side software model used across the subtree.
