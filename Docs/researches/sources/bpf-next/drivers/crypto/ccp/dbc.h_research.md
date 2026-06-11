# Research: sources/bpf-next/drivers/crypto/ccp/dbc.h

Source group: `group-001230-c37028e7b025`
Grouped report: `Docs/researches/groups/group-001230-c37028e7b025_research.md`

## `sources/bpf-next/drivers/crypto/ccp/dbc.h`
- Purpose: internal definitions for PSP DBC support.
- Important symbols: `struct psp_dbc_device` stores PSP/device pointers, a union mailbox buffer, ioctl serialization mutex, miscdevice, and transport-abstraction fields (`use_ext`, `header_size`, `payload_size`, `result`, `payload`). `union dbc_buffer` overlays `psp_request` and `psp_ext_request`.
- Dependencies/integration: bridges `psp-dev.h` with `uapi/linux/psp-dbc.h` and platform-access / miscdevice infrastructure.
- Risks: the `void *payload` plus header-pointer indirection is flexible but type-light; callers must keep header selection consistent with `use_ext`.
- Study notes: this header explains why `dbc.c` can share almost all logic between extended mailbox and platform-access paths.
